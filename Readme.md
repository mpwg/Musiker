
# 🎵 NFC Music Jukebox für Home Assistant + Apple Music + HomePods

Dieses Projekt bringt das nostalgische Gefühl eines CD-Players zurück – mit moderner Streaming-Technologie! Lege einen NFC-Tag auf einen Reader, und dein Lieblingsalbum startet automatisch auf deinen HomePods über Apple Music. Inspiriert von der Toniebox – aber DIY und für Erwachsene. 😉

## 🔧 Features

- NFC-Tags als „Alben“ oder „Playlists“
- Automatische Wiedergabe über Apple Music auf HomePods (via AirPlay)
- Kompatibel mit Home Assistant + Music Assistant Add-on
- Unterstützt Standard-NFC-Reader (z. B. PN532 via ESPHome)
- Erweiterbar für mehrere Räume, HomePods, Playlists, Radiosender etc.

---

## 🧰 Voraussetzungen

| Komponente                  | Beschreibung                                                                 |
|----------------------------|------------------------------------------------------------------------------|
| Home Assistant             | Zentrale Smart-Home-Plattform (z. B. auf Raspberry Pi, NUC, VM etc.)         |
| Music Assistant Add-on     | Add-on für Home Assistant zur Integration von Apple Music & AirPlay          |
| Apple Music Abo            | Aktives Apple Music Abo + media-user-token                                   |
| HomePod / HomePod Mini     | Zielgerät für die Musikwiedergabe (AirPlay-fähig)                            |
| NFC-Reader (z. B. PN532)   | Günstiger NFC-Reader, z. B. via ESPHome mit ESP8266/ESP32                     |
| NFC-Tags (NTAG21x)         | Beschreibbare NFC-Tags (z. B. NTAG216 Sticker mit 888 Bytes)                 |

---

## 🛠️ Aufbau

1. **NFC-Reader einrichten**
   - Verwende einen ESP8266/ESP32 + PN532 NFC-Modul
   - Firmware via [ESPHome](https://esphome.io/) flashen
   - Beispielkonfiguration: [`tagreader.yaml`](https://github.com/adonno/tagreader/blob/master/tagreader.yaml)

2. **Home Assistant vorbereiten**
   - Music Assistant Add-on installieren
   - Apple Music als Provider hinzufügen (Token via Developer Tools im Browser extrahieren)
   - HomePods als AirPlay-Player einbinden

3. **NFC-Tags beschreiben**
   - Apple Music Album-/Playlist-URL auf NFC-Tag schreiben (z. B. via `write_music_tag` Service)
   - Alternativ: NFC-Tag mit eindeutiger ID versehen und in HA zuordnen

4. **Automation erstellen**
   - Trigger: NFC-Tag-Scan (`esphome.music_tag` Event)
   - Aktion: `media_player.play_media` mit Apple Music URL auf HomePod

---

## 📦 Beispiel-Automation

```yaml
alias: "NFC Musik Tag erkannt"
trigger:
  - platform: event
    event_type: esphome.music_tag
condition: []
action:
  - service: media_player.play_media
    target:
      entity_id: media_player.wohnzimmer_homepod
    data:
      media_content_id: "{{ trigger.event.data.url }}"
      media_content_type: "music"
mode: single
