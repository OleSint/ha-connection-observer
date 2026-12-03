# Connection Observer

[![HACS Default](https://img.shields.io/badge/HACS-Default-blue.svg)](https://hacs.xyz)
[![GitHub Release](https://img.shields.io/github/v/release/OleSint/ha-connection-observer)](https://github.com/OleSint/ha-connection-observer/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

📖 **[English](docs/DOCUMENTATION_EN.md)** · **[Deutsch](docs/DOCUMENTATION_DE.md)** · **[Français](docs/DOCUMENTATION_FR.md)** · **[Nederlands](docs/DOCUMENTATION_NL.md)** · **[Español](docs/DOCUMENTATION_ES.md)**

---
## ☕ Support this project

If this integration saves you time, consider supporting its development:

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-%E2%9D%A4-red?logo=github)](https://github.com/sponsors/OleSint)

This project is and will remain free and open source.
--- 
<br>


> **Deutsch weiter unten** ↓

---

## English

**Connection Observer** monitors your smart home devices and alerts you when they lose their connection — before you notice a stuck light switch or a missing sensor reading.

### Features

- **Protocol-based monitoring** – select entire integration families (Zigbee, Z-Wave, Hue, ESPHome, Shelly, Sonos, …) instead of configuring individual entities. 100+ integrations supported out of the box.
- **Immediate notifications** – get alerted the moment a device goes offline
- **Scheduled summaries** – receive a digest on configurable days and times listing everything that disconnected since the last summary, including whether the device came back online and when
- **Both modes simultaneously** – immediate + summary can both be active at once; summary is pre-selected by default
- **Reconnect notifications** – opt-in alert when a device comes back online
- **Alert delay** – opt-in: only create an event after a device has been offline for N minutes, filtering out brief dropouts entirely
- **Cooldown** – opt-in: limit immediate notifications per device to once every N minutes
- **Minimum offline duration** – opt-in: suppress short blips from the summary without losing them
- **Room / area** – opt-in: include the HA area name in notifications
- **Manufacturer & model** – opt-in: include device info in immediate notifications
- **Event history sensor** *(v1.3.0)* – `sensor.event_history` exposes the last 100 disconnect events as a structured `events` attribute with timestamps, area, protocol, and reconnect info — ready for flex-table-card or mushroom-template-card
- **Label-based monitoring** *(v1.2.0)* – assign `observer_critical`, `observer_watch`, or `observer_ignore` labels to any HA entity; works independently of protocols, no config-flow changes needed after setup
- **Flood detection** *(v1.2.0)* – when 5 or more devices go offline (or come back online) within 5 seconds, one grouped notification is sent instead of individual alerts — ideal for router reboots and brief infrastructure outages
- **Device exclusions** – exclude specific devices from monitoring entirely; only monitorable devices (those with entities on a configured protocol) are shown in the selector
- **Domain exclusions** – exclude entire entity domains (e.g. `sensor`, `button`) from monitoring; `device_tracker` is always excluded automatically
- **Per-protocol alert delays** *(v1.1.0)* – set individual alert delays per integration family; use "Apply recommended delays" for a one-click starting point
- **Watch label – custom offline indicators** *(v1.1.0)* – label any HA entity (e.g. a template binary sensor) to monitor devices that never go `unavailable`, such as passive BLE sensors (BTHome, GARDENA Bluetooth)
- **Test notification in options** – re-send a test notification any time you change your notification services
- **5 languages** – notification messages in English, German, French, Dutch, or Spanish (configurable)
- **Notification templates** – customise the text of any notification with your own format string; variables like `{device_name}`, `{protocol}`, and `{time}` are available
- **HA Repairs integration** – after a configurable number of hours offline, an issue appears in Home Assistant's built-in Repairs panel; resolved automatically when the device comes back
- **Test notification** – built-in test step during setup to verify your notification service works
- **Persistent state** – events survive Home Assistant restarts; an HA restart itself never triggers a false disconnect alarm
- **Watchdog** – runs silently every 5 minutes to catch reconnects that did not produce a state-change event

### Entities

| Entity | Type | Description |
|---|---|---|
| `sensor.connection_observer_offline_devices` | Sensor | Number of devices currently offline. Attribute `devices` lists their names. |
| `sensor.connection_observer_pending_summary_events` | Sensor | Number of events not yet included in a summary. |
| `sensor.event_history` | Sensor | Last 100 disconnect events as a structured `events` attribute with timestamps, area, protocol, and reconnect info. |
| `binary_sensor.connection_observer_connection_problem` | Binary Sensor | `ON` = at least one device is offline. Use in automations or dashboards. |

### Services

| Service | Description |
|---|---|
| `connection_observer.send_summary_now` | Immediately send a summary of all pending events, without waiting for the next scheduled time. |
| `connection_observer.clear_history` | Clear all stored disconnect events. Resets the pending-events sensor to 0. |
| `connection_observer.clear_device` | Remove all stored events for a specific device (pass any entity of that device). Also resolves any open HA Repairs issue for it. |

### How it works

Connection Observer listens for entities transitioning to the `unavailable` state — the standard Home Assistant mechanism used by virtually all integrations when a device can no longer be reached. When a device with multiple entities goes offline, only **one** notification is sent per device (not one per entity).

The built-in watchdog runs every 5 minutes and catches any reconnects that did not produce a `state_changed` event, keeping the offline count accurate at all times.

Only integrations that are actually configured in your HA instance appear as options during setup.

**Two ways to define what gets monitored — use either or both:**

| Approach | How |
|---|---|
| **Protocols** | Select entire integration families (Zigbee, ESPHome, Hue…) — every device of that type is automatically covered, including ones added later |
| **Labels** | Assign `observer_critical`, `observer_watch`, or `observer_ignore` to any entity — takes effect immediately, no config changes needed |

The label approach is especially powerful for day-to-day use: when you add a new device to HA, just assign a label and it's monitored. No need to ever open Connection Observer's configuration again.

> ⚠️ **Zigbee2MQTT users:** Z2M disables availability checks by default — HA will never set Z2M devices to `unavailable` unless you enable them first: **Zigbee2MQTT → Settings → Availability → enabled**. Without this, Connection Observer cannot detect Z2M devices going offline.

### Installation

#### Via HACS (recommended)

1. Open **HACS → Integrations**
2. Click the three-dot menu → **Custom repositories**
3. Add `https://github.com/OleSint/ha-connection-observer` as type **Integration**
4. Search for **Connection Observer** and install it
5. Restart Home Assistant

#### Manual

1. Copy the `custom_components/connection_observer` folder into your HA `config/custom_components/` directory
2. Restart Home Assistant

### Configuration

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for **Connection Observer**
3. **Step 1 – Protocols**: Select the integration families to monitor and choose your notification language
4. **Step 2 – Notifications**: Select one or more notification services; configure immediate and/or summary notifications
5. **Step 3 – Test**: Optionally send a test notification to verify your setup
6. **Step 4 – Advanced** *(all optional, 0 = disabled)*:
   - Alert delay, cooldown, minimum offline duration
   - Room/area and device info in notifications
   - Excluded devices

All settings — plus notification templates and the HA Repairs threshold — can be changed later via the **Configure** button on the integration card.

### Notification examples

**Immediate (English) — with area and device info enabled:**
> ⚠️ Living Room Plug (shelly) lost connection at 14:32.
> 📍 Living Room  ·  Shelly Plus 1PM

**Summary (English):**
> 📋 3 device(s) affected since last summary:
> • Kitchen Sensor [Kitchen] (zha): offline since 05/12 07:15, back online at 07:42
> • Bedroom Bulb [Bedroom] (hue): offline since 05/12 09:05 ⚠️ still offline
> • Hallway Motion (esphome): offline since 05/12 11:20, back online at 11:28

### Requirements

- Home Assistant 2023.6 or newer
- At least one supported integration configured

---

## Deutsch

**Connection Observer** überwacht deine Smart-Home-Geräte und benachrichtigt dich, wenn die Verbindung abbricht — bevor du selbst merkst, dass ein Lichtschalter nicht mehr reagiert oder ein Sensor keine Werte mehr liefert.

### Funktionen

- **Protokollbasierte Überwachung** – ganze Integrationsfamilien auswählen (Zigbee, Z-Wave, Hue, ESPHome, Shelly, Sonos, …) statt einzelner Entitäten. Über 100 Integrationen werden unterstützt.
- **Test im Options-Flow** – Testbenachrichtigung jederzeit neu senden, auch nach der Ersteinrichtung
- **Sofortbenachrichtigung** – wird direkt gesendet, sobald ein Gerät offline geht
- **Geplante Zusammenfassung** – Sammelnachricht zu konfigurierbaren Tagen und Uhrzeiten mit allen Verbindungsabbrüchen seit der letzten Zusammenfassung
- **Beide Modi gleichzeitig** – Sofort + Zusammenfassung können parallel aktiv sein; Zusammenfassung ist standardmäßig vorausgewählt
- **Wiederverbindungsbenachrichtigung** – optionale Meldung, wenn ein Gerät wieder online geht
- **Verzögerung** – opt-in: Ereignis wird erst erstellt, wenn das Gerät N Minuten offline war — kurze Aussetzer werden komplett ignoriert
- **Cooldown** – opt-in: Sofortbenachrichtigung pro Gerät höchstens alle N Minuten
- **Mindestausfallzeit** – opt-in: kurze Aussetzer werden aus der Zusammenfassung herausgefiltert
- **Raum / Bereich** – opt-in: HA-Bereichsname in Benachrichtigungen einblenden
- **Hersteller & Modell** – opt-in: Geräteinformationen in Sofortmeldungen einblenden
- **Event-History-Sensor** *(v1.3.0)* – `sensor.event_history` gibt die letzten 100 Verbindungsabbruch-Ereignisse als strukturiertes `events`-Attribut aus — mit Zeitstempeln, Bereich, Protokoll und Reconnect-Info, direkt verwendbar in flex-table-card oder mushroom-template-card
- **Label-basierte Überwachung** *(v1.2.0)* – `observer_critical`, `observer_watch` oder `observer_ignore` Labels an beliebige HA-Entitäten vergeben; funktioniert unabhängig von Protokollen, keine Konfigurationsänderung nach dem Setup nötig
- **Flood-Erkennung** *(v1.2.0)* – gehen 5 oder mehr Geräte innerhalb von 5 Sekunden offline (oder wieder online), wird eine einzige Sammelbenachrichtigung gesendet statt Einzelmeldungen — ideal bei Router-Neustarts oder kurzen Infrastrukturausfällen
- **Geräte ausschließen** – einzelne Geräte vollständig von der Überwachung ausnehmen; der Selektor zeigt nur überwachbare Geräte (solche mit Entitäten eines konfigurierten Protokolls)
- **Domänen ausschließen** – ganze Entitätsdomänen von der Überwachung ausnehmen (z. B. `sensor`, `button`); `device_tracker` wird immer automatisch ignoriert
- **5 Sprachen** – Benachrichtigungen auf Englisch, Deutsch, Französisch, Niederländisch oder Spanisch (konfigurierbar)
- **Benachrichtigungsvorlagen** – Texte beliebig anpassen mit Variablen wie `{device_name}`, `{protocol}` und `{time}`
- **HA-Reparaturen** – nach einer konfigurierbaren Offline-Dauer erscheint ein Eintrag im HA Repairs-Panel; wird automatisch gelöst, wenn das Gerät zurückkommt
- **Protokollspezifische Verzögerungen** *(v1.1.0)* – individuelle Verzögerung pro Integrationsfamilie; mit „Empfohlene Verzögerungen anwenden" im Experten-Schritt per Klick vorkonfigurieren
- **Watch-Label – eigene Offline-Indikatoren** *(v1.1.0)* – beliebige HA-Entität (z. B. ein Template-Binärsensor) mit einem Label versehen, um Geräte zu überwachen, die nie `unavailable` werden — ideal für passive BLE-Sensoren (BTHome, GARDENA Bluetooth)
- **Testbenachrichtigung** – integrierter Testschritt im Setup-Assistenten
- **Persistenter Zustand** – Ereignisse überleben HA-Neustarts; ein Neustart löst keinen falschen Alarm aus
- **Watchdog** – läuft alle 5 Minuten still im Hintergrund und fängt Reconnects ab, die kein State-Change-Event ausgelöst haben

### Entitäten

| Entität | Typ | Beschreibung |
|---|---|---|
| `sensor.connection_observer_offline_devices` | Sensor | Anzahl aktuell offline befindlicher Geräte. Attribut `devices` listet die Namen. |
| `sensor.connection_observer_pending_summary_events` | Sensor | Anzahl der Ereignisse, die noch nicht in einer Zusammenfassung waren. |
| `sensor.event_history` | Sensor | Die letzten 100 Verbindungsabbrüche als strukturiertes `events`-Attribut mit Zeitstempeln, Bereich, Protokoll und Reconnect-Info. |
| `binary_sensor.connection_observer_connection_problem` | Binary Sensor | `EIN` = mindestens ein Gerät ist offline. Ideal für Automationen und Dashboards. |

### Services

| Service | Beschreibung |
|---|---|
| `connection_observer.send_summary_now` | Zusammenfassung sofort senden, ohne auf den nächsten geplanten Zeitpunkt zu warten. |
| `connection_observer.clear_history` | Alle gespeicherten Ereignisse löschen. Setzt den Pending-Sensor auf 0 zurück. |
| `connection_observer.clear_device` | Alle gespeicherten Ereignisse für ein bestimmtes Gerät löschen (beliebige Entität des Geräts angeben). Löst auch einen offenen HA-Reparatureintrag auf. |

### Funktionsprinzip

Connection Observer überwacht, wann Entitäten den Status `unavailable` annehmen — der Standard-Mechanismus in HA, den nahezu alle Integrationen verwenden, wenn ein Gerät nicht mehr erreichbar ist. Hat ein Gerät mehrere Entitäten, wird nur **eine** Benachrichtigung pro Gerät ausgelöst.

Der integrierte Watchdog läuft alle 5 Minuten und fängt Reconnects ab, die kein `state_changed`-Event ausgelöst haben, damit der Offline-Zähler immer korrekt bleibt.

Im Setup-Assistenten erscheinen nur Integrationen, die in der jeweiligen HA-Instanz auch wirklich konfiguriert sind.

**Zwei Wege, um festzulegen was überwacht wird — einzeln oder kombiniert:**

| Ansatz | Wie |
|---|---|
| **Protokolle** | Ganze Integrationsfamilien auswählen (Zigbee, ESPHome, Hue…) — jedes Gerät dieser Familie wird automatisch erfasst, auch später hinzugefügte |
| **Labels** | `observer_critical`, `observer_watch` oder `observer_ignore` an beliebige Entitäten vergeben — wirkt sofort, ohne Konfigurationsänderung |

Das Label-System ist besonders praktisch im Alltag: Neues Gerät in HA hinzugefügt → Label vergeben → fertig. Die Konfiguration von Connection Observer muss dafür nie wieder geöffnet werden.

> ⚠️ **Zigbee2MQTT-Nutzer:** Z2M deaktiviert die Verfügbarkeitsprüfung standardmäßig — HA setzt Z2M-Geräte deshalb nie auf `unavailable`, solange diese nicht aktiviert ist: **Zigbee2MQTT → Einstellungen → Verfügbarkeit → aktiviert**. Ohne diese Einstellung kann Connection Observer Z2M-Geräte nicht erkennen.

### Installation

#### Über HACS (empfohlen)

1. **HACS → Integrationen** öffnen
2. Drei-Punkte-Menü → **Benutzerdefinierte Repositories**
3. `https://github.com/OleSint/ha-connection-observer` als **Integration** hinzufügen
4. Nach **Connection Observer** suchen und installieren
5. Home Assistant neu starten

#### Manuell

1. Den Ordner `custom_components/connection_observer` in `config/custom_components/` kopieren
2. Home Assistant neu starten

### Einrichtung

1. **Einstellungen → Geräte & Dienste → Integration hinzufügen**
2. Nach **Connection Observer** suchen
3. **Schritt 1 – Protokolle**: Zu überwachende Integrationsfamilien und Benachrichtigungssprache auswählen
4. **Schritt 2 – Benachrichtigungen**: Einen oder mehrere Dienste auswählen; Sofort- und/oder Zusammenfassungsmodus konfigurieren
5. **Schritt 3 – Test**: Optional eine Testbenachrichtigung senden
6. **Schritt 4 – Erweitert** *(alle Felder optional, 0 = deaktiviert)*:
   - Verzögerung, Cooldown, Mindestausfallzeit
   - Raum/Bereich und Geräteinformationen in Benachrichtigungen
   - Ausgeschlossene Geräte
7. **Schritt 5 – Experte** *(optional)*:
   - Protokollspezifische Verzögerungen (oder „Empfohlene Verzögerungen anwenden")
   - Watch-Label für benutzerdefinierte Offline-Indikatoren

Alle Einstellungen — sowie Benachrichtigungsvorlagen und der HA-Reparaturen-Schwellwert — können nachträglich über den **Konfigurieren**-Button der Integrationskarte geändert werden.

### Beispiel-Benachrichtigungen

**Sofort (Deutsch) — mit Raum und Geräteinformationen:**
> ⚠️ Wohnzimmer Steckdose (shelly) hat um 14:32 die Verbindung verloren.
> 📍 Wohnzimmer  ·  Shelly Plus 1PM

**Zusammenfassung (Deutsch):**
> 📋 3 Gerät(e) seit der letzten Zusammenfassung betroffen:
> • Küchen-Sensor [Küche] (zha): offline seit 12.05. 07:15, wieder online um 07:42
> • Schlafzimmer Birne [Schlafzimmer] (hue): offline seit 12.05. 09:05 ⚠️ noch offline
> • Flur Bewegungsmelder (esphome): offline seit 12.05. 11:20, wieder online um 11:28

### Voraussetzungen

- Home Assistant 2023.6 oder neuer
- Mindestens eine unterstützte Integration eingerichtet

---

## Changelog

### v1.3.14 *(released)*

**Improvement: More robust label handling, and no deprecation warning on newer Home Assistant versions**  
Reading the observer labels (`observer_critical`, `observer_watch`, `observer_ignore`) from the entity and device registries is now tolerant of label collections that aren't a Python `set` — one user reported a `TypeError` on every registry update that kept the label caches from refreshing. Looping over the device registry also no longer uses the mapping-style access that Home Assistant deprecated in 2026.9 (it logged a warning and stops working in 2027.9). The new code works on older and newer Home Assistant versions alike. Thanks to [cliffordwhansen](https://github.com/cliffordwhansen) for the report and the fix ([#11](https://github.com/OleSint/ha-connection-observer/pull/11)).

### v1.3.13 *(released)*

**Bugfix: The notification target field didn't work with the generic `notify.send_message` action**  
v1.3.11's optional notification target was always passed inside the service call's *data* payload (`data.target`), which only legacy flat notify services (e.g. `telegram_bot.send_message`) understand. The generic, entity-based `notify.send_message` action — the modern way multi-recipient services like SMTP now expose individual recipients since HA 2026.7.x — instead expects the recipient as a proper `target: {entity_id: ...}` selector on the service call itself. Connection Observer now uses the correct mechanism automatically depending on which service is selected: an `entity_id` target selector for `notify.send_message`, and the previous data-field behavior for everything else. The field's description was also clarified to explain which value format to enter for each case.

### v1.3.12 *(released)*

**Bugfix: A device already reported in a summary while still offline could get a duplicate, parallel event**  
The scheduled/catch-up summary marks every event it reports as "included in summary" — including ongoing outages that haven't reconnected yet, so they can be worded as "still offline" in the message. The three checks that dedupe "is this device already tracked as offline?" incorrectly also required the existing event to *not* be summary-included, so a device whose open event had already appeared in a summary could get a second, parallel open event created for it — even though it never actually reconnected. Both events would then show up simultaneously as offline for the same device. The dedupe checks now correctly ignore the summary flag and rely solely on whether the device has an unresolved event. Existing duplicates from before this fix are automatically merged (keeping the earliest one) on the next startup or options save.

### v1.3.11 *(released)*

**New: Optional notification target, for HA's post-2026.7.x grouped notify services**  
Since Home Assistant 2026.7.x reworked the `notify` platform, some integrations (SMTP, Telegram bots with multiple configured chats, etc.) no longer expose one distinct `notify.*` entity per recipient — a single grouped entity now sends to every configured recipient at once, with no way to address just one. Connection Observer's notification settings now include an optional **Notification target** field; when set, it's passed as the `target` value on every notification call, letting you reach a single specific recipient behind a grouped notify service (e.g. one Telegram chat ID or one email address).

### v1.3.10 *(released)*

**Bugfix: Real disconnects could be permanently masked by a "status"/button entity on the same device**  
The v1.3.6 fix ("a device is only offline once *all* of its entities are unavailable") had an unintended side effect: `device_class: connectivity` binary sensors (e.g. ESPHome's built-in "Status" sensor, which reports connectivity *as its value* and is designed to never itself become `unavailable`) and `button` entities (stateless action triggers) were being counted as proof the device was still reachable — permanently suppressing detection for any device that has one of these, no matter how long the real outage. Both entity types are now excluded from the "is any other entity still available" check, so genuine disconnects on such devices are detected again while the original v1.3.6 fix (for entities that legitimately never report, e.g. some Z-Wave capabilities) still applies.

### v1.3.9 *(released)*

**Bugfix: `disconnected_at` reflected when the alert delay finished, not when the device actually went offline**  
When an alert delay (global or per-protocol) was configured, the event's recorded `disconnected_at` timestamp was set at the moment the delay finished confirming the device was still offline — not at the moment it actually went unavailable. This made any duration computed from `disconnected_at`/`reconnected_at` (e.g. in `sensor.event_history` or a dashboard) misleadingly short, sometimes showing "0 min" outages for devices that had genuinely been offline for the full delay period. It could also make it look like the configured delay wasn't affecting notifications, since the event timestamp and the notification send time ended up very close together by coincidence. `disconnected_at` now always reflects the true moment the device was first detected as unavailable, regardless of any configured delay.

**Improvement: Startup re-check delay is now configurable, and the default was raised**  
The 150-second window (v1.3.5) used to re-confirm a device is genuinely offline after a restart wasn't enough for some setups — notably several WiFi devices reconnecting to the same router simultaneously, which can legitimately take longer to fully stabilize. The default has been raised to 5 minutes, and it's now a configurable setting (**Startup re-check delay**, in Advanced options) so it can be tuned further for setups with many simultaneously-reconnecting devices without waiting on a new release.

### v1.3.7 *(released)*

**Bugfix: Some very old open events could never be auto-resolved by the watchdog**  
Events stored before the `trigger_entity_id` field was introduced load with an empty string as fallback, which the watchdog's recovery check treated as falsy and therefore skipped entirely — such legacy events could stay marked offline forever, even with the device fully back online, since they were never re-checked. The watchdog now falls back to checking whether any entity on the device is currently available when no trigger entity is recorded, so these old stuck events resolve automatically within 5 minutes of updating. If a device is still stuck after updating, the `connection_observer.clear_device` service can be used to reset it immediately.

### v1.3.6 *(released)*

**Bugfix: A single permanently unavailable entity could flag an otherwise healthy device offline**  
Some devices (notably Z-Wave) expose entities for capabilities they advertise but never actually report — those entities sit at `unavailable` permanently even though the rest of the device works fine. Connection Observer's device-level deduplication used to trigger an offline event from any single unavailable entity, without checking whether other entities on the same device were still reporting normally. A device is now only flagged offline once *all* of its entities are unavailable — if at least one other entity on the device is still reporting a real state, that single stuck entity is no longer treated as a disconnect. Already-open events caused by this are now also auto-resolved by the watchdog within 5 minutes, no restart required.

### v1.3.5 *(released)*

**Bugfix: False-positive offline detection for devices still reconnecting after a HA restart**  
The startup scan (added in v1.3.1) could flag a device as offline the moment it was still `unavailable` 60 seconds after HA fully started — with no re-check. Since the default alert delay is 0 minutes and per-protocol delay hints (e.g. Zigbee/Z-Wave: 5 min, ESPHome/WLED: 2 min) were only shown in the setup wizard and never actually enforced, any device that legitimately took longer than 60 seconds to reconnect (WiFi handshake, mesh routing, etc.) was immediately — and incorrectly — reported offline. The startup scan now always waits at least 150 seconds and re-confirms the device is still unavailable before creating an event, regardless of the configured alert delay. Affects all protocols; reported for ESPHome, WLED, Z-Wave JS, and ZHA.

### v1.3.4 *(released)*

**Bugfix: `observer_ignore` at device level either didn't apply or only applied after a delay**  
Two related issues fixed: (1) the live-update listener only watched entity registry changes, not device registry changes, so a label assigned directly to a device had no effect until Home Assistant was restarted; (2) if a device already had an open disconnect event at the moment the label was assigned, that event was never purged and kept triggering summary notifications regardless of the label — even after a restart. The coordinator now listens for `device_registry_updated` and automatically purges open events for `observer_ignore`-labelled devices on every label change and on startup.

### v1.3.3 *(released)*

**Bugfix: Datumsformat folgt jetzt der HA-Ländereinstellung**  
Benachrichtigungen und Zusammenfassungen verwenden ab sofort das regional korrekte Datumsformat — basierend auf der in HA konfigurierten Ländereinstellung. US → MM/DD, deutschsprachig → TT.MM., alle anderen → TT/MM.

### v1.3.2 *(released)*

**Bugfix: Device-level labels were ignored**  
Observer labels (`observer_critical`, `observer_watch`, `observer_ignore`) now also work when assigned directly to a **device** in HA — not only when assigned to individual entities. Previously, only entity-level labels were read, which caused confusion since HA's device page has a prominent Labels field.

### v1.3.1 *(released)*

**Bugfix: Already-offline devices were missed at startup**  
The Observer now performs an initial scan when monitoring starts and immediately creates disconnect events for any entity already reporting `unavailable`. Previously, only state *changes* were detected — devices offline before setup or before a restart were never captured.

### v1.3.0 *(released)*

**Event history sensor**  
New `sensor.event_history` exposes the last 100 stored disconnect events as a structured `events` attribute — newest first. Each entry contains `device_name`, `area`, `protocol`, `disconnected_at`, `reconnected_at`, `still_offline`, and `is_critical`. Designed for use with flex-table-card or mushroom-template-card to build connection history dashboards.

### v1.2.0 *(released)*

**Label-based scope filtering**  
Three HA labels are created automatically during setup: `observer_critical` (immediate alert, no delay, no cooldown, 🔴 in summaries), `observer_watch` (normal monitoring per global settings), and `observer_ignore` (full exclusion). Assign a label to any entity of a device — it takes effect immediately with no restart or config change needed. Labels work independently of protocol selection and override protocol-based monitoring.

### v1.1.0 *(released)*

**Per-protocol alert delays**  
Each integration family can now have its own alert delay overriding the global setting. A built-in "Apply recommended delays" checkbox pre-fills all fields with sensible values for each protocol (2 min for ESPHome/Shelly/Tasmota, 5 min for Zigbee/Z-Wave, 20 min for passive BLE, 10 min for cloud integrations, and more).

**Watch label – custom offline indicators**  
Label any HA entity with a custom HA label name. Connection Observer monitors those entities and creates an offline event when their state turns `on`, and closes it when the state returns to `off`. This enables real-time monitoring of passive BLE devices (BTHome, GARDENA Bluetooth), cloud devices, or any custom scenario where `unavailable` is not used — pair it with a template binary sensor watching `last_updated` for a complete BTHome freshness monitor.

---

## Contributing

Pull requests are welcome. Missing an integration? Open an issue or add the domain to `const.py` and submit a PR — it's a one-liner.

## License

[MIT](LICENSE)

---

## Appendix – Supported integrations

<details>
<summary>Show all 100+ supported integrations</summary>

| Category | Integration | Domain |
|---|---|---|
| **Zigbee / Z-Wave / Thread** | Zigbee (ZHA) | `zha` |
| | Zigbee (deCONZ) | `deconz` |
| | Z-Wave (Z-Wave JS) | `zwave_js` |
| | Matter | `matter` |
| | Thread (OTBR) | `otbr` |
| | RFXtrx (433 MHz) | `rfxtrx` |
| | MySensors | `mysensors` |
| | Insteon | `insteon` |
| | KNX | `knx` |
| | Velbus | `velbus` |
| **Bluetooth** | Bluetooth | `bluetooth` |
| | SwitchBot | `switchbot` |
| | GARDENA Bluetooth | `gardena_bluetooth` |
| **WiFi / LAN devices** | ESPHome | `esphome` |
| | Shelly | `shelly` |
| | Tasmota | `tasmota` |
| | Tuya | `tuya` |
| | WLED | `wled` |
| | TP-Link (Kasa/Tapo) | `tplink` |
| | TP-Link Omada | `tplink_omada` |
| | Broadlink | `broadlink` |
| **Lighting** | Philips Hue | `hue` |
| | IKEA TRÅDFRI | `tradfri` |
| | LIFX | `lifx` |
| | Nanoleaf | `nanoleaf` |
| | Yeelight | `yeelight` |
| | Xiaomi (Mi Home) | `xiaomi_miio` |
| **Speakers & media** | Sonos | `sonos` |
| | Google Cast (Chromecast) | `cast` |
| | Logitech Media Server | `squeezebox` |
| | Kodi | `kodi` |
| | Plex | `plex` |
| | Sony Bravia TV | `braviatv` |
| | Samsung TV | `samsungtv` |
| | LG webOS TV | `webostv` |
| | Android TV / Google TV | `androidtv` |
| | Apple TV | `apple_tv` |
| | Roku | `roku` |
| | Yamaha MusicCast | `yamaha_musiccast` |
| | Denon / Marantz AVR | `denon` |
| | Onkyo / Pioneer AVR | `onkyo` |
| | Logitech Harmony | `harmony` |
| **Climate & energy** | Netatmo | `netatmo` |
| | Tado | `tado` |
| | Daikin | `daikin` |
| | ecobee | `ecobee` |
| | Google Nest | `nest` |
| | HomeWizard Energy | `homewizard` |
| | Tibber | `tibber` |
| | SMA Solar | `sma` |
| | SolarEdge | `solaredge` |
| | Fronius | `fronius` |
| | Tesla Powerwall | `powerwall` |
| **Heating / HVAC** | Viessmann ViCare | `vicare` |
| | Vaillant (myVaillant) | `vaillant` |
| | Bosch Smart Home | `bosch_shc` |
| | Mitsubishi MelCloud | `melcloud` |
| | NIBE heat pump | `nibe_heatpump` |
| **Solar / energy (extended)** | Huawei Solar | `huawei_solar` |
| | Enphase Envoy | `enphase_envoy` |
| | GoodWe | `goodwe` |
| | Growatt | `growatt_server` |
| | EcoFlow | `ecoflow` |
| **Security & access** | Nuki Smart Lock | `nuki` |
| | August Smart Lock | `august` |
| | Yale Smart Alarm | `yale_smart_alarm` |
| | Ring | `ring` |
| | Blink | `blink` |
| | Arlo | `arlo` |
| | DoorBird | `doorbird` |
| | Reolink | `reolink` |
| | Amcrest | `amcrest` |
| | Eufy Security | `eufy_security` |
| | SimpliSafe | `simplisafe` |
| | Abode | `abode` |
| **Network & infrastructure** | UniFi (Ubiquiti) | `unifi` |
| | AVM FRITZ!Box | `fritz` |
| | MikroTik | `mikrotik` |
| | ASUS Router | `asusrouter` |
| | Synology NAS | `synology_dsm` |
| **Vacuum robots** | Roborock | `roborock` |
| | ECOVACS | `ecovacs` |
| | Neato Robotics | `neato` |
| **Household appliances** | LG ThinQ | `lg_thinq` |
| | Meross | `meross` |
| | Belkin WeMo | `wemo` |
| **Gates & garage doors** | myQ (Chamberlain / LiftMaster) | `myq` |
| | Nice G.O. | `nice_go` |
| **Local weather stations** | Ecowitt | `ecowitt` |
| | Ambient Weather Station | `ambient_station` |
| **Garden & household** | Husqvarna Automower | `husqvarna_automower` |
| | GARDENA Bluetooth | `gardena_bluetooth` |
| | iRobot Roomba | `roomba` |
| **Other / generic** | MQTT | `mqtt` |
| | HomeKit Controller | `homekit_controller` |
| | Lutron Caséta | `lutron_caseta` |

</details>
