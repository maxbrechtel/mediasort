# arr-Stack mit SABnzbd hinter Mullvad VPN

Diese Anleitung richtet auf Proxmox VE eine VM ein, in der mediasort, SABnzbd,
Prowlarr, Sonarr und Radarr laufen. Der gesamte Internetverkehr dieser Programme
geht über Mullvad VPN (WireGuard). Fällt der VPN aus, sperrt ein Killswitch jeden Verkehr nach
außen.

Dateien in diesem Ordner:

- `docker-compose.yml` – alle Container
- `.env.example` – Vorlage für Zugangsdaten und Netz

## 1. Aufgabenteilung

| Was | Wer |
|---|---|
| Usenet-Downloads suchen, laden, entpacken | SABnzbd, gesteuert von Sonarr/Radarr |
| Diese Downloads benennen und in `Serien` bzw. `Filme_2D` ablegen | Sonarr/Radarr |
| Manuelle und DDL-Downloads in `Downloads` | mediasort |
| 3D-Filme | mediasort |
| Bestehende Bibliothek aufräumen, Dubletten | mediasort („Bibliothek prüfen“) |

In der Testphase gilt: **mediasort „Bibliothek prüfen“ nicht auf Ordner anwenden,
die Sonarr oder Radarr verwalten.** Sonst benennen beide Programme dieselben
Dateien abwechselnd um. Sobald feststeht, welches Schema bleibt, wird pro
Bibliothek festgelegt, wer umbenennt.

## 2. Wie der VPN eingebunden ist

```
Internet ◄── Mullvad ◄── gluetun ◄── sabnzbd, prowlarr, sonarr, radarr, mediasort
                               │
Heimnetz (Plex, Browser) ◄─────┘  nur das in HOME_SUBNET eingetragene Netz

VM selbst ──► UNAS (NFS), Systemupdates, docker pull   (ohne VPN)
```

- Gluetun baut den VPN auf. Die anderen Container nutzen über
  `network_mode: "service:gluetun"` dessen Netzwerk.
- **Killswitch:** Gluetun lässt Verkehr nach außen nur durch den VPN-Tunnel zu.
  Ist der Tunnel weg, ist auch das Netz der Container weg.
- **Heimnetz:** Nur das Netz in `HOME_SUBNET` ist ohne VPN erreichbar, damit
  Sonarr, Radarr und mediasort Plex benachrichtigen können.
- Die Freigabe `Medien` bindet die VM ein, nicht die Container. Der VPN berührt
  den Zugriff auf den UNAS nicht.
- Weil alle Programme ein gemeinsames Netzwerk haben, werden die Ports nur bei
  `gluetun` veröffentlicht. Untereinander sprechen sich die Programme über
  `localhost` an. SABnzbd läuft auf 8080, mediasort deshalb auf 8090.

## 3. VM anlegen

In Proxmox VE eine neue VM mit Debian:

- 4 vCPU, 4 GB RAM, 32 GB Disk
- Netzwerk im selben Netz wie UNAS und Plex
- Nach der Installation per SSH anmelden und als root weiterarbeiten.

```bash
apt update && apt full-upgrade -y
apt install -y nfs-common curl sudo
curl -fsSL https://get.docker.com | sh
```

## 4. Freigabe `Medien` einbinden

In UniFi Drive eine **NFS-Freigabe** für `Medien` anlegen, beschränkt auf die IP der
VM, mit Lese- und Schreibzugriff. Es gibt keine Zugangsdaten: Der Zugriff hängt an der
IP, deshalb der VM eine feste IP geben (DHCP-Reservierung). Den Exportpfad zeigt
`showmount -e IP-DES-UNAS` (Paket `nfs-common`).

In `/etc/fstab` **eine einzige** Zeile ergänzen (Exportpfad und IP anpassen):

```
IP-DES-UNAS:/volume/<ID>/.srv/.unifi-drive/Medien/.data  /media  nfs  vers=3,nconnect=4,hard,_netdev,nofail,x-systemd.mount-timeout=30  0  0
```

`vers=3` ist nötig: Mit NFSv4 meldet der UNAS „No such file or directory“. Der UNAS
ordnet alle Zugriffe selbst einem festen Benutzer zu (`uid`/`gid` in der fstab gibt
es bei NFS nicht); `PUID`/`PGID` im Stack haben darauf keinen Einfluss.

Nicht die Unterordner einzeln einbinden: Dann wäre jedes Verschieben von
`Downloads` in die Bibliothek eine Kopie über das Netz statt einer sofortigen
Umbenennung.

```bash
systemctl daemon-reload
mount -a
ls /media        # Downloads  Filme_2D  Filme_3D  Serien
```

**Docker erst nach der Einbindung starten.** Startet Docker beim Hochfahren der VM
vor der Einbindung, sieht der Container nur den leeren Ordner `/media` – und
behält diese Sicht, auch wenn die Freigabe danach eingebunden wird. Deshalb
Docker an die Einbindung koppeln:

```bash
mkdir -p /etc/systemd/system/docker.service.d
printf '[Unit]\nRequiresMountsFor=/media\nAfter=remote-fs.target\n' \
  > /etc/systemd/system/docker.service.d/media-mount.conf
systemctl daemon-reload
```

Wurde die Freigabe doch erst nach dem Start der Container eingebunden (z. B. von
Hand mit `mount -a`), die Container danach neu starten (`docker compose restart`
im Ordner der Compose-Datei).

Ordner für SABnzbd anlegen:

```bash
mkdir -p /media/Downloads/usenet/incomplete \
         /media/Downloads/usenet/complete/tv \
         /media/Downloads/usenet/complete/movies
```

## 5. Mullvad-Zugangsdaten

Gluetun nutzt WireGuard. Das Schlüsselpaar entsteht auf der VM, nur der öffentliche
Schlüssel geht zu Mullvad:

```bash
apt install -y wireguard-tools
cd /opt/medien && umask 077
wg genkey > /tmp/mv.key
sed -i "s|^MULLVAD_WIREGUARD_KEY=.*|MULLVAD_WIREGUARD_KEY=$(cat /tmp/mv.key)|" .env
wg pubkey < /tmp/mv.key      # öffentlicher Schlüssel, den Mullvad verlangt
shred -u /tmp/mv.key
```

Den öffentlichen Schlüssel auf mullvad.net unter **WireGuard-Konfiguration → Schlüssel
hochladen** eintragen. Mullvad zeigt dann die zugewiesene Adresse (z. B.
`10.64.12.34/32`; bei IPv4 und IPv6 nur die IPv4-Adresse) für
`MULLVAD_WIREGUARD_ADDRESS` in `.env`.

Den Standort bestimmt `VPN_COUNTRY` in `.env` (hier `Switzerland`). Mullvad
begrenzt die Zahl der Schlüssel pro Konto: einen eigenen Schlüssel nur für diese VM
erzeugen.

## 6. Container starten

```bash
mkdir -p /opt/medien && cd /opt/medien
# docker-compose.yml und .env.example aus diesem Ordner hierher kopieren
cp .env.example .env && chmod 600 .env
nano .env        # Zugangsdaten, HOME_SUBNET, PUID/PGID eintragen
```

`PUID`/`PGID` bestimmen den Benutzer in den Containern (Standard 1000). Die
Dateirechte auf `/media` legt der UNAS fest, siehe Abschnitt 4.

Den Konfigurationsordner von mediasort vorher anlegen, damit er `PUID:PGID`
gehört (sonst legt Docker ihn als `root` an):

```bash
mkdir -p mediasort && chown 1000:1000 mediasort     # PUID:PGID
```

**mediasort** kommt als fertiges Image aus der GitHub Container Registry
(`ghcr.io/maxbrechtel/mediasort:latest`). Weil das Repository privat ist, einmalig
bei GitHub anmelden (Token mit `read:packages`):

```bash
docker login ghcr.io -u maxbrechtel
```

Im gemeinsamen Gluetun-Netzwerk belegt SABnzbd schon den Port 8080. mediasort
lauscht deshalb über `MEDIASORT_PORT=8090` auf **8090** (so steht es im
`mediasort:`-Block der `docker-compose.yml`); der Gesundheitstest des Images
folgt dieser Einstellung automatisch.

Starten:

```bash
docker compose up -d
docker compose logs -f gluetun     # warten auf "Public IP address is …", Strg+C
```

### VPN und Killswitch prüfen

```bash
curl -s https://ipinfo.io/ip                          # IP der VM (dein Anschluss)
docker exec sabnzbd curl -s https://ipinfo.io/ip      # muss eine andere, die VPN-IP sein

docker compose stop gluetun
docker exec sabnzbd curl -s --max-time 5 https://ipinfo.io/ip || echo "gesperrt – Killswitch greift"
docker compose up -d --force-recreate
```

**Wichtig:** Wird `gluetun` neu gestartet oder aktualisiert, verlieren die
anderen Container ihr Netzwerk, bis sie selbst neu gestartet werden. Deshalb
immer den ganzen Stack neu starten:

```bash
docker compose up -d --force-recreate
```

## 7. SABnzbd einrichten

Aufruf: `http://IP-DER-VM:8080`

1. Assistent: Sprache, dann den **Usenet-Server** deines Anbieters (Host,
   Port 563, SSL an, Benutzer, Passwort, Verbindungen).
2. *Config → Folders*:
   - Temporary Download Folder: `/media/Downloads/usenet/incomplete`
   - Completed Download Folder: `/media/Downloads/usenet/complete`
3. *Config → Categories*: `tv` mit Ordner `tv`, `movies` mit Ordner `movies`.
4. *Config → General*: den **API Key** notieren (für Sonarr/Radarr).
5. Meldet SABnzbd beim Aufruf über einen Hostnamen „Hostname verification
   failed“: unter *Config → Special → host_whitelist* den Hostnamen der VM
   eintragen.

## 8. Prowlarr einrichten

Aufruf: `http://IP-DER-VM:9696`

1. Anmeldung festlegen.
2. *Indexers*: deine Usenet-Indexer hinzufügen.
3. *Settings → Apps*: Sonarr und Radarr hinzufügen.
   - Prowlarr Server: `http://localhost:9696`
   - Sonarr Server: `http://localhost:8989`, API-Key aus Sonarr (*Settings → General*)
   - Radarr Server: `http://localhost:7878`, API-Key aus Radarr

Prowlarr überträgt die Indexer danach selbst an Sonarr und Radarr.

## 9. Sonarr einrichten (Serien)

Aufruf: `http://IP-DER-VM:8989`

1. *Settings → Media Management*:
   - **Rename Episodes:** in der Testphase erst aus lassen, siehe Abschnitt 11
   - Standard Episode Format:
     `{Series Title} - S{season:00}E{episode:00} - {Episode Title} - {Quality Title} {MediaInfo AudioLanguages}`
   - Series Folder Format: `{Series Title} ({Series Year})`
   - Season Folder Format: `Staffel {season}`
   - Multi-Episode Style: **Prefixed Range** (ergibt `S01E01-E02`, wie mediasort)
   - Root Folder: `/media/Serien`
2. *Settings → Download Clients*: SABnzbd, Host `localhost`, Port `8080`,
   API-Key, Kategorie `tv`.
3. *Settings → Connect*: **Plex Media Server**, Host = IP der Plex-VM, Port
   `32400`, „Authenticate with Plex.tv“, „Update Library“ an.

Die Namensvorschau unter *Media Management* zeigt sofort, wie Dateien heißen
werden.

## 10. Radarr einrichten (Filme)

Aufruf: `http://IP-DER-VM:7878`

1. *Settings → UI*: Sprache für Filminformationen auf **Deutsch** stellen, damit
   Titel wie „Stirb langsam“ statt „Die Hard“ verwendet werden.
2. *Settings → Media Management*:
   - **Rename Movies:** in der Testphase erst aus lassen, siehe Abschnitt 11
   - Standard Movie Format:
     `{Movie Title} ({Release Year}) {Quality Title} {MediaInfo VideoCodec} {MediaInfo VideoDynamicRangeType} {MediaInfo AudioCodec} {MediaInfo AudioLanguages}`
   - Movie Folder Format: `{Movie Title} ({Release Year})`
   - Root Folder: `/media/Filme_2D`
3. *Settings → Download Clients*: SABnzbd wie bei Sonarr, Kategorie `movies`.
4. *Settings → Connect*: Plex wie bei Sonarr.

### Unterschiede zum mediasort-Schema

| | mediasort | Sonarr/Radarr |
|---|---|---|
| Auflösung | `1080p` | im Qualitätsnamen, z. B. `Bluray-1080p` |
| Tonspur | beste deutsche Spur | erste Spur der Datei |
| Sprachen | `[DE+EN]`, Deutsch zuerst | Reihenfolge der Datei, z. B. `[EN+DE]` |
| Serientitel | Deutsch (TMDB) | meist Englisch |
| 3D | eigene Bibliothek | nicht unterstützt |

## 11. Bestehende Bibliothek übernehmen

Sonarr (*Series → Library Import*) und Radarr (*Movies → Library Import*) können
die vorhandenen Ordner einlesen.

1. „Rename“ in *Media Management* **aus** lassen.
2. Library Import für `/media/Serien` bzw. `/media/Filme_2D` ausführen und die
   Zuordnungen prüfen.
3. Bei einzelnen Titeln über *Organize* (bzw. *Rename*) die Vorschau ansehen.
4. Erst wenn die Namen gefallen, „Rename“ einschalten.

Vorher in Plex „Papierkorb nach jedem Scan automatisch leeren“ ausschalten und
ein Backup der Plex-VM machen. Das Umbenennen ändert sonst möglicherweise die
Abspielhistorie.

## 12. mediasort neben dem arr-Stack

- In den mediasort-Einstellungen `usenet` auf die **Ausschlussliste** setzen.
  Dann fasst mediasort die Downloads von SABnzbd nie an.
- Eingangsordner bleibt `/media/Downloads` für manuelle und DDL-Downloads.
- mediasort ist unter `http://IP-DER-VM:8090` erreichbar.

## 13. Aktualisieren

```bash
cd /opt/medien
docker compose pull
docker compose up -d --force-recreate
```

## Anhang: VPN für die ganze VM statt nur für die Container

Soll auch die VM selbst (Systemupdates, `docker pull`) nur über den VPN ins
Internet, gibt es die Mullvad-App für Linux mit „Always require VPN“ als
Killswitch. Dann muss der Zugriff auf das lokale Netz erlaubt sein, sonst
funktionieren die NFS-Einbindung und Plex nicht. Nachteile: Hängt der VPN,
kommen auch keine Updates mehr durch, und die Ausnahmen fürs Heimnetz sind
schwerer zu überprüfen. Für den Schutz der Downloads reicht die Gluetun-Variante.
