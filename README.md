# Privacy-First Home Energy Blueprint — Companion Repository

Official copy-paste baseline configurations for **Book 2** of the *Zero-Cloud Home Infrastructure Series*:

- **EN:** *The Privacy-First Home Energy Blueprint: A Practical Field Guide to Local Solar PV, Balcony Storage, Heat Pump Modbus, EV Charging, and Dynamic Tariffs with Home Assistant*
- **DE:** *Das 100 % lokale Energie-Smart-Home: Praxis-Handbuch für PV-Überschuss, Balkonkraftwerk-Speicher, Wärmepumpen-Modbus, Wallbox (EVCC) und dynamische Stromtarife*

> **Security & Sanitization Notice:** Every IP address (`192.0.2.x` RFC 5737 documentation range), hostname (`*.home.arpa`), MQTT topic, Modbus register example, and credential placeholder in this repository is 100% generic. Always verify Modbus register maps against your exact inverter or heat pump model's technical manual before enabling write commands!

---

## Repository Structure (Mapped to Chapters 1–16)

| Folder | Book Chapter | Contents |
| :--- | :--- | :--- |
| `01_metering_esphome/` | Chapter 3 | Optical IR/SML smart-meter reader (`smart_meter_ir_sml.yaml`), passive gas reed sensor & 45-min water leak alert (`gas_reed_and_water_leak.yaml`) |
| `02_inverter_modbus/` | Chapter 4 | SunSpec / Modbus TCP inverter polling, anti-negative-spike filter, and left-Riemann energy integration |
| `03_balcony_solar_zero_export/` | Chapter 5 | Closed-loop Balcony Solar Zero-Export (`Nulleinspeisung`) via CT meter + OpenDTU MQTT limit |
| `04_tariffs_forecast/` | Chapter 6 | Dynamic electricity tariff normalization and daily price quantile sensors (`cheap` / `normal` / `expensive`) |
| `05_battery_control/` | Chapter 7 | Winter grid-charging break-even calculator + EV discharge-lock automation |
| `06_evcc_stack/` | Chapter 8 | Self-hosted EVCC Docker Compose stack + annotated `evcc.yaml` with MQTT bridge to Home Assistant |
| `07_heatpump_modbus_esphome/` | Chapter 9 | `$12` DIY ESP32 RS485 bridge, `SG-Ready` dry relay, plus NIBE `S`-TCP, Stiebel ISG, Panasonic `HeishaMon`, Vaillant `ebusd` & Daikin `ESPAltherma` packages |
| `08_heatpump_automations/` | Chapter 10 | System COP calculator, COP-aware `10:00–16:00` DHW boost, gentle `±1–2 K` slab shift, 5m `Heizstab` warning & EEPROM throttling (`heatpump_energy_saving_package.yaml`) |
| `09_appliances_peak_shaving/` | Chapter 11 | 16 A washer/dryer state machine, peak-shaving curtailment, WAF smart-plug energy savers (`smart_plug_energy_savers_waf.yaml`) & Powercalc virtual metering (`powercalc_virtual_metering.yaml`) |
| `10_emhass_mpc/` | Chapter 13 | Local EMHASS Docker Compose stack + Home Assistant REST command payload for 24h MPC optimization |
| `11_dashboards/` | Chapter 14 | Family-approved Lovelace Sections dashboard + ambient hallway LED & local voice feedback (`ambient_led_and_voice_feedback.yaml`) |
| `12_watchdogs_failsafe/` | Chapter 16 | Debounced silent-failure heartbeat watchdogs (`energy_watchdogs.yaml`) for meter, inverter, RS485, and EMHASS |
| `13_summer_cooling_pool/` | Chapter 12 | Summer PV surplus Split-AC pre-cooling, pool/dehumidifier automation (`summer_surplus_ac_pool.yaml`) & `$8` ESPHome IR blaster (`esphome_split_ac_ir_blaster.yaml`) |
| `14_blackout_ups/` | Chapter 15 | NUT UPS blackout monitor, seasonal reserve SoC & emergency load shedding (`ups_and_blackout_shedding.yaml`) |

---

## Quickstart

1. Copy `.env.example` to `.env` and fill in your local network IPs, MQTT broker credentials, and tariff API keys.
2. Map entity IDs in the YAML packages to match your Home Assistant instance (`sensor.grid_power_net`, `sensor.pv_inverter_power`, etc.).
3. Observe all **Electrical & Hardware Safety** rules in the book before wiring mains CTs (`CAT III`) or writing to heat pump Modbus registers.
4. License: MIT (see `LICENSE`).

---

## Schnellstart (Deutsch / DACH)

1. Kopiere `.env.example` nach `.env` (`.gitignore` schützt lokale Secrets vor versehentlichem Commit) und trage deine lokalen IPs, MQTT-Zugangsdaten und ggf. dynamische Tarif-API-Keys ein.
2. Passe die Entity-IDs in den jeweiligen YAML-Paketen auf deine Home-Assistant-Instanz an (`sensor.grid_power_net`, `sensor.pv_inverter_power`, `sensor.electricity_gross_price` usw.).
3. **Sicherheit vorab:** Arbeiten am Zählerschrank oder an Festanschlüssen gehören ausschließlich in die Hände einer konzessionierten Elektrofachkraft. Prüfe vor aktiven Schreibbefehlen immer die Modbus-Registertabelle deines Wärmepumpen- oder Wechselrichter-Herstellers und belasse die EEPROM-/Laufzeit-Schutzsperren aktiv.
