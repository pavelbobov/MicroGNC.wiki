An autopilot is a device used to control the trajectory of a vehicle with no or limited intervention by a human. Basic autopilot operations can be performed by cheap microcontrollers, such as Arduino. 

Small and lightweight microcontrollers can pilot small vehicles where each gram and square inch counts. For example, Arduino Nano board is 0.73" x 1.70" and weights 5 grams. Microcontrollers also consume much less power than regular computers, which is a big plus for things running on batteries. For example, Arduino UNO board based on ATMega 328P microcontroller consumes around 0.150W (compare to 1.5W consumed by Raspberry PI 2). 

Reading various analog and digital sensors and controlling motors is what microcontrollers do best. However, they usually have pretty modest compute power: small memory, slow clock, no floating point unit, singe thread of execution, and very basic operating system. For example, classic Arduino UNO has 32KB of flash memory, 2KB of SRAM, and 16MHz clock (compare to 1GB of RAM and 900MHz clock of Raspberry PI 2). Microcontrollers software development should take into account these limitations.

Autopilot is feedback control systems that perform three main functions: guidance, navigation, and control (GN&C). 

* *Guidance* refers to the determination of the vehicle's desired location/path, velocity, and attitude (orientation).
* *Navigation* refers to the determination of the vehicle's current location, velocity, and attitude.
* *Control* refers to steering control needed to get the vehicle from the currrent to the desired state.

![GN&C System Block Diagram](images/GNC Block Diagram.gif)

MicroGNC library provides a framework for building GN&C systems using microcontrollers. Because it was originally designed for a 'Raider of The Pacific' sailboat autopilot, the library has a bias to the marine domain (just like most of the navigation instruments and navigation as such). The general GN&C principles however apply equally to boats, cars, planes, helicopters, rockets, and everything else that moves, can be steered, and has a mission.

### Primitives

Navigation deals with space and time. The library includes classes *Point* and *Arc* to represent latitude/longitude points and great-circle arc from start to end point. Arc class provides methods to compute great-circle arc length, initial bearing, and signed great-circle distance from a given point a.k.a. cross-track error (XTE).

 To represent dates and times the library uses 'tm' structure similar to the one provided by standard C time.h library.
### Sentences

To standardize data exchange between different components of the system, the components must use an agreed-upon data schemas. Sentences are data structures in text format. 

MicroGNC library uses NMEA 0183 sentences format. NMEA 0183 is a proprietary protocol issued by the National Marine Electronics Association for use in boat navigation and control systems. 

Example sentence (RMC - Recommended Minimum Navigation Information):

<code>$GPRMC,123519,A,4807.038,N,01131.000,E,022.4,084.4,230394,003.1,W*6A</code>

So far the library provides helper classes to parse and construct the following NMEA sentences described on publicly available sources, such as [http://www.catb.org/gpsd/NMEA.html](http://www.catb.org/gpsd/NMEA.html):

* RMC - Recommended Minimum Navigation Information
* WPL - Waypoint Location
* BWC - Bearing & Distance to Waypoint - Great Circle
* MWV - Wind Speed and Angle
* HDG - Heading - Deviation & Variation
* RSA - Rudder Sensor Angle
  
### Instruments

Arduino is a prototyping platform typically for DIY enthusiasts. It is seldom used together with GN&C products by Boeing, Lockheed Martin and Raytheon. Arduino projects typically deal with assorted sensors and other devices that do not follow single hardware and software communication protocols such as NMEA or SeaTalk. 

![Auto Pilot Architecture](images/The Pilot Architecture.jpg)

For example, autopilot for 'Raider of The Pacific' deals with Adafruit Ultimate GPS over serial interface (yes, it talks NMEA), 9-axis (Gyro + Accelerometer + Compass) MEMS MotionTracking™ device MPU-9250 over I2C bus, anemometer RX23U with proprietary undocumented protocol, Arduino Motor Shield controlling 2 DC motors, plus a few analog rotation sensors and hall effect sensors.

While the hardware protocols are different, drivers for all these devices can use common software interface. Base class *Instrument* in MicroGNC library provides a simple interface for such drivers. This interface can be used by sensors and actuators drivers as well as by pure software components such as filters and controllers.

```
class Instrument {
protected:
  const char* id;
  Instrument(const char id[]) : id(id) {}
public:
  virtual ~Instrument() {}
  const char* getId() { return id; }
  virtual char* getSentence(char[] /* sentence */, size_t /* maxSize */) { return NULL; }
  virtual bool putSentence(const char[] /* sentence */) { return false; }
};
```
Each instrument must have a unique string ID that must be passed to Instrument constructor during construction of the subclass instance. Subclasses of *Instrument* override methods getSentence() and putSentence() to read and write sentences from/to the instrument.

So far the library includes two *Instrument* implementations: *StreamTalker* and *CourseComputer*. *StreamTalker* reads and writes sentences starting with '$' character and ending with new line character '\n' from/to the stream passed in the constructor.  *CourseComputer* instrument uses RMC (recommended minimum navigation information) and WPL (waypoint location) NMEA sentences as input to compute BWC sentence (great circle bearing & distance to waypoint).
...

...

### Bus

In the big world, various instruments that meet the NMEA or SeaTalk standard are physically connected to one central cable, known as a *backbone*. In MicroGNC library the hardware backbone is replaced by software *Bus*.  Bus::exchange() method reads sentences from each instrument subscribed to the bus and broadcasts the messages to all the other instruments.
 
```
class Bus {
protected:
  Instrument* instruments[MAX_INSTRUMENTS];
  size_t      numInstruments;
public:
  Bus();
  Instrument**  getInstruments() { return instruments; }
  size_t        getNumInstruments() { return numInstruments; }
  Instrument*   getInstrumentById(char* id);
  bool subscribe(Instrument* instrument);
  void broadcast(const char sentence[], const char senderId[]);
  void exchange();    
};
```

Monitoring as well as some guidance and control operations could be performed by a remote console. Also in some cases complex control could be offloaded from micro-controller to a more powerful computer. The console or another computer could also use a bus similar to the one used by the vehicle. The two buses could be joined by StreamTalkers connected by radio or satellite channels.  

![Bus](images/MessageBus.gif)

Standard NMEA consoles, such as [Full Navigation Console](https://github.com/OlivierLD/fullnmeaconsole) or [OpenSkipper](http://openskipper.org/) could be used to monitor NMEA data received from the vehicle.

### Examples

#### Course Computer

#### Sailboat
[Raider of The Pacific](http://raider1.com) sailboat autopilot.