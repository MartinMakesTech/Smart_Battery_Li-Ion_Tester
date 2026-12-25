# 🔋 DIY Smart Battery Li-Ion Tester (ATmega328PB)

Ein kompakter, mikrocontrollergesteuerter **Li-Ion-Akkutester** auf Basis eines **ATmega328PB** und einer eigens in **EasyEDA** entworfenen, bei **JLCPCB** gefertigten Platine. Das Gerät prüft Einzelzellen (`18650`) vollautomatisch auf Kapazität (`mAh`), Energie (`Wh`), Innenwiderstand (`mΩ`) sowie Lade-/Entlade-Effizienz, bringt Akkus auf `3,70 V` Lagerspannung und überwacht dabei durchgehend die Zelltemperatur über einen NTC-Sensor.

---

## ✨ Features

* **5 Betriebsmodi direkt am Gerät:**
  * **Laden:** Einstellbarer Ladestrom (`0`, `100`, `200`, `300`, `400`, `500` oder `1000 mA`) über ein per `SPI1` angesteuertes Digital-Poti am `TP4056` samt Live-Berechnung von Kapazität (`~mAh`), Energie (`Wh`) und Ladezustand (`SoC %`).
  * **Entladen:** Frei wählbare Entladeschlussspannung (`2,8 V` bis `3,2 V` in `0,1-V`-Schritten) und Entladestrom (`0` bis `1000 mA` in 12 Stufen) über eine PWM-gesteuerte Laststufe mit roter Status-LED.
  * **Analyse (Vollautomatik mit Effizienz-Score):** Lädt den Akku mit `500 mA` voll → legt eine **3-minütige Ruhephase** ein → entlädt mit `500 mA` bis `3,0 V` und berechnet anschließend den **Effizienz-Score (`%`)** aus entnommener zu geladener Energie.
  * **IR-Messen (Innenwiderstand in `mΩ`):** Vergleicht Ruhe- und Lastspannung (`500 mA`), zieht den kalibrierten Kontakt-/Halterwiderstand ab und bewertet die Zelle automatisch (*Sehr gut* `< 60 mΩ`, *Gut* `< 120 mΩ`, *Mittel* `< 200 mΩ`, *Schlecht* `≥ 200 mΩ`).
  * **Storage (Lagerspannung `3,70 V`):** Lädt oder entlädt den Akku vollautomatisch auf schonende **`3,70 V`** (`± 0,04 V` Hysterese) inklusive abschließender Ruhespannungsprüfung.
* **Integriertes Kalibrierungsmenü (EEPROM):** Durch Halten der `MODE`-Taste beim Einschalten lassen sich die `LM385`-Referenzspannung (`Vref`), der Entladestrom-Offset (`mA`) und der Halter-Innenwiderstand (`mΩ`) direkt am Display abgleichen und dauerhaft im EEPROM speichern.
* **Mehrfache Schutzfunktionen & OLED-Schoner:**
  * **Temperaturschutz (`NTC`):** Sofortige Sicherheitsabschaltung und Alarmton ab **`48 °C`** oder bei nicht angeschlossenem/defektem Temperatursensor (`NTC ERR!`).
  * **Zellschutz beim Start:** Erkennt fehlende Akkus (`< 0,3 V`) sowie tiefentladene/defekte Zellen (`< 2,5 V` → `DEFEKT!`) vor Beginn eines Tests.
  * **Display-Dimmer & Not-Aus:** Dimmt das `0,96" SSD1306 OLED` nach `60 Sekunden` Inaktivität automatisch ab; jeder laufende Vorgang lässt sich durch `1 Sekunde` Halten von `MODE` sofort abbrechen.
* **Serieller & Bluetooth-Datenlogger (`9600 Baud`):** Gibt jede Sekunde einen CSV-Datensatz (`Zeit, Spannung, SoC, Kapazität, Energie, Strom, Leistung, Ladestatus`) über UART aus – ideal für PC-Logging oder ein optionales Bluetooth-Modul (`HC-05`/`HC-06`).

---

## 🛠️ Hardware, Platine & Pin-Belegung

### Hardware & PCB
* **Platine:** Eigens entwickelte PCB (erstellt in **EasyEDA**, gefertigt bei **JLCPCB**; Gerber-/EasyEDA-Dateien im Repository)
* **Mikrocontroller:** **ATmega328PB** (`16 MHz`, Arduino-Bootloader / MiniCore)
* **Anzeige & Bedienung:** `0,96" OLED Display` (`SSD1306`, I2C `0x3C`, `128×64`), 3 Taster (`MODE`, `UP`, `DOWN`), aktiver Piezo-Buzzer & rote Entlade-LED
* **Lade-, Entlade- & Messtechnik:** `TP4056` Li-Ion Laderegler, digitales Potentiometer (`MCP41xxx` / `SPI1`) zur Ladestrom-Steuerung, `LM385` Präzisions-Spannungsreferenz (`1,25 V`), `NTC`-Thermistor (`10 kΩ`) am Akkuhalter sowie PWM-geregelte MOSFET-Laststufe

### Pin-Belegung am ATmega328PB

* **`D2` / `D3` / `D4`:** Taster `UP` / `DOWN` / `MODE` (`INPUT_PULLUP`, Active-LOW)
* **`D5`:** MOSFET-Freigabe (`CHRG` Power für `TP4056`)
* **`D6`:** Rote Entlade-Status-LED
* **`D7`:** `TP4056` Chip Enable (`CE`)
* **`D8` (`PB0`):** `TP4056` Ladestatus-Eingang (`CHRG`)
* **`D9`:** Piezo-Buzzer (Töne & Melodien)
* **`D10`:** `PWM`-Ausgang für die elektronische Entladelast
* **`A0` / `A2` / `A3`:** Batteriespannung (über `183 kΩ / 96 kΩ` Teiler) / `LM385` Referenz / `NTC`-Temperatursensor
* **`A4` (`SDA`) / `A5` (`SCL`):** I2C-Bus für das `0,96" SSD1306` OLED-Display (`0x3C`)
* **`PE2` / `PE3` / `PC1`:** `SPI1`-Schnittstelle (`CS` / `MOSI` / `SCK`) für das digitale Ladestrom-Potentiometer
* **`TX` / `RX`:** Serieller CSV-Datenstrom (`9600 Baud`, optionales Bluetooth-Modul)

### Benötigte Arduino-Bibliotheken
* `Adafruit GFX Library`
* `Adafruit SSD1306`

---

## 🚀 Inbetriebnahme & Kalibrierung

1. **Firmware flashen:** Öffne den Sketch (zusammen mit **`startbild.h`** im selben Ordner) in der Arduino IDE (Board-Paket **MiniCore → ATmega328 → Variant: 328PB**) und lade ihn per ISP oder USB-UART-Adapter auf den ATmega328PB.
2. **Erstkalibrierung durchführen:**
   * Halte beim Einschalten des Geräts die **`MODE`**-Taste innerhalb der ersten **3 Sekunden** gedrückt, bis `KALIBRIERUNG (1/3)` erscheint.
   * **Schritt 1 (`Vref`):** Lege einen Akku mit bekannter Spannung ein (mit Multimeter nachmessen) und stelle `Vref` mit `UP`/`DOWN` so ein, dass `Live U` exakt mit deinem Multimeter übereinstimmt.
   * **Schritt 2 (`Entlade-Offset`):** Passe bei Bedarf den Ruhestrom-Offset (`mA`) an.
   * **Schritt 3 (`Halter-IR Offset`):** Stelle den Übergangswiderstand deines Akkuhalters und der Leitungen in `mΩ` ein (für exakte Innenwiderstandsmessungen).
   * Bestätige mit `MODE` – die Werte werden dauerhaft im EEPROM gespeichert.

---

## 🎛️ Bedienung am Gerät

1. **Modus wählen:** Nach dem Startbildschirm wählst du mit **`UP`** und **`DOWN`** einen der 5 Modi (`> Laden`, `> Entladen`, `> Analyse`, `> IR-Messen`, `> Storage`) und bestätigst mit **`MODE`**.
2. **Parameter einstellen:** Je nach Modus legst du anschließend mit `UP`/`DOWN` den **Ladestrom** (`100–1000 mA`), die **Abschlussspannung** (`2,8–3,2 V`) und den **Entladestrom** (`50–1000 mA`) fest.
3. **Laufender Betrieb & Abbruch:**
   * Ein kurzer Druck auf `UP` oder `DOWN` weckt das abgedunkelte Display wieder auf.
   * Halte **`MODE` für 1 Sekunde** gedrückt, um den laufenden Vorgang jederzeit sicher abzubrechen.

---

## ☕ Unterstützung

Wenn dir dieses Projekt gefällt, du es erfolgreich nachgebaut hast und meine Arbeit freiwillig mit einem Kaffee oder etwas Filament unterstützen möchtest, freue ich mich sehr darüber:

[![GitHub Sponsors – Kaffee spendieren](https://shields.io)](https://github.com)

---

## ⚠️ Sicherheitshinweis & Haftungsausschluss

* **Umgang mit Lithium-Ionen-Akkus:** Li-Ion-Zellen besitzen eine hohe Energiedichte und können bei Kurzschluss, Verpolung, mechanischer Beschädigung oder Überhitzung gefährlich werden. Betreibe den Tester **niemals unbeaufsichtigt**, achte vor dem Einlegen strikt auf **korrekte Polung** und verwende ausschließlich unbeschädigte Zellen.
* **Nachbau auf eigene Gefahr:** Alle Platinendaten, Quellcodes und Anleitungen dienen ausschließlich zu Bastel- und Informationszwecken. Aufbau und Betrieb erfolgen vollständig auf eigenes Risiko; es wird keinerlei Haftung für Schäden an Personen, Akkus oder Geräten übernommen.
