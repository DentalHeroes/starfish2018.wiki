# Parts
## Parts List
* [Raspberry Pi Zero W](https://www.raspberrypi.org/products/raspberry-pi-zero-w/)
  * Note: purchased [Vilros Raspberry Pi Zero W Complete Starter Kit](http://a.co/ajcPMC6)
* [DHT11 analog temperature & humidity sensor](https://components101.com/dht11-temperature-sensor)
* Red LED
* 200Ω resistor 
* 1KΩ resistor 
* 5V passive piezo buzzer
* NPN Transistor
* Breadboard
* Wiring
## Wiring
[[images/wiringFritzing.png]]
## Notes
* LEDs are polarity-sensitive, electricity can only flow through them in one direction. The current flows from the negative (cathode) side to the positive (anode) side. If you wire the LED backwards it will simply not light up. The negative, cathode, pin will be the shorter pin on the LED and also the pin nearest the flat edge of the outer casing.

     [[images/led.png]]
* The piezo buzzer is also polarity-sensitive. A small plus (+) symbol is engraved in the plastic over the positive pin.
* The NPN Transistor has three pins, known as the base, collector, and emitter pins. The pins can be determined by noticing the flat end of the outer casing and referencing the datasheet for the component:

     [[images/transistor.png]]
* Resistors are color coded to identify their value. Each color represents a digit, multiplier, and tolerance. The resistors used use the colors red, black, brown, and gold.

     | Color | Digit | Multiplier | Tolerance (%) |
     | :--- | :--- | :--- | :--- |
     | Black | 0 | 10^0 (1) ||
     | Brown | 1 | 10^1 (10) | 1 |
     | Red | 2 | 10^2 (100) | 2 |
     | Gold | | 10^-1 (0.1) | 5 |

     The first two colors indicate the value, multiplied by the third color multiplier, and the resistor has a tolerance indicated by the fourth color. The two resistors used are:

     [[images/resistor200.png]]

     | Red | Black | Brown | Gold |
     | --- | --- | --- | --- |
     | 2 | 0 | 10 | 5 |

     20 * 10 (200) with a 5% tolerance
                
     [[images/resistor1k.png]]

     | Brown | Black | Red | Gold |
     | --- | --- | --- | --- |
     | 1 | 0 | 100 | 5 |
     
     10 * 100 (1000) with a 5% tolerance
