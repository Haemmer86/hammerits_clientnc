# hammer-client

Reproduzierbarer Arbeitsplatz-Client auf Debian 13. Installation per Preseed, Konfiguration per `ansible-pull` (Erststart + stündlich).

Zwei Profile, gewählt über `/etc/hammer/profile`:

| Profil | Was der Nutzer sieht | RAM | Einsatz |
| --- | --- | --- | --- |
| `kiosk` (Standard) | Schmale Leiste (WLAN, Bluetooth, Ton, Uhr) + Chromium maximiert, kein Desktop. `kiosk_mode: browser` (Standard): Tabs, Adressleiste, Nextcloud-Lesezeichen, freies Surfen. `kiosk_mode: locked`: Vollbild ohne Bedienelemente, nur Nextcloud | ab 2 GB | Web-Arbeitsplätze, alte Hardware |
| `gnome` | GNOME-Desktop, Nextcloud Desktop-Client, Nextcloud-Apps als Web-Apps | ab 4 GB | Arbeitsplätze mit lokalen Dateien |

## Aufbau

| Datei | Zweck |
| --- | --- |
| `preseed/hammer-client.cfg` | Unbeaufsichtigte Installation, Admin `hammer` (nur SSH-Key), Profil, Erststart-Dienst |
| `local.yml` | Gemeinsamer Teil: Pakete, Benutzer `nutzer`, Updates, stündlicher Timer |
| `tasks/kiosk.yml` | Auto-Login auf tty1 → `labwc` + waybar + nm-applet + blueman → Chromium-Schleife; Richtlinien je nach `kiosk_mode`; optionale WLAN-Vorgaben |
| `files/labwc-*.xml` | Fenstermanager: Chromium maximiert ohne Titelleiste, nur Alt+Tab und Alt+F4, Rechtsklick-Menü mit WLAN/Bluetooth/Ton |
| `tasks/office-remove.yml` | Entfernt die Office-App wieder, wenn `office_desktop: false` |
| `tasks/office.yml` | Nextcloud Office Desktop (Euro-Office) lokal, als Kachel im Apps-Menü |
| `files/hammer-apps` | App-Startseite als Kachel-Raster (installierte Chrome-Apps) im Hammer-Design |
| `files/hammer-display` | Anzeige-Dialog (Textgröße, Auflösung) über zenity und wlr-randr |
| `files/waybar-*` | Leiste oben: Apps, offene Fenster, Uhr, Tray (WLAN/Bluetooth über nm-applet und blueman), Ton, Power-Menü |
| `tasks/boot.yml` | GRUB unsichtbar, Kernelmeldungen aus, Startbildschirm; ältere AMD-Grafik (radeon/amdgpu) automatisch auf amdgpu |
| `tasks/branding.yml` | Hammer-Design: Plymouth-Startbildschirm mit Logo, dunkle GTK-Dialoge (Adwaita-dark, Papirus), labwc-Farben |
| `files/branding/` | Logos (Symbol, Vollversion für dunklen Hintergrund) |
| `files/labwc-themerc-override` | Fensterrahmen und Menüs in den Hammer-Farben |
| `tasks/gnome.yml` | GNOME, GDM-Auto-Login, Web-Apps, Nextcloud-Client, dconf-Sperren |
| `files/dconf-*` | GNOME-Vorgaben und -Sperren |

## Vor dem ersten Test anpassen

1. `REPO_URL` in `preseed/hammer-client.cfg` und `local.yml` durch die Git-URL ersetzen.
   Das Repo enthält keine Geheimnisse und kann öffentlich sein – dann braucht `ansible-pull` keine Zugangsdaten.
2. Eigenen SSH-Public-Key in `preseed/hammer-client.cfg` eintragen.
3. Zielplatte `partman-auto/disk` prüfen (Fujitsu: `/dev/sda`, VM meist `/dev/vda`).
4. `nc_url` / `nc_host` und `kiosk_mode` in `local.yml` prüfen. Nur bei `locked`: läuft Office über einen eigenen Host, diesen in `extra_hosts` eintragen.

## Design

Dunkel in den Hammer-Farben: Navy `#17293c`, Orange `#f6960e`, Petrol `#197690`.
Startbildschirm mit Logo statt Textmeldungen, Leiste mit Symbolen (Font Awesome), dunkle Dialoge.
GRUB-Menü trotzdem erreichbar: beim Einschalten **Esc** bzw. **Shift** gedrückt halten.
Logo tauschen: Dateien in `files/branding/` ersetzen, beim nächsten Lauf wird neu gerendert.

## Leistung auf schwachen Thin Clients

- `hammer-pull.timer`: stündlich, wendet das Playbook **nur bei Repo-Änderungen** an (`--only-if-changed`).
  `hammer-pull-full.timer`: nachts 3:30 Volllauf (setzt verstellte Einstellungen zurück).
  Beide mit niedrigster CPU/IO-Priorität. Von Hand: `sudo systemctl start hammer-pull` bzw. `hammer-pull-full`.
- zram (komprimierter RAM-Swap, zstd, bis 50 % des RAM) statt Auslagerung auf die Platte.

- Grafik-Firmware (AMD/Intel) und Mesa werden immer installiert; ältere AMD-Chips laufen automatisch mit `amdgpu`.
- Chromium nutzt die GPU auch bei Chips auf seiner Sperrliste: `/etc/chromium.d/hammer-gpu`
  (`--ignore-gpu-blocklist --enable-gpu-rasterization --enable-zero-copy`). Prüfen in `chrome://gpu`.
- CPU läuft auf vollem Takt (`hammer-cpu-performance.service`). Abschalten: `cpu_performance: false` in `local.yml`.
- Getestet auf Fujitsu-Thin-Client mit AMD GX-222GC (2 Kerne, Radeon R5E), 3,5 GB RAM.

## Apps-Menü

Petrolfarbener **Apps**-Knopf links in der Leiste oder **Windows-Taste**: bildschirmfüllende App-Startseite
mit großen Kacheln (Symbol + Name) aller in Chromium installierten Web-Apps plus „Neues Browserfenster“.
Tippen sucht, Enter startet, Esc / Klick daneben / erneuter Knopfdruck schließt. Daneben zeigt die Leiste die offenen Fenster
(Klick = nach vorn holen, Mittelklick = schließen).

- **Nutzer installieren selbst:** in Chromium ⋮ → *Streamen, speichern und teilen* → *Seite als App installieren*.
- **Admin gibt vor:** Liste `web_apps` in `local.yml` (Chromium-Richtlinie `WebAppInstallForceList`), z. B.
  ```yaml
  web_apps:
    - { url: "https://home.hammerits.cloud/" }
    - { url: "https://papers.hammerits.cloud/" }
  ```
- Technik: `files/hammer-apps` (Python/GTK3) liest `~/.local/share/applications/chrome-*.desktop`.

## Office lokal (Nextcloud Office Desktop / Euro-Office)

`office_desktop: true` (Standard) installiert die Nextcloud-Office-Desktop-App (Euro-Office) als .deb direkt von Nextcloud
und zeigt sie als Kachel im Apps-Menü (`/etc/hammer/apps.list`). Nur auf x86_64.
Verbindung zur Nextcloud in der App: *Start → Clouds → „+“ → Nextcloud → Server-URL → anmelden*.
Neuere Version holen: `sudo rm /var/cache/hammer/nextcloud-office.deb && sudo systemctl start hammer-pull`.

## Power-Knopf in der Leiste

Orangefarbener Knopf ganz rechts. Ein Klick klappt aus:

- **Anzeige** – Textgröße (100, 125 oder 150 %) und Auflösung. Neue Einstellung muss innerhalb von 15 s bestätigt werden, sonst wird sie zurückgesetzt. Gespeichert in `~/.config/hammer/display.conf` des Arbeitsplatz-Benutzers, beim Start automatisch angewendet (`hammer-display apply`).
- **Konsole** – wechselt auf die Textkonsole (tty2), Anmeldung als `hammer`. Zurück in den Kiosk mit **Ctrl+Alt+F1**.
- **Neustart** / **Aus** – mit Rückfrage.

Der Arbeitsplatz-Benutzer darf per sudo ausschließlich `chvt 2` ausführen (`/etc/sudoers.d/hammer-chvt`).
Hinweis: Ist das Admin-Passwort gesperrt (`password !` im Preseed), funktioniert die Anmeldung auf der Konsole nicht – dann nur per SSH.

## Geräte-eigene Einstellungen

`/etc/hammer/host.yml` auf dem Gerät (nicht im Repo) überschreibt die Werte aus `local.yml`, z. B. für schwache Thin Clients:

```yaml
office_desktop: false   # Euro-Office-Desktop-App weglassen (wird ggf. deinstalliert)
cpu_performance: true
kiosk_mode: browser
```

Danach einmal `sudo systemctl start hammer-pull-full` (der stündliche Lauf reagiert nur auf Repo-Änderungen).

## WLAN vorab eintragen (optional)

Auf dem Gerät (nicht im Repo, enthält Passwörter) `/etc/hammer/wifi.yml` anlegen, Rechte `600`:

```yaml
wifi_networks:
  - { ssid: "Firma", psk: "geheim" }
```

Beim nächsten `ansible-pull` entstehen daraus NetworkManager-Profile. Weitere Netze kann der Nutzer selbst über die Leiste verbinden.

## Installation auf dem Fujitsu

1. Vorher prüfen: 64-Bit-CPU (Debian 13 hat keine i386-Installer mehr).
2. Debian-13-Netinstall-ISO (amd64) auf USB-Stick, Netzwerkkabel anstecken.
3. Bootmenü: *Advanced options → Automated install*, URL zur Raw-Datei `preseed/hammer-client.cfg` eingeben.
4. Installation läuft durch, Neustart, Erststart-Dienst wendet `local.yml` an und startet nochmal neu.
5. Der Rechner startet direkt in Chromium (mit Tabs und Adressleiste) auf der Nextcloud-Anmeldung. Einmal anmelden, die Sitzung bleibt im Chromium-Profil erhalten.

Log des Erststarts: `ssh hammer@<ip>` und `journalctl -u hammer-firstboot`.
Sitzung neu starten: `sudo systemctl restart getty@tty1`.
Profil wechseln: `echo gnome | sudo tee /etc/hammer/profile && sudo systemctl start hammer-pull` (Neustart danach).

## Testkriterien

- [ ] Installation läuft ohne Eingriff bis zur Nextcloud-Anmeldung
- [ ] Zweite Installation ist identisch
- [ ] Lesezeichenleiste zeigt die Nextcloud-Apps; Chromium schließen startet es nach 2 s neu
- [ ] WLAN über die Leiste verbinden, Bluetooth-Headset koppeln, Ton in Talk auf das Headset umschalten
- [ ] Dateien, Talk (Kamera/Mikro), Kalender, Mail und Office funktionieren gegen die Test-Nextcloud

## Bekannte Grenzen des Kiosks

- Keine lokalen Dateien und kein Sync-Client; Downloads nur über die Chromium-Downloadliste erreichbar.
- Eigene Einstellungen des Nutzers unter `~/.config` würden die Vorgaben überschreiben; ohne Terminal und Dateimanager kommt er dort aber nicht hin.
- Keine Bildschirmsperre; Schutz über das Sitzungs-Timeout der Nextcloud.
- Ein Wechsel von `gnome` zu `kiosk` auf demselben Gerät lässt GDM installiert (wird aber nicht mehr gestartet).
