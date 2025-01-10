First, the speed sensor is modified. The housing is marked to indicate which side the infrared LED is on. This is also partially marked on the circuit board. First, the black cover is removed with pliers, exposing the built-in LEDs. These are cut off with wire cutters and are no longer needed.

Next, two wires approximately 15 cm in length are soldered to the solder points of the infrared LED (see illustration). Normally, the positive (+) pole is labeled. However, the labeling is incorrect on some sensors, so it's best to test which solder point is the ground.

Similarly, the wires for the infrared receiver are soldered. The polarization of the receiver diode is exactly opposite to that of the LED. The long leg of the diode must be connected to the negative (-) pole, and the short leg to the positive (+) pole. Normally, the positive and negative poles of the receiver and emitter diode are directly opposite each other (see illustration).

The diodes are then soldered to the ends of the wires.

It is recommended to perform an initial test to see if the sensor works with the new diodes. To do this, connect approximately 3.3 V to the sensor and test if the sensor responds when the two diodes are held opposite each other. This is usually indicated by the built-in LED.

Next, the sensor is connected to the Lolin32Lite. VCC is connected to the 3V output, GND to GND, and the digital output of the sensor to PIN17.

The display LED can now be connected to the sensor. To do this, a resistor is soldered to the positive (+) pole of the LED, which is then connected to the digital output of the sensor. The negative (-) pole of the LED is connected to GND (sensor or Lolin32Lite).

If only a single light barrier is to be built, the entire assembly can now be installed in the housing.

For the dual light barrier, the RJ45 adapter is now connected. This will then supply power to the second light barrier and simultaneously receive the signal.

To do this, the 3V connection of the Lolin32Lite is connected to terminal 2, GND to terminal 7. Terminal 3 is connected to PIN 16 of the Lolin32Lite. This is where the signal from the second light barrier arrives. Terminal 6 is connected to PIN 25. This serves to detect at the start of the sensor that a second light barrier is connected.

Now the components are installed in the appropriate places in the housing.

Building the second light barrier. First, the speed sensor is modified with the (light) diodes just like the first one.

Now, only the RJ45 adapter needs to be connected. VCC is connected to terminal 2, the digital output to terminal 3, and GND to terminals 6 AND 7 (can be simply bridged).