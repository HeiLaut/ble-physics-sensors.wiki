# 3D-Druck Teile

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/3dp.jpg" alt="3dp" width="400"/>

Gehäuse Ober- und Unterseite, Seitenwände mit entsprechenden Aussparungen, Schraube zur Fixierung der Lichtschranke an einer 10 mm Stange, kurze Gewindestange zur seitlichen Befestigung der Lichtschranke.

# Bauteile

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/Parts_overview.jpg" alt="Parts" width="400"/>

- [Esp32 Lolin Lite](https://www.amazon.de/dp/B086V8X2RM) (günstiger über Aliexpress, dort auch USB-C-Version erhältlich)
- [Geschwindigkeitsmessmodul](https://www.amazon.de/dp/B0DFLQK1VB)
- [RJ-45 Breakout](https://www.amazon.de/dp/B0C1YWSSZR)
- [5mm - IR-LED und IR-Empfänger-Diode](https://www.amazon.de/dp/B09NDMGVSV)
- 5mm LED mit Vorwiderstand
- [Mini-Schalter](https://www.amazon.de/dp/B0BTM3WQXN)
- [Li-Po-Batterie](https://www.berrybase.de/lp-402025-lithium-polymer/lipo-akku-3-7v-150mah-mit-2-pin-jst-stecker)
- [4x 2x2.3mm Schrauben](https://www.amazon.de/dp/B09NN4FP6X) (Selbstschneidend)

# Zusammenbau

## Verkabelungsdiagramm

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Wiring/LightGate_Dual.png" alt="wiring" width="400"/>

## Schrittfolge

### Vorbereitung Sensormodul

1. Der Geschwindigkeitssensor wird modifiziert. Die Infrarot-LED-Seite ist markiert (ggf. auf der Platine erkennbar).
2. Die schwarze Abdeckung mit einer Zange entfernen, um die LEDs freizulegen.
3. Eingebaute LEDs mit einer Kneifzange abtrennen (werden nicht mehr benötigt).

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/Speed_Sensor_original.jpg" alt="Sensor Original" width="200"/>  
<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/Speed_Sensor.jpg" alt="Sensor Modifiziert" width="200"/>

4. An die Lötstellen der IR-LED zwei Kabel (ca. 15 cm) anlöten. (+ ist meist beschriftet, aber manchmal fehlerhaft – testen!)
5. Gleiches für den IR-Empfänger.  
   - Beachte: Die Polarität der Empfänger-Diode ist umgekehrt zur LED (langes Bein → Minus, kurzes Bein → Plus).
6. Enden der Kabel mit den neuen Dioden verlöten.
7. Test durchführen:  
   - Sensor mit 3.3V betreiben und prüfen, ob die Dioden korrekt funktionieren (wird oft durch eine LED signalisiert).

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/speedsensor modified.jpg" alt="Sensor modifiziert" width="400"/>

### Verbindung mit dem ESP32

1. Sensor mit dem Lolin32Lite verbinden:
   - VCC → 3V-Ausgang  
   - GND → GND  
   - Digitaler Ausgang → PIN 17  
2. Anzeige-LED anschließen:
   - Vorwiderstand an den Pluspol der LED löten  
   - Widerstand mit dem digitalen Ausgang des Sensors verbinden  
   - Minuspol der LED mit GND verbinden  

Falls nur eine Lichtschranke gebaut wird, kann das Ganze nun ins Gehäuse eingebaut werden.

### Anschluss des RJ45-Adapters für eine zweite Lichtschranke

1. RJ45-Adapter anschließen:
   - 3V-Anschluss des Lolin32Lite → Anschluss 2  
   - GND → Anschluss 7  
   - Anschluss 3 → PIN 16 (Signal der zweiten Lichtschranke)  
   - Anschluss 6 → PIN 26 (Erkennung der zweiten Lichtschranke)  

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/parts connected.jpg" alt="Verkabelte Teile" width="300"/>

2. Bauteile an den entsprechenden Stellen im Gehäuse befestigen.

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/complete_case.jpg" alt="Gehäuse" width="300"/>

### Bau der zweiten Lichtschranke

1. Geschwindigkeitssensor wie zuvor modifizieren.
2. RJ45-Adapter anschließen:
   - VCC → Anschluss 2  
   - Digitaler Ausgang → Anschluss 3  
   - GND → Anschlüsse 6 & 7 (überbrücken)  

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/parts_2nd_lightgate.jpg" alt="Zweite Lichtschranke" width="300"/>  
<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/2nd connected.jpg" alt="Zweite Lichtschranke verbunden" width="300"/>
