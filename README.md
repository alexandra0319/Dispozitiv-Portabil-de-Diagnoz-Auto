# Dispozitiv-Portabil-de-Diagnoza-Auto

**Dispozitivul** reprezinta un sistem embedded portabil și autonom de diagnoză și telemetrie auto, construit în jurul plăcii de dezvoltare **ESP32-S3-DevKitC-1**. Dispozitivul permite citirea parametrilor de funcționare în timp real, gestionarea codurilor de eroare (DTC) și monitorizarea magistralei CAN direct pe un ecran TFT integrat, fără a necesita un laptop sau o aplicație mobilă externă.

---

## Funcționalități principale

* **Mod Multimarcă (Wireless OBD-II):**
  * Conectare prin Wi-Fi (modul *Station*) la un adaptor **ELM327 Wi-Fi**.
  * Detectarea automată a PID-urilor suportate de ECU.
  * Afișarea datelor live ale motorului.
  * Citirea și ștergerea codurilor de eroare (DTC).
* **Mod Dedicat (CAN Bus pe fir — Renault Logan 2):**
  * Interfațare directă cu magistrala diferențială `CANH` / `CANL` folosind controllerul **TWAI** integrat în ESP32-S3 și un transceiver extern **SN65HVD230**.
  * Decodarea cadrelor CAN standard.

---

## Arhitectura Hardware

| Bloc funcțional | Componentă / Modul | Rol în sistem |
| :--- | :--- | :--- |
| **Unitate centrală** | ESP32-S3-DevKitC-1 | Procesare, control interfață grafică, stivă Wi-Fi și controller CAN (TWAI) |
| **Comunicație Wireless** | Modul Wi-Fi integrat + ELM327 Wi-Fi | Diagnoză OBD-II universală (TCP/IP pe `192.168.0.10:35000`) |
| **Comunicație pe fir** | Controller TWAI + Transceiver SN65HVD230 + Conector DB9 | Adaptare electrică între semnalele logice (3.3V) și magistrala diferențială `CANH`/`CANL` |
| **Interfață Utilizator** | Display LCD TFT 2.8" (`ILI9341`, SPI) + Keypad `4×3` | Afișarea meniurilor/parametrilor și introducerea comenzilor |
| **Alimentare** | Acumulator Li-Ion 3.7V + Modul Power-Bank (5V) + Convertor DC-DC `LM2596S` (3.3V) | Asigură portabilitatea și tensiunea stabilizată de 3.3V pentru circuit |
| **Carcasă & PCB** | PCB custom (proiectat în KiCad, V3.0) + Carcasă GAINTA `G808B(BC)` | Integrare mecanică compactă și portabilă |

---


## Arhitectura Software și Dependențe

Firmware-ul este dezvoltat în **Arduino IDE** (C++) și este organizat ca o mașină de stări (`ScreenState`) care gestionează tranzițiile dintre ecrane și achiziția de date.

### Biblioteci utilizate:
* `WiFi.h` & `SPI.h` (incluse în nucleul `arduino-esp32`)
* [`Adafruit_GFX`]
* [`Keypad`] — citirea tastaturii matriciale `4×3`
* [`ELMduino`] — interogarea și decodarea comenzilor OBD-II prin ELM327
* `driver/twai.h` — driver nativ ESP-IDF pentru comunicația CAN pe fir

---

