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
| `files/waybar-*` | Leiste oben: Klick auf WLAN, BT oder Ton öffnet die Einstellungen |
| `tasks/gnome.yml` | GNOME, GDM-Auto-Login, Web-Apps, Nextcloud-Client, dconf-Sperren |
| `files/dconf-*` | GNOME-Vorgaben und -Sperren |

## Vor dem ersten Test anpassen

1. `REPO_URL` in `preseed/hammer-client.cfg` und `local.yml` durch die Git-URL ersetzen.
   Das Repo enthält keine Geheimnisse und kann öffentlich sein – dann braucht `ansible-pull` keine Zugangsdaten.
2. Eigenen SSH-Public-Key in `preseed/hammer-client.cfg` eintragen.
3. Zielplatte `partman-auto/disk` prüfen (Fujitsu: `/dev/sda`, VM meist `/dev/vda`).
4. `nc_url` / `nc_host` und `kiosk_mode` in `local.yml` prüfen. Nur bei `locked`: läuft Office über einen eigenen Host, diesen in `extra_hosts` eintragen.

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
