# Gathering pertinent information

# Need statment

There is a need for an automatic smart machine which should walk on the rope with carrying a payload

# Introduction

Robotics is an exciting field in engineering and natural sciences. Robotics has already made a significant contribution to many industries with the widespread use of industrial robots for tasks such as assembly, welding, painting, and handling materials. In parallel, we have witnessed the emergence of special robots which can undertake assistive jobs, such as search and rescue, de-mining, surveillance, exploration, and security functions. Indeed, the interest in mobile machines, such as climbing and walking robots, has broadened the scope of investigation in robotics. This volume covers broad topics related to mobile machines in general, and climbing and walking robots in particular.

![LOGO](https://cdn.instructables.com/FMY/I6PF/I2MXWNUZ/FMYI6PFI2MXWNUZ.LARGE.jpg)


# Existing Solutions

These are some already existing solutions,please check the below links.

[How to make a rope climbing robot](https://youtu.be/LDC5t2SaqJ8) | This video is about a rope climbing robot. It is an easy to make robot. Step by step instructions are given on how to make it at home. Its single motor robot which can climb up as well as can climb down. 
-|-
[How to make The Rope Car Robot](https://youtu.be/h0R1OUNKOWg) | Very simple mechanism used to make The Rope Car Robot. A fully automatic rope car which stops for some time at the destination and again come back.
[Rope Climbing Robot](https://youtu.be/BImzhz3UmAc) | The robot has been made using 3 pcs of AX-12 actuators, two F3 brackets and other plastic parts and also CM-5 controller. I have worked on mechanical design and my friend on programming.Robot begins to move when we press U button and grippers open and close with L and R buttons. We can stop it with D button.
[Rope Climbing Robot - First Attempt](https://youtu.be/pgW8TuoIT9E) | The robot uses 3 servo motors.  The "gripper" motors on the ends are Hi-tech 411's.  The "hinge" servo is a Hi-Tech 645MG.  A Maxbotix ultrasonic sensor is used at each end to detect the top and bottom of the rope by sensing the piece of wood at top and the floor at the bottom.  The microcontroller is an arduino pro mini.


Arduino Uno


fig 3.1 Arduino Uno [6]

Arduino is a widely used open source micro controller board based on micro chip,ATmega328P micro controller and developed
by Arduino.cc..The board is equipped with sets of digital and analog input / output (I/O)[ins that may be interfaced to various expansion boards(shields)and other circuits .The board features 14 digital pins and 6 analog pins.It is programmable with the arduino IDE(Integrated Development Environment)via a type B USB cable.It can be powered by a USB cable or by an external 9 volt battery,though it accepts voltages between 7 and 20 volts.It is also similar to the arduino nano and Leonardo. Uses of arduino uno for engineering students has a great benefit in creating their own projects and working model. Arduino board was designed in the Interaction Design Institute Intended for students without a background in electronics and programming concept. Arduino board is an open source platform used to make electronics projects.It consists of both micro controller and part of the software or Integrated Development Environment(IDE) that runs on your P.C ,used to write and upload computer code to the physical board.The platform of an arduino has become very famous with designer or students just starting out with electronics ,and for excellent cause .

Types of arduino boards
unlike most earlier programmable circuit boards, the arduino does not require the separate part of hardware inorder to program a new code on to the board you can just use a USB cable.As well the arduino IDE uses a basic version of C++ ,making it simpler to learn the program. At last , arduino board offers a typical form factor that breaks out the function of the microcontroller into more available package.

Different types of arduino boards
Arduino UNO(R3)

Lilypad Arduino

Red bird

Arduino mega(R3)

Arduino Leonardo

Robot grippers
chinmay fig 3.2 Robot grippers [7]

Robot grippers is used in engineering for automating a process. Gripper is not cheap, that it will effectively work and its specific programming and adaptation is resource consuming .

Types of robot gripper
Robot grippers with 2 fingers These are the simplest robot gripper , suitable for many industrial products and easy to manufacture. Within this group ,different alternatives can be found with opening control, pressure, control, distance control in opening and closing, picking up pieces by inserting the two fingers inside a hole. They can also have pneumatic or electric actuation.

Robot gripper with 2 fingers These are simplest robot gripper ,suitable for many industrial products and easy to manufacture. Within this group ,different alternatives can be found with opening control ,pressure control, distance control in opening and closing ,picking p pieces by inserting the two fingers inside a hole .They can also have pneumatic or electric actuation.

Robot grippers with 3 fingers This type of robot gripper is not used that often since most automation causes can be solved with a two finger gripper. However ,when it is necessary to pick up delicate objects with strength and precision, three fingers grippers are the solution. Besides they adopt even better to non-flat surfaces with articulated fingers.Some examples are Robotiq for UR, Kinova and Robo Cylinder from IAI.

Robot grippers with flexible fingers [26]

Big robot grippers for palletizing

Semi-professional 3D printed Robot grippers

D.C Geared Motor
fig 8 D.C geared motor [8] Fig 3.3 D C Geared motor [8] A geared D.C motor has a greater assembly attached to a the motor .The motor has great assembly attached to the motor is counted in terms of rotations of the shaft per minute and it is termed as RPM.The gear assembly helps in increasing the torque and reducing the speed.

Motor
An electric motor is an electrical machine that converts electrical energy into mechanical energy.Most electric motors operate through the interaction between the motors magnetic field and winding currents to generate force in the form of rotation.Electric motors can be powered by D.C current sources,such as from batteries,motor vehicles or rectifiers or by A.C sources such as from batteries ,motor vehicles or rectifiers by A.C sources such as power grid, inverters or electrical motors.An electric generator is mechanically identical to an electric motors , but operates in reverse direction ,accepting mechanical energy into electrical energy. Electrical motors produce linear or rotatory force and can be distinguished from devices such as magnetic solenoid and loud speakers that convert electricity into motion but do not generate usable mechanical force,which are respectively referred to as actuators and transducers. fig 9 motor [9]

Servo motor
A servo motors is a rotary actuator or linear actuator that allows for precise control of angular or linear position ,velocity and angular or linear position ,velocity and acceleration.It consist of suitable motor coupled to a sensor for position feedback.Servo motor are not a specific class of motor although the term servo motor is often used to refer to a motor suitable for use in a a closed loop control system. Servo motors are used in application such as robotics ,CNC machinery or automated manufacturing.

Servo motor(SG90):


fig 3.4 servo motor (SG90) [10]

wire configuration of the servo motor(SG90)

Brown: Ground wire connected to the ground of system.
Red: Powers the motor typically +5V is used.
Orange: PWM signal is given in through this wire to drive the motor.
SG90 Features:
*Operating voltage is +5V typically

*Torque: 2.5kg/cm

*Operating speed is 0.1 second/60(degree)

*Gear type:plastic

*Rotation:0(degree)-180(degree)

*Weight of motor:9 gram

*Package includes gear horns and screws

Stepper motor
A stepper motor is a brushless D.C electric motor that divides a full rotation into number of equal steps.The motors position can then be commanded to move and hold at one of these steps without any position sensor for feedback as long as the motor is carefully sized to a application in respect to torque and speed.

Unipolar motors:
A Unipolar stepper motor has one winding with center tap per phase. Each section winding is switched on for each direction of magnetic field. Since in this a magnetic pole can be reversed without switching the direction of current, the commutation circuit can be made very simple for each winding. Typically, given a phase, this center tap of each winding is made common: giving three leads per phase and six leads for a typical two phase motor. Often, these two phase commons are internally joined, so the motor has only five leads.

28BYJ48- STEPPER MOTOR
fig 3.5 Stepper motor [11] 

The 28BYJ48 is a small stepper motor suitable for a large range of applications.

FEATURES:

Rated voltage:5V DC

Number of phase:4

Speed variation ratio:1/64

Stride angle-5.625(degree)/64

Frequency:100Hz

DC Resistance:50(ohm) + or - 7%

Idle in-traction frequency >600Hz

Idle out-traction frequency >1000Hz

In-traction torque >34.3mN.m (120Hz)

Self positioning torque >34.3mN.m

Friction torque:600-1200 gf.cm

Pull in torque:300 gf .cm

Insulated resistance >10M(ohm)

Insulated electricity power: 600VAC/1mA/1s

Insulation grade:A

Rise in temperature <40K(120Hz)

Noise <35dB(120Hz, NO LOAD,10cm)

Model:28BYJ-48-5V

Bipolar motors:
Bipolar motors have a single winding per phase. The current in a windings needs to be reversed in order to reverse a magnetic poles, so the driving circuit must be more complicated, typically with H-Bridge arrangement(however there are several off the shelf driver chips available to make this a simple affairs). There are two leads per phase, none are common.

NEMA17:
Fig 3.6 Nema17 [12] 

It is 4.2 kgcm stepper motor for a high torque applications.

FEATURES:

Step angle:1.8(degree)

Number of phase:2

Rated voltage:3.2V

Rated current:1.4A

Resistance per phase:2E

Inductance per phase:2.8 mH

Holding torque:4.2 kgcm

Weight:300 grams

Coil A:Yellow and Red

Coil B:Orange and Brown

Length without shaft:38mm

Shaft length:24mm

Width:42.3mm

TWO CHANNEL RELAY BOARD
fig 3.7 Two channel relay board [13]



Relay breakout board helps to switch AC devices. It has two channels that it can switch. It is compatible with Arduino, AVR,PIC and other microcontrollers. For example the relay operates on 12V DC, hence you need to connect a 12V input to drive it.

RELAY SPECIFICATIONS:-

Relay terminals are accessible with screw terminals.
The on board relay can handle current up to 10A.
RACK AND PINION


fig.3.8 Rack and pinon [14]

A rack and pinion is type of linear actuator that comprises a pair of gears which convert rotational motion into linear motion. A circular gear called "the pinion" engages teeth on a linear "gear" bar called "the rack", rotational motion applied with the pinion causes the rack to move relative to the pinion, there by translating the rotational motion of the pinion into linear motion.

For example, in a rack railway, the rotation of a pinion mounted on a locomotive or a railcar engages a rack between the rails and forces a train up a steep slope.

For every pair of conjugate involute profile, there is a basic rack. This basic rack is the profile of the conjugate gear of infinite pitch radius(i.e. a toothed straight edge).[1]

A generating rack is rack outline used to indicate tooth details and dimensions for the design of a generating tool, such as a hob or a gear shaper cutter.[2]

MECHANISM

The rack and pinion combinations are often used as part of a simple linear actuator, where the rotation of a shaft powered by hand or by a motor is converted to linear motion.

The rack carries the full load of the actuator directly and so the driving pinion is usually small, so that the gear ratio reduces the torque required. This force, thus torque, may still be substantial and so it is common for their to be a reduction gear immediately before this by either a gear or worm gear reduction. Rack gears have a higher ratio, thus require a greater driving torque, than screw actuators.

ROPE AND PULLEY DRIVE


fig.3.9 Rope and pulley drive [15]

A rope and pulley system-that is, a block and tackle is characterized by the use of a single continuous rope to transmit a tension force around one or more pulleys to lift or move a load-the rope may be a light line or a strong cable. This system is included in the list of simple machines identified by renaissance scientists.

If the rope and pulley system does not dissipate or store energy, then it's mechanical advantage is the number of parts of the rope that act on the load. This can be shown as follows.

WORKING

The simplest theory of operation for a pulley system assumes that the pulleys and lines are weightless, and that there is no energy loss due to friction. It is also assumed that the lines do not stretch.

In equilibrium, the forces on the moving block must sum to zero. In addition the tension in the rope must be same for each of it's parts. This means that the two parts of the rope supporting the moving block must each support half the load.

Types of pulley systems:

Fixed
Movable
Compound
IR SENSORS
chinmay

Fig.3.10 IR Sensors [16]

IR sensors or infrared sensors are light based sensor that are used in various applications like proximity and object detection. IR Sensors are used as proximity sensors in almost all mobile phones.

There are two types of infrared or IR Sensors: Trans-missive type and reflective type. In Transmissive type IR Sensor, the IR Transmitter(usually an IR LED) and the IR Detector(usually a photo diode) are positioned facing each other so that when an object passes between them, the sensor detects the object.

The other type of IR Sensor is a Reflective type of sensor. In this, the transmitter and the detector are positioned adjacent to each other facing the object. When an object comes in front of the sensor, the sensor detects detects the objects.

Different applications where IR Sensor is implemented are Mobile phones, Robots, Industrial assembly, Automobiles etc.

UITRASONIC SENSORS


Fig.3.11 ultra sonic sensor [17]

An Ultrasonic sensor is a non-contact type device that can be used to measure distance as well as velocity of an object. An Ultrasonic sensor works based on the properties of the sound waves with frequency greater than that of the human audible range.

Using the time of flight of the sound wave, an Ultrasonic sensor can measure the distance of the objects (similar to SONAR). The Doppler Shift property of the sound wave is used to measure the velocity of an object.

For example: Arduino based Range Finder is a simple project using Ultrasonic Senor i.e. Portable ultrasonic range meter.

BREADBOARD
chinmay

Fig.3.12 Breadboard

A Breadboard is a construction base for prototyping of electronics. Originally it was literally a breadboard , a polished piece of wood user for slicing bread[18]. Because the solderless beardboard does not require soldering, it is reusable. This makes it easy to use for creating temporary prototypes and experimenting with circuit design. For this reason, solderless breadboard are also popular with students and in technological education. Older breadboard types did not have this property. A stripboard and similar prototyping printed circuits boards, which are used to build semi-permanent soldered prototypes or one-offs, cannot easily be reused. A variety of electronic systems may be prototyped by using breadboards, from analog and digital circuits to complete central processing units(CPUs).





