An autopilot is a device used to control the trajectory of a vehicle with no or limited intervention by a human. Basic autopilot operations can be performed by cheap microcontrollers, such as Arduino. 

### Microcontrollers

Small and lightweight microcontrollers can pilot small vehicles where each gram and square inch counts. For example, Arduino Nano board is 0.73" x 1.70" and weights 5 grams. 

Microcontrollers also consume much less power than regular computers, which is a big plus for things running on batteries. For example, Arduino UNO board consumes around 0.150W (compare to 1.5W consumed by Raspberry PI 2). Reading various analog and digital sensors and controlling motors is what microcontrollers do best.

Microcontrollers usually have pretty modest compute power: small memory, slow clock, no floating point unit, singe thread of execution, and very basic operating system. For example, Arduino UNO has 32KB of flash memory, 2KB of SRAM, and 16MHz clock (compare to 1GB of RAM and 900MHz clock of Raspberry PI 2). 

### GN&C

Autopilots typically perform three main functions: guidance, navigation, and control (GN&C). 

* *Guidance* refers to the determination of the vehicle's desired location/path, velocity, and attitude (orientation).
* *Navigation* refers to the determination of the vehicle's current location, velocity, and attitude.
* *Control* refers to steering control needed to get the vehicle from the currrent to the desired location, velocity, and attitude.

General GN&C principles apply equally to boats, cars, planes, helicopters, rockets, and everything else that moves, can be steered, and has a mission.  

### Instruments

* Sensor drivers
* Filters
* Controllers
* Actuators

...

### Sentences

...

### Message Bus

![Auto Pilot Architecture](images/The Pilot Architecture.jpg)
