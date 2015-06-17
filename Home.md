Welcome to the FASTLED-using-a-push-button-to-switch-entire-installations-ON-and-Off wiki!

### Work still in progress


Using a push button to switch entire installations ON and OFF
On large installation of LED strips there are some issues. 

You should plug the power supply first and let it settle to avoid voltage swings. When connected to the strips there is around 1mA quiescence current per LED, that sums up to 144mA per meter; 1440mA for 10 meters.


If you want to make a switch controlled by Arduino or Teensy the board has to run all the time and you have to read the push button constantly, even if the light installation is off. 
As the button cannot be read during a loop you have to use valuable interrupt pins (especially on Arduinos) to make sure the button press is not “overlooked”.


Certainly one can achieve the same with a beefy ON_OFF switch 
like this, 

![30a toggle switch](https://cloud.githubusercontent.com/assets/5471090/8201480/c4b0b526-14d1-11e5-9396-ee7772e520ce.jpg)

### but we want to have a slick tiny push button 
(e.g. for those who use the push button included in most 
incremental encoders).


 
### This tutorial shows a small external circuit for a latching push button 
### You will get:
-	Low cost: components less than 2$
-	High current capabilities: typical 30A; can be up to 80A depending on the MosFet
-	Output current is easily scalable
-	Select state when initially plugged in: OFF or ON
-	No code to handle in your sketch
-	No pins required from your µController
-	No quiescence current draw from your LED strips 

### Wait: if 3A is enough for you stop reading further and just turn to Adafruit
https://www.adafruit.com/products/1400
They are using just the same principle.

### Not enough? I can understand you. Let’s dig into the details:


### Understanding the circuit

I have selected this circuit:

![schematic 01 basic](https://cloud.githubusercontent.com/assets/5471090/8201488/ee32696c-14d1-11e5-9b5c-656951361000.jpg)

 

It consists of the logic part (two NAND gates) and the power part (P-Channel MosFET)

Certainly, based on your power needs you also could use a Transistor or Relay.
However, a common transistors rarely go above 1-2A; and for a [Relay](http://www.dx.com/p/1-channel-5v-30a-high-power-relay-module-for-arduino-8051-avr-pic-dsp-arm-153000#.VYElHfntlBc) you need an additional driver Transistor that can handle the coil current. Don’t forget the [fly back diode](https://en.wikipedia.org/wiki/Flyback_diode)!


#The choice for LED strips is a P-Channel MosFet.

Please stay away of N-Channel MosFETs because when switched off they cut off the ground while +5V is still on, and will damage your LED strip.
A quote from [Adafruit’s Uberguide](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices) on Neopixel:

-	Avoid connecting NeoPixels to a live circuit. If you simply must, always connect ground first, then +5V, then data. Disconnect in the reverse order.

-	If powering the pixels with a separate supply, apply power to the pixels before applying power to the microcontroller.

#The Logic:
NAND gates have this logic:
![nand logic all](https://cloud.githubusercontent.com/assets/5471090/8201596/c164b38a-14d2-11e5-8468-94326bf2e4be.jpg)

As we tie the both inputs together the logic is reduced to this:
![nand logic reduced](https://cloud.githubusercontent.com/assets/5471090/8201600/cbf58be4-14d2-11e5-9e01-ac345f857dba.jpg)


