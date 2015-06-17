Welcome to the FASTLED-using-a-push-button-to-switch-entire-installations-ON-and-Off wiki!

### Work still in progress


Using a push button to switch entire installations ON and OFF
On large installation of LED strips there are some issues. You should plug the power supply first and let it settle to avoid voltage swings. When connected to the strips there is around 1mA quiescence current per LED, that sums up to 144mA per meter; 1440mA for 10 meters.


If you want to make a switch controlled by Arduino or Teensy the board has to run all the time and you have to read the push button constantly, even if the light installation is off. 
As the button cannot be read during a loop you have to use valuable interrupt pins (especially on Arduinos) to make sure the button press is not “overlooked”.


Certainly one can achieve the same with a beefy ON_OFF switch 
like this, but we want to have a slick tiny push button 
(e.g. for those who use the push button included in most 
incremental encoders).
https://cloud.githubusercontent.com/assets/5471090/8201480/c4b0b526-14d1-11e5-9396-ee7772e520ce.jpg


 
This tutorial shows a small external circuit for a latching push button 
You will get:
-	Low cost: components less than 2$
-	High current capabilities: typical 30A; can be up to 80A depending on the MosFet
-	Select state when initially plugged in: OFF or ON
-	No code to handle in your sketch
-	No pins required from your µController
-	No quiescence current draw from your LED strips 

Understanding the circuit

I have selected this circuit:
 

It consists of the logic part (two NAND gates) and the power part (P-Channel MosFET)

Certainly, based on your power needs you also could use a Transistor or Relay.
However, a common transistor rarely goes above 1-2A; and for a Relay you need an additional driver Transistor that can handle the coil current. Don’t forget the fly back diode!

The choice for LED strips is a P-Channel MosFet.

Please stay away of N-Channel MosFETs because when switched off they cut off the ground while +5V is still on, and will damage your LED strip.
A quote from Adafruit’s Uberguide on Neopixel:
•	Avoid connecting NeoPixels to a live circuit. If you simply must, always connect ground first, then +5V, then data. Disconnect in the reverse order.
•	If powering the pixels with a separate supply, apply power to the pixels before applying power to the microcontroller.

The Logic:
INPUT	OUTPUT
A	B	A NAND B
0	0	1
0	1	1
1	0	1
1	1	0
NAND gates have this logic.		As we tie the both inputs together the 
					logic is reduced to this: 
INPUT	OUTPUT
A	B	A NAND B
0	0	1
		
		
1	1	0







The NAND gate simply inverses the signal applied

Initial State (when powered ON):
C1 pulls NAND 1 to Low, 
Output = High

PNP MosFet is switched OFF

In addition the Output of NAND 1 = High,
loads C2 










Button Pressed: 
The C2 pulls NAND 1 to high, 
Output = Low

PNP MosFet is switched ON

In addition the Output of NAND 2 = High,
what reloads C1 





Now the part where the trouble starts:
Selecting the Logic IC
Mosaic Industries quotes: “Any CMOS NAND gate can be used, including Schmitt trigger gates. In fact, any inverting devices can be used with minor changes to the circuit: a hex inverter, open collector inverters, NAND or NOR gates, transistors, FETs or MOSFETs.”

My choice was an IC from the 7400 family, the SN74LS02N; built the circuit and nothing worked as promised!
I found that there are a myriad of ICs out there and they have little but mean differences in their pinouts. To top it off, the data sheets do not always have such handy schematics:












Make sure you have the exact datasheet for the IC you are using. 
Little differences in naming can make a big difference in pinout.
Sketch a logic circuit as shown above. A, and B are inputs, Y is output.

Selecting the MosFET
MosFETs use the Field Effect to close the gap between Source and Drain. 



In a Nutshell: 
Source can be compared with a water reservoir; Drain is the hose you are pumping water in; Gate is the valve that opens. 
Only if the Gate is opened wide enough water will flow. 









The voltage necessary on the gate is usually 9 .. 12V to open the gate completely.
As our LED strips are running on 5V we have to find a MosFET that opens its gate already at 5V.
Look for a PNP Logic Level MosFET 

From Sparkfun 30A for just one Dollar:
https://www.sparkfun.com/products/10349

My friends from Renesas provided me with this dude: NP83P04PDG   - 83 Amps (!)
http://documentation.renesas.com/doc/DocumentServer/D18690EJ3V0DS00.pdf

However, it might be hard to find
http://www.alibaba.com/product-detail/-MOSFET-P-CH-40V-83A_60202298034.html
http://parts.serendipityelectronicsinc.com/?part=NP83P04PDG&search=search


Next Step: 
Breadboard it !!
Before you heat up your solder iron, make sure the circuit works, even if it looks so simple.
(I can tell you, I’ve been in the valley of tears!)


Then you are ready to make your own strip board:















Attach the button pins e.g. to your rotary encoder button (usually the two pins opposite to the three pins) and you got a slick design.
It powers first the LED strip(s), and the µController. The delay caused by the µController to ‘boot’ (and the ‘sanity delay’ in the beginning Mark Kriegsman includes in his sketches) your new circuit follows exactly the rules Adafruit suggests.
 