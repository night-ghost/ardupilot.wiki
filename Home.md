# Ardupilot on OpenPilot Revolution
This is a fork of Ardupilot for OpenPilot Revolution/RevoMini boards and derived family of flight controllers. It contain an HAL written from scratch for the following boards:
* OpenPilot Revolution / RevoMini (target revomini_MP32V1F4)
* Airbot F4 (target revomini_airbot)
* Omnibus F4 V2 Pro (target revomini_airbotV2)

How to flash: https://github.com/night-ghost/ardupilot/wiki/Flash-firmware

Once the firmware is flashed the various parameters can be configured using a GCS from the Ardupilot project:

* [Mission Planner](http://ardupilot.org/planner/index.html)

* [APM Planner 2](http://ardupilot.org/planner2/index.html)

* [MAVProxy](http://ardupilot.github.io/MAVProxy/html/index.html)

Other then the Ardupilot parameters there are [HAL parameters](https://github.com/night-ghost/ardupilot/wiki/HAL-Parameters) specific for this HAL.

###  OpenPilot Revolution / RevoMini
![Revo Ports](http://opwiki.readthedocs.io/en/latest/_images/revo-ports-2.jpg)
From the [Readme](https://github.com/night-ghost/ardupilot/blob/RevoMini/libraries/AP_HAL_REVOMINI/boards/revomini_MP32V1F4/1_read_ME.md) for this board:

> I tried to maintain compatibility with the OpenPilot documentation. The main difference - FlexiPort can be Serial and external I2C port is on pins 7&8 of Input port. But this can be changed by HAL_FLEXI_I2C parameter

> Main Port - telemetry, Serial1. As a variant it can be used as SBUS input with hardware inverter (Parameter HAL_UART_SBUS) FlexiPort - OSD, Serial2

> Input Port - PWM input is not supported - this is general trend pin 1 of Input port is GND pin 2 of Input port is +5 pin 3 of Input port is 1st PPM/SBUS/DSM input or Servo9 (if you use RC via UART) pin 4 of Input port is 2nd PPM/SBUS/DSM input or Servo10 - same pins 5&6 of Input port are Tx and Rx of Serial3 (for GPS) pins 7&8 of Input port are SCL and SDA of external I2C (or Tx and Rx for SoftSerial if I2C moved to FlexiPort) - or Servos 7&8

> Output Port for MOTORs Connect to PWM output pins in ArduCopter, CleanFlight or OpenPilot order, and set parameter HAL_MOTOR_LAYOUT accordingly

> 5&6 PWM Output pins are Rx and Tx of Serial4 - but only for quads or planes

> also pins 1&2 of OutputPort can be used as servos, in this case connect motors to pins 3-6 in ArduCopter order

> PWM input is not supported - this is general trend

> OpLink port

> DSM satellite can be connected to Oplink port (hardware Serial5) or to PPM inputs (pins 3&4 of input port)

> binding of DSM satellite can be done in 2 ways:

>     with some additional hardware - managed stabilizer 3.3 volts.
>     directly connected to 3.3v, binding will require short power off

> Connection to OpLink port Pin 1 is Gnd, pin 2 is +5(DSM sat requires 3.3!) pin 3 is Rx pin 4 is Enable for 3.3 stab.

> Airspeed & RSSI

> Pins Servo5 & Servo6 can be used as Analog Input for Airspeed sensor and/or RSSI, connection:

> Servo5 = 48 Servo6 = 47

> LEDs

> All valuable info indicated by 2 LEDs of RevoMini Blue led: system state Very fast blinking - initializing Blinking - ready to arm Double blinging - pre-arm check failed Solid - armed blinking in flight - failsafe

> Green led: GPS state Dark: no fix Blinking: number of blinks shows number of sats minus 6, so if there is 10 sats LED will blink in 4 pulses

### Airbot F4
This board REQUIRES external Baro and Compass via I2C bus, eg. GY-652 or GY-86.

### Omnibus F4 V2 Pro
Default connection: Telemetry to UART1 (Serial3 in MP) GPS to UART6 (Serial2) Built-in OSD is Serial5.

This board REQUIRES external Compass via I2C bus.

Built-in OSD can be configured via files in root directory of SD card:

    eeprom.osd for configuration, and
    font.mcm for fonts (this file will be deleted after flashing)

Also supported connection to built-in OSD with CT from my MinimOSD (https://github.com/night-ghost/minimosd-extra)

    set HAL_CONNECT_COM parameter to 5, then reboot / power cycle
    USB will be connected to OSD after reboot, supported load/store/fonts in MAVLink mode

OSD will work better when VSYNC out from MAX connected to PC3 (R8 to Vcc).
