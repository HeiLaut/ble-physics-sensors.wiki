# Preface
For programming the esp 32, you'll need to add it to the Arduino board manager. (https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)

the programs for the esp32 need some libraries to work with the sensors and phyphox. All libraries can be found in the library manager of the Arduino ide. 

[Force-Gauge](https://github.com/HeiLaut/Physics-Arduino-Sensors/wiki/Building-Instructions#1-force-gauge)

[Ultrasonic-Rangefinder](https://github.com/HeiLaut/Physics-Arduino-Sensors/wiki/Building-Instructions#2-ultrasonic-rangefinder)

[Laser-Rangefinder](https://github.com/HeiLaut/Physics-Arduino-Sensors/wiki/Building-Instructions#3-tof-rangefinder)

# 1 Force Gauge

## What is it?
<img src="https://github.com/HeiLaut/Physics-Arduino-Sensors/blob/main/images/force_top.JPG" width=50% height=50%>

A digital force-gauge can be a handy tool to demonstrate forces to the students and measure changing forces for a period of time.

## What do I need?

- an esp32 d1 mini
- a 1 kg load cell and a HX711 AD module. (Mostly sold together for about 5-10€).
- a 6x6mm microswitch
- two m5x40 screws
- a m4x20 screw and a 4x40 screw with a hook
- 4 m2.6 screws
- 6 short wires
- a 3d-printer
- a soldering iron
- a micro-USB-data-cable
- hot glue

## Can we start now?

First, you have to solder the load cell to the HX711 Amplifier Board and connect it to the esp32. Also you have to solder the switch via two short cables to the board. The wiring diagram shows how to do it. (Of course, you can choose different I/O ports, then you just have to change the code)

![wiring diagram](https://github.com/HeiLaut/Physics-Arduino-Sensors/blob/main/Arduino-files/load_cell_esp_phyphox/circuit_Steckplatine.png)

When you have connected all properly you can now program the esp32.


You need these libraries:
- HX711_ADC.h
- phyphoxBle.h
- Button.h

When you added the esp and the libraries to the Arduino IDE you can download the [ino-file](https://github.com/HeiLaut/Physics-Arduino-Sensors/blob/main/Arduino-files/load_cell_esp_phyphox/load_cell_esp_phyphox.ino) from this repository and flash it to the esp32.


For a fast test, you can open the serial monitor to see if data is coming in.

If not:
- be sure you have connected the components to the correct pin
- be sure you have chosen the esp32 - d1 mini from the board manager

Now you maybe have to tune your load cell to show the correct numbers:

put a known mass on the load cell (must be fixed somewhere) and read out the data via the serial monitor. If it is the correct number - fine - nothing else to do.
If not you have to search for the following function in the Arduino-code:  `LoadCell.setCalFactor(741.896)`
Tweak around the number using the triad to find the correct one.

The last part is the easiest.

## How to build the case?

Just download all the 3dp-files and send them to a 3d printer or a 3d print service and put them together as shown below:

![assembly_](https://user-images.githubusercontent.com/66202132/158053007-bf1a1edb-82b2-4b2e-8726-53554156a86c.png)

# 2 Ultrasonic Rangefinder

## What is it?
<img src="https://github.com/HeiLaut/Physics-Arduino-Sensors/blob/main/images/distance_1.JPG" width=50% height=50%>

An Ultrasonic Sensor, which can measures the distance to the sensor box depending on the time. With this box you can measure the movement of bodies, like a car rolling down a ramp.

## What do I need?

- an esp32 d1 mini

- a Gesponsert HC-SR04 ultrasonic module
- a m4x20 screw (with a knob to turn)
- a 6x6mm microswitch
- 4 1.2x4 screws or hot glue
- a 3d-printer
- a soldering iron
- a micro-USB-data-cable
- hot glue

## Can we start now?

First solder the HC-SR04 and the microswitch to the esp32-d1-mini as shown below:

<img src="https://github.com/HeiLaut/Physics-Arduino-Sensors/blob/main/Arduino-files/us_distancemeter/circuit.png" width=50%>

When you have connected all properly you can now program the esp32.

The .ino-file can be found [here](https://github.com/HeiLaut/Physics-Arduino-Sensors/blob/main/Arduino-files/us_distancemeter/us_distancemeter.ino)

You need these libraries:
- phyphoxBle.h
- NewPing.h
- Button.h
- QuickStats.h


For a fast test, you can open the serial monitor to see if data is coming in.

If not:
- be sure you have connected the components to the correct pin
- be sure you have chosen the esp32 - d1 mini from the board manager

## How to build the case?

Just download all the 3dp-files and send them to a 3d printer or a 3d print service and put them together as shown below:

![asembly_us](https://user-images.githubusercontent.com/66202132/158245479-04143661-8875-47f5-83cf-a28636afffea.png)


# 3 ToF-Rangefinder

<img src= "https://user-images.githubusercontent.com/66202132/158675700-84bfc163-d763-4342-9737-9fae2596c06f.jpg" width = 50% height = 50%>

Instructions coming soon.

Wiring:

<img src="https://user-images.githubusercontent.com/66202132/158758808-9a2749e0-6b1e-4ca1-88f5-71b5ade1c09e.png" width = 70%>

