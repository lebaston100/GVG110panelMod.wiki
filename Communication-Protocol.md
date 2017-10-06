## Events (Panel -> WS Server)

The general layout of a event is: `<id letter>:<value1>:<value2>....`

**Analog changed:**

`a:<index1>:<value1>:<index2>:<value2>...`

Example: T-Bar to 512 and Analog 6 to 1023:

`a:3:512:6:1023`

***

**Button(s) on:**

`b1:<index1>:<index2>...`

Example: Button 12 and 20 pressed:

`b1:12:20`

> In case that there are more then 40 buttons pressed at the same time(which is highly unlikely) it will change to "b2:.."

***

**Button(s) off:**

`c1:<index1>:<index2>...`

Example: Button 12 and 20 depressed:

`c1:12:20`

> In case that there are more then 40 buttons pressed at the same time(which is highly unlikely) it will change to "c2:.."

***

## Requests (WS Server -> Panel)

The general layout of a request is: `<id letter>:<value1>:<value2>:....:`

Always end the command with a ":"

If you fail to do so, the software will hang and you have to reset the arduino.

**Switch on lamp(s):**

`a:<address1>:<address2>:...`

Example: Switch on lamp 3 and 35:

`a:3:35:`

***

**Switch off lamp(s):**

`b:<address1>:<address2>:...`

Example: Switch off lamp 3 and 35:

`b:3:35:`

***

**Switch off all lamps:**

`c:`

***

**Set Display and the 3 LEDs to the right of it:**

`d:<lcd1>:<lcd2>:<lcd3>:<lcd4>:<led>`

Example: Show "HELP" and switch off LEDs:

`d:12:11:13:14:15:`

Example: Show "9999" and switch on LEDs:

`d:9:9:9:9:0:`

**Charmap**

| Number | Displayed Char |
| --- | --- |
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 4 |
| 5 | 5 |
| 6 | 6 |
| 7 | 7 |
| 8 | 8 |
| 9 | 9 |
| 10 | - |
| 11 | E |
| 12 | H |
| 13 | L |
| 14 | P |
| 15 | Blank |