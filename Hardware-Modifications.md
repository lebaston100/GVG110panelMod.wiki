## Required Hardware

###### Important:
- Arduino Mega
- Ethernet Shield with the W5100 chip(I would prefer a seperate board, not the shield version)
- Some cabels
- A small button
- Soldering iron and a few other tools
- A 3.3V voltage regulator([What i used](https://github.com/lebaston100/GVG110panelMod/blob/master/Fritzing/Vreg.fzz))

###### Optional:
- Dupont connector set
- Panel mount RJ45,  USB-B and power socket

### Step 1.1
Remove the potentiometer caps and the t-bar handle.
### Step 1.2
Remove the screws on the backside and the outer case.
### Step 1.3
Seperate the main board from the front panel.
***
### Step 2
Remove the main processor
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture3.jpg|alt=Main processor gone]]
***
### Step 3.1
Replace R59 and R62 with a bridge.
### Step 3.2
Replace R60 and R61 with a 12Ohm resistor(I only had 10Ohm when i did the modifications).
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture1.jpg|alt=R relaced]]
### Step 3.3
Swap the ground cable from the led panel board connector
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture10.jpg|alt=Wire swapped]]
***
### Step 4.1
Remove Q2, Q4 and Q6
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture2.jpg|alt=Q2, W4 and Q6 removed]]
### Step 4.1
Bridge the outer pads of Q3, Q5 and Q7
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture9.jpg|alt=Q3, Q5 and Q7 bridged]]
***
### Step 5
Cut the voltage supply trace of the t-bar opamp
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture8.jpg|alt=Trace cut]]
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture14.jpg|alt=Trace cut]]
***
### Step 6.1
Build your 3.3V regulator and connect the input and ground to the legs of the 7805 as seen in the picture below.
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture4.jpg|alt=Voltage regulator]]
### Step 6.2
The 3.3V output connects to the old 14V rail as seen in the picture below
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture7.jpg|alt=power line]]
***
### Step 7
Connect a long wire from the 9V pin of the 7805 to the power input pin of the t-bar opamp
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture4.jpg|alt=Voltage regulator]]
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture6.jpg|alt=power line]]
And another wire from the power rail of the t-bar opamp to led panel connector
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture5.jpg|alt=power line]]
***
### Step 8
Build a cable from the connector labeled "TEST CONN" to the Arduino Mega. The pins are labeled on the board.
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Cable.png|alt=cable pins]]
***
### Step 9
To power to the panel, connect a power supply cable(in my case with a connector). Make sure to use the connector labeled "CONTROL CABLE CONN.". Ground is pin 3 and +9V is pin 6.
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture13.jpg|alt=power cable]]
***
That's all the hardware modifications that are needed.

Here is what my Arduino Mega with the cables looks like:(Ignore the yellow thing, that was some logic ic i was testing)
[[https://github.com/lebaston100/GVG110panelMod/blob/master/Pictures/Picture12.jpg|alt=power cable]]