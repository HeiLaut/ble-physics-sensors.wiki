# 3D-Printed Parts

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/3dp.jpg" alt="3dp" width="400"/>

Enclosure top and bottom, side walls with corresponding cutouts, screw for fixing the light barrier to a 10 mm rod, short threaded rod for lateral attachment of the light barrier.

# Components

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/Parts_overview.jpg" alt="Parts" width="400"/>

- [Esp32 Lolin Lite](https://www.amazon.de/AZDelivery-LOLIN32-Bluetooth-kompatibel-Arduino/dp/B086V8X2RM/ref=sr_1_1?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=3R1G2TCRRGV3Q&dib=eyJ2IjoiMSJ9.oNJbRfCZ-fu_vozIfxLCtY9qu7DFvaJN5enfB0y6w87pIrrZFjz9K9IF7jQOy53l8CyPN5rkBahlAhXySJ1DvCvjElbSUpSKyELMz6R-fSlkvvR0YEJqjLmfYff9-QPO1bQiu6-spCC1fguYT33vIa4K7XMyZr2NbbmUZ-qyGfxerSTB-noMErUYCIc--2Ex.dFkK0USppelZt4SSFPPzkiD4nzF4Y0sWoRt2Ku4YRiY&dib_tag=se&keywords=lolin32+lite&qid=1727697770&sprefix=lolin32+lit%2Caps%2C143&sr=8-1) (cheaper on Aliexpress, USB-C version also available there)

- [Speed measurement module](https://www.amazon.de/Geschwindigkeitsmesssensor-Geschwindigkeitsmessmodul-Optokoppler-Messkomparator-MCUArduino/dp/B0DFLQK1VB/ref=sr_1_2?dib=eyJ2IjoiMSJ9.1-tT5ORU0izQnjlR2FXdEG3wwxIZsCgIv1nrMGa5sSNr_0TDmICOV51UXhTnjBx0QGSiwWVCTHRIRsV9vysM3Ox0YfeHfTto763cAV4qPwVj7YQ86_vaedb1A8uGSyhioDYwEKJtlHsWwR8c4zyp5gcR_nJbfMcFWowo4cj4abld76mjkvTzn5L9gFpH0MnG8s4ADLalPAn0ZCl--bxp6goHelrDyruXr_H237nziagnAk5uS3Qk_b4hxwhc6r5OQT29J0GFtacOPhqimhnSBjvacfnDxfRIN2ihJRfANY6ypfzcCU_51pDHUMJJ9ssjYZ6nTCs82h6i-xcKvyoczHmkCt8jpye4GZ1HvvDH4hRZZPwnCZNNzwEClxrvn1QtPtU2eLJbQNsPG2S1p6DHkY5FVKWOaG4GECvaQScx2ae1sIdZUdPGtM5Cvz0EnfbR.fJSoRrCtq5MAjR98QHQyTdhU6MolKmz1BGwuovRSXFc&dib_tag=se&keywords=geschwindigkeitsmessmodul&nsdOptOutParam=true&qid=1736542418&sr=8-2)

- [RJ-45 Breakout](https://www.amazon.de/PENGLIN-Breakout-horizontale-Testplatine-PCB-Platine/dp/B0C1YWSSZR/ref=sr_1_3)

- [5mm IR LED and IR Receiver Diode](https://www.amazon.de/BGTXINGI-Paar-Infrarot-Diode-Emission-IR-Empf%C3%A4nger/dp/B09NDMGVSV)

- 5mm LED with series resistor

- [Mini switch](https://www.amazon.de/Gebildet-Kippschalter-Schiebeschalter-Positionen-Verriegelung/dp/B0BTM3WQXN)

- [Li-Po Battery](https://www.berrybase.de/lp-402025-lithium-polymer/lipo-akku-3-7v-150mah-mit-2-pin-jst-stecker)

- [4 self-tapping screws (2x2.3mm)](https://www.amazon.de/Selbstschneidende-Kreuzschlitz-Blechschrauben-Kohlenstoffstahl-Holzschrauben/dp/B09NN4FP6X)

# Assembly

## Wiring Diagram

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Wiring/LightGate_Dual.png" alt=wiring width="400"/>

## Steps

### Preparing the Sensor Module

First, the speed sensor is modified. The housing is marked to indicate which side the infrared LED is on. This is sometimes also indicated on the circuit board.

First, remove the black cover with pliers to expose the built-in LEDs. These are clipped off with wire cutters as they are no longer needed.

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/Speed_Sensor_original.jpg" alt="Parts" width="200"/>
<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/Speed_Sensor.jpg" alt="Parts" width="200"/>

Solder two 15 cm wires to the infrared LED solder pads (see image). The + pole is usually labeled, but some sensors have incorrect markings, so it's best to test which pad is ground.

Similarly, solder the wires for the infrared receiver. The receiver diode’s polarity is opposite to the LED’s: the long leg goes to the negative pole, and the short leg to the positive pole.

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/speedsensor modified.jpg" alt="Parts" width="400"/>

Solder the diodes to the wire ends.

Now, test the sensor with the new diodes by connecting 3.3V to the sensor and checking if it responds when the diodes face each other. A built-in LED usually indicates activation.

### Connecting to the ESP32

Connect the sensor to the Lolin32Lite:
- VCC to the 3V output,
- GND to GND,
- The sensor’s digital output to PIN17.

The LED can now be connected:
- Solder a resistor to the LED's positive pole and connect it to the sensor’s digital output.
- Connect the LED’s negative pole to GND.

If only one light barrier is being built, the setup can now be placed in the housing.

### Connecting the RJ45 Adapter for a Second Light Barrier

For dual light barriers, connect the RJ45 adapter:
- 3V of the Lolin32Lite to pin 2,
- GND to pin 7,
- Pin 3 to PIN16 (receiving the second sensor's signal),
- Pin 6 to PIN25 (detects the second sensor).

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/parts connected.jpg" alt="Parts" width="300"/>

Now, place the components in the housing.

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/complete_case.jpg" alt="Parts" width="300"/>

### Building the Second Light Barrier

Modify the second speed sensor as described earlier.

Connect the RJ45 adapter:
- VCC to pin 2,
- Digital output to pin 3,
- GND to pins 6 AND 7 (can be bridged).

<img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/parts_2nd_lightgate.jpg" alt="Parts" width="300"/> <img src="https://github.com/HeiLaut/ble-physics-sensors/blob/main/Light%20Gate/Pictures/Instructions/2nd connected.jpg" alt="Parts" width="300"/>
