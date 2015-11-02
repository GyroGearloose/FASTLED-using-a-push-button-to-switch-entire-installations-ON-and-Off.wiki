### Welcome to the FASTLED using a push button to switch entire installations ON and Off wiki!

### updated circuits and breadboards

On large installations of LED strips there are some issues: 

You should plug the power supply first and let it settle to avoid voltage swings. When connected to the strips there is around 1mA quiescence current per LED, that sums up to 144mA per meter; 1440mA for 10 meters.


If you want to make a switch controlled by Arduino or Teensy the board has to run all the time and you have to read the push button constantly, even if the light installation is off. 
As the button cannot be read during a loop you have to use valuable interrupt pins (especially on Arduinos) to make sure the button press is not “overlooked”.


Certainly one can achieve the same with a beefy ON_OFF switch 
like this, 

![30a toggle switch](https://cloud.githubusercontent.com/assets/5471090/8201480/c4b0b526-14d1-11e5-9396-ee7772e520ce.jpg)

### but we want to have a slick tiny push button 
(e.g. for those who use the push button included in most 
**incremental encoders**).


 
### This tutorial shows a small external circuit for a latching push button 
### You will get:
-	Low cost: components less than 2$
-	High current capabilities: typical 25A; can be up to 100A depending on the MosFet
-	Output current is easily scalable
-	Select state when initially plugged in: OFF or ON
-	No code to handle in your sketch
-	No pins required from your µController
-	No quiescence current draw from your LED strips 

### Wait: if 3A is enough for you stop reading further and just turn to Adafruit
https://www.adafruit.com/products/1400
They are using just the same principle. 

### Not enough? I can understand you. You can now dig into the details:
1. Understanding the circuit  

2. Select the Logic IC

3. Select the MosFET

4. Breadboard it !!

5. Debug 

6. Schematics

7. Create your own Strip Board
 
### For for the ones who just want the results can go here directly:

[  8  Amps Switch](https://cloud.githubusercontent.com/assets/5471090/8201516/366bd268-14d2-11e5-9cb2-29d78e6f4273.jpg)
 [with TIP137](http://www.newark.com/webapp/wcs/stores/servlet/Search?catalogId=15003&langId=-1&storeId=10194&gs=true&st=tip137)

[25 Amps Switch](https://cloud.githubusercontent.com/assets/5471090/10121993/942f1e34-6507-11e5-996a-7d4628462835.jpg)
 [with FQP27P06](https://www.sparkfun.com/products/10349)

[100 Amps Switch](https://cloud.githubusercontent.com/assets/5471090/10121993/942f1e34-6507-11e5-996a-7d4628462835.jpg)
 [with ONsemi BBS3002](http://www.digikey.com/product-detail/en/BBS3002-DL-1E/BBS3002-DL-1EOSCT-ND/5213194)



***

### 1. Understanding the circuit

I have selected this circuit:

![schematic 01 basic](https://cloud.githubusercontent.com/assets/5471090/8201488/ee32696c-14d1-11e5-9b5c-656951361000.jpg)

 

It consists of the logic part (two NAND gates) and the power part (P-Channel MosFET)

Certainly, based on your power needs you also could use a Transistor or Relay.
However, a common transistors rarely go above 1-2A; and for a [Relay](http://www.dx.com/p/1-channel-5v-30a-high-power-relay-module-for-arduino-8051-avr-pic-dsp-arm-153000#.VYElHfntlBc) you need an additional driver Transistor that can handle the coil current. Don’t forget the [fly back diode](https://en.wikipedia.org/wiki/Flyback_diode)!


#The choice for LED strips is a P-Channel MosFet.

Please stay away of N-Channel MosFETs because when switched off they cut off the ground while +5V is still on, and will damage your LED strip.
A quote from [Adafruit’s Uberguide](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices) on Neopixel:

-	Avoid connecting NeoPixels to a live circuit. If you simply _must, always connect ground first_, then +5V, then data. Disconnect in the reverse order.

-	If powering the pixels with a separate supply, apply power to the pixels before applying power to the microcontroller.

***
##The Logic:
NAND gates have this logic:

![nand logic all](https://cloud.githubusercontent.com/assets/5471090/8201596/c164b38a-14d2-11e5-8468-94326bf2e4be.jpg)

As we tie the both inputs together the logic is reduced to this:

![nand logic reduced](https://cloud.githubusercontent.com/assets/5471090/8201600/cbf58be4-14d2-11e5-9e01-ac345f857dba.jpg)

###The NAND gate simply inverses the signal applied

####How does it work?


###Initial State (when powered ON):

![schematic 02 initial state](https://cloud.githubusercontent.com/assets/5471090/8201498/01dfa7f4-14d2-11e5-8e6e-4cfa59cfe1fd.jpg)

C1 pulls NAND 1 to Low, 

**Output = High**

PNP MosFet is switched OFF

In addition the Output of NAND 1 = High,
loads C2 


###Button Pressed: 

![schematic 02 switchedl state](https://cloud.githubusercontent.com/assets/5471090/8201506/194da15c-14d2-11e5-84f9-d8350f3bd9a5.jpg)

The charged C2 pulls NAND 1 to high, 

**Output = Low**

PNP MosFet is switched ON

In addition the Output of NAND 2 = High,
what reloads C1 

#The Logic Part toggles the output between Low and High and keeps this state until the button is pressed again.

***

Now the part where the trouble starts:

### 2. Selecting the Logic IC

Mosaic Industries quotes: “Any CMOS NAND gate can be used, including Schmitt trigger gates. In fact, any inverting devices can be used with minor changes to the circuit: a hex inverter, open collector inverters, NAND or NOR gates, transistors, FETs or MOSFETs.”

## If possible use the CD4011BPWR  
http://www.newark.com/webapp/wcs/stores/servlet/Search?catalogId=15003&langId=-1&storeId=10194&gs=true&st=CD4011BE
http://www.conrad.de/ce/de/product/1015421/Logik-IC-CD4011BE-PDIP-14-Texas-Instruments?ref=searchDetail

The "minor changes to the circuit" took me long hours to figure out!

However, my choice was an IC from the 7400 family, the SN74LS02N; built the circuit and nothing worked as promised!
I found that there are a myriad of ICs out there and they have little but mean differences in their pinouts. To top it off, the data sheets do not always have such handy schematics:

![](https://cloud.githubusercontent.com/assets/5471090/10121798/902dde7e-64fd-11e5-804b-b53f492c6a38.jpg)
![](https://cloud.githubusercontent.com/assets/5471090/10121810/a2a55e14-64fe-11e5-8e65-12fe51a344cf.jpg)

Make sure you have the exact datasheet for the IC you are using. 
Little differences in naming can make a big difference in pinout.
Sketch a logic circuit as shown above. 

A, and B are inputs, Y is output.

***

### 3. Select the MosFET
MosFETs use the Field Effect to close the gap between Source and Drain. 

![](https://cloud.githubusercontent.com/assets/5471090/8201589/b6dc245c-14d2-11e5-895f-63cee9da87c3.jpg)

In a Nutshell: 
Source can be compared with a water reservoir; Drain is the hose you are pumping water in; Gate is the valve that opens. 
Only if the Gate is opened wide enough, water will flow. 
More details here: http://www.piclist.com/images/www/hobby_elec/e_ckt30_6.htm

The voltage necessary on the gate is usually 9 .. 12V to open the gate enough.
As our LED strips are running on 5V we have to find a MosFET that opens its gate already at 5V.
### Look for a PNP Logic Level MosFET or a PNP Darlington Transistor

From Sparkfun 25A for just one Dollar:
https://www.sparkfun.com/products/10349
http://www.adafruit.com/products/1794

From ONsemi  BBS3002 – whooping 100 Amps (!)   for 4.10$
http://www.digikey.com/product-detail/en/BBS3002-DL-1E/BBS3002-DL-1EOSCT-ND/5213194


Renesas provided me with this dude: NP83P04PDG
http://documentation.renesas.com/doc/DocumentServer/D18690EJ3V0DS00.pdf

However, it might be hard to find
http://www.alibaba.com/product-detail/-MOSFET-P-CH-40V-83A_60202298034.html
http://parts.serendipityelectronicsinc.com/?part=NP83P04PDG&search=search

A pretty good match for a Adafruit 5V/10A power supply is the TIP137 – 8A (12A peak)
This is an example of a so-called **Darlington Transistor**: it has a driver Transistor already included in the package. In this case add a 2.2K Resistor at the  Base.
http://www.newark.com/webapp/wcs/stores/servlet/Search?catalogId=15003&langId=-1&storeId=10194&gs=true&st=tip137

**(Hey, for the same price you get the 27A version from Sparkfun!)**

![](https://cloud.githubusercontent.com/assets/5471090/10121834/b838fc1c-64ff-11e5-972c-2a86c0ce3d97.jpg)

**More choices:**
Digikey Search: [PNP logic level MosFet](http://www.digikey.com/product-search/en?FV=fff40015%2Cfff8007d%2C9780014%2C980049d%2C98004a5%2C98004b8%2C98004d3%2C98004e6%2C98004fe%2C9800515%2C980052c%2C9800543%2C980058a%2C9800598%2C98005a2%2C98005bd%2C98005cf%2C98005e4%2C980061f%2C9800677%2C9800687%2C98006a9%2C98006b6%2C98006cd%2C98006e4%2C98006fb%2C98006ff%2C9800712%2C9800715%2C9800731%2C9800753%2C980075b%2C980075d%2C9800765%2C980078a%2C9800792%2C98007b2%2C98007b8%2C98007c6%2C98007ea%2C980080b%2C9800816%2C9800831%2C9800861%2C980087b%2C98008b1%2C98008b9%2C98008bc%2C98008c0%2C98008c6%2C98008ea%2C980093a%2C9800959%2C980097e%2C98009df%2C9800a04%2C9800a05%2C9800a50%2C9800a76%2C9800a7a%2C9800a7e%2C9800a88%2C9800a98%2C9800aa6%2C9800ab3%2C9800ac2%2C9800b2e%2C9800be2%2Cefc000f%2Cefc0012&mnonly=0&newproducts=0&ColumnSort=0&page=1&quantity=0&ptm=0&fid=0&pageSize=500)




Always keep in mind: if the output is not enough, just place a second or third Transistor / FET in parallel. At a certain point you might have to start to play with the Base Resistor value.

***

### 4. Breadboard it !!
Before you heat up your solder iron, make sure the circuit works, even if it looks so simple.
(I can tell you, I’ve been in the valley of tears!)
I built the circuit and tested it with my Lab Power supply – all worked fine.

![](https://cloud.githubusercontent.com/assets/5471090/10121917/bd2818da-6503-11e5-81b7-b12b2bef399f.jpg)

# FAIL !!

**Connected it to my 5V brick power supply and found that the drain is always on.**
***
###5. Debug time!

**First finding:**
I built the circuit with my Lab power supply and had it sitting at 5.0V
The 5V brick power supply had an output of 5.6V. Turning my Lab power supply up to 5.6V showed the same effect. I found in the datasheet of the SN74LS02N that max. Supply voltage is 7V; recommended operating condition, max. 5.25V 

Above 5.25V was exactly the moment the logic IC switched all outputs to high.
That means we need to get the Vcc of the IC so far down that it never reaches 5.2V but still works at the lowest voltage, let’s say 4V.

As the IC only draws about 1 mA a Voltage Divider seems to be a good solution.

![](https://cloud.githubusercontent.com/assets/5471090/10121777/336d40d6-64fc-11e5-93f3-baae15794776.jpg)

Now the logic is working between 3V and 7V Input.



**Second Finding:**
The initial state when powered on was OFF. After button press it switches ON. That worked.
Next button press – still ON !!  it should switch OFF now.

The Field Effect of a MosFET builds up a trace between Drain and Source. This is controlled by the Gate. As described before, the higher the voltage on the Gate, the larger the trace gets.
What happens when the Voltage at the Gate is switched off? Nothing !
Well, almost nothing. The Field Effect is getting smaller, but still enough to keep the trace between Drain and Source open – and current still flows.
The Field Effect keeps on weakening over the time until the trace brakes open, and then the current stops flowing.
This is the reason why in MosFET circuits you can find a Resistor between Gate and Source.

![](https://cloud.githubusercontent.com/assets/5471090/10121974/c1427ea8-6506-11e5-8571-12109a5e9ced.jpg)

It pulls the Gate charge off and lets the MosFet switch OFF. Similar to a pull-up Resistor.
The value is not critical at all, anything between 1KOhm and 1MOhm is fine. 

**If you need a quick and dirty power switch** (or solid state relay) this is all it takes:   
. . . and yes, it can get hot!   
. . . and yes, the metal strip on a PNP FET is **+Voltage**, so please don’t mount it to Ground. 

![](https://cloud.githubusercontent.com/assets/5471090/10122050/d7d15b64-6509-11e5-9fb2-8e124bc656ef.jpg)


### I added in my circuit the voltage divider and a ‘pull-up’ Resistor and finally the circuit works.
***
### 6. Schematics
![](https://cloud.githubusercontent.com/assets/5471090/10122033/4670dafa-6509-11e5-9c81-cf72b9626258.jpg)


As mentioned before, if you use the **CD4011BPWR** 
you won’t have all this trouble ! 
It's input range is 3-18V, that means your power supply can have 5.6V and everything works fine.
The 74xx Family's input range is 3-5V and if your power supply is slightly above this you have to add a voltage divider.  
http://www.newark.com/webapp/wcs/stores/servlet/Search?catalogId=15003&langId=-1&storeId=10194&gs=true&st=CD4011BE
http://www.conrad.de/ce/de/product/1015421/Logik-IC-CD4011BE-PDIP-14-Texas-Instruments?ref=searchDetail

**On the other hand I wanted to share that the problem can be solved with just 3 Resistors.**

***
### 7. Now you are ready to make your own strip board:

![](https://cloud.githubusercontent.com/assets/5471090/10876928/9c6f4d66-8141-11e5-88f2-5ea7f8f5123f.jpg)

![](https://cloud.githubusercontent.com/assets/5471090/10877208/53a2d3ca-8144-11e5-8319-c29896ab2a15.jpg)
For high amperage you might have to put thick solder lines on the power strips
They are usually 0.035mm thick and 2.5mm wide. That results in a resistance of 1.5 mOhm  per every 10mm. Without it 30A will burn the traces out.
https://www.youtube.com/watch?t=288&v=L9q5vwCESEQ

You also want to check the temperature of the driver Transistor / MosFET – just to make sure.
**Yes, they can get hot – very hot**: the Junction temp of a TIP137 is max 150°C, and the FQP27P06 from Sparkfun rates with 175°C. If you can still (carefully !) touch them you are absolutely on the safe side.

Attach the button pins e.g. to your rotary encoder button (usually the two pins opposite to the three pins) and you got a slick design.

It powers first the LED strip(s), and the µController. The delay caused by the µController to ‘boot’ (and the ‘sanity delay’ in the setup() Mark Kriegsman includes in his sketches) your new circuit follows exactly the rules Adafruit suggests.
 
***

***

***

Just to make this Tutorial complete, here is an example of a NPN Low Side driver.
### DO NOT USE NPN MOSFETs TO SWITCH POWER FOR LED STRIPS !

![](https://cloud.githubusercontent.com/assets/5471090/10122070/efd82084-650a-11e5-9b10-2e2670ecb440.jpg)


The circuit of Mosaic Industries is very versatile. Chapeau!
Check out their tutorial, they have more on it, e.g. 
short press turns power to a circuit ON, but a longer button hold is needed to toggle it OFF.
http://www.mosaic-industries.com/embedded-systems/microcontroller-projects/electronic-circuits/push-button-switch-turn-on/latching-toggle-power-switch