## Basics
Electricity is the flow of electrons through a conductor, free electrons flow from one atom to the next. There are three primary parameters to keep in mind with electricity: pressure, current, and resistance. Electricity flowing through wires is similar to a closed system of water pipes with a pump pushing the water. If the pump creates a difference in pressure between two points in the pipes, then water will flow from one point to the other. This flowing water is able to do work (such as turning a waterwheel). 

Electric pressure, or electric potential difference, is measured in _volts_. The actual flow of electric charge is known as electric current and is measured in _amps_. Anything that resists the flow of the electric current provides resistance, which is measured in _ohms_.

The relationship between the potential difference (volts), current (amps), and resistance (ohms) is a well known mathematical equation knows as Ohm's law. 

![img](http://latex.codecogs.com/svg.latex?I%3D%5Cfrac%7BV%7DR)

Where I is current (amps), V is potential difference (volts), and R is resistance (ohms). This means that if you increase the resistance in a circuit, while keeping the same voltage, it will lower the current. If you increase only the voltage, it will increase the current. Etc.

Each of the major functions of the weather station consists of a separate circuit, connected to different pins of the Raspberry Pi.
## Buzzer Circuit
The buzzer circuit is a simple one-transistor audio amplifier. The Raspberry Pi provides 5 volts of electricity and 1.5 amps of current to the buzzer. Sound volume is controlled primarily by current. The 1.5 amps from the Pi directly is not enough to make the buzzer very loud. Because of this, we add a transistor. A transistor consists of a collector and emitter. The flow of electricity through these is controlled by the base. When electric current is applied to the base (at a higher voltage then the emitter), it allows current to flow through the collector and emitter. The actual current through the transistor is a ratio of the currents between the collector and emitter, and to the base.

[[images/buzzerCircuit.png]]

To ensure that the voltage (or specifically the electric potential difference) to the base of the transistor is higher, we put a resistor there. The transistor amplifies the signal passing through the collector to the emitter (in our case per the transistor's data sheet by a factor of at least 60) and makes the buzzer louder.

## DHT11 Sensor Circuit

The DHT11 sensor circuit is very simple, as most of the components are packaged together into a small module. The power, ground, and data pins merely need to be connected to the appropriate pins on the Raspberry Pi. Note that it is important to connect the pins properly, as the sensor circuit could overheat and possibly melt if wired incorrectly.

## LED Circuit

The LED circuit consists of a light-emitting diode and a resistor. A diode is a component that only allows electric current in one direction. LEDs also emit light when current flows through the diode. LEDs can only handle a small number of amps, so a resistor is used to limit the current. 

[[images/ledCircuit.png]]