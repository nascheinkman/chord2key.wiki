# Default Joycon Configuration

This page describes the included joycon configuration found in the `configs/joycons/joycon_keyboard.json` file. Note that to use joycons, you must install [dkms-hid-nintendo](https://github.com/nicman23/dkms-hid-nintendo) as well as [joycond](https://github.com/DanielOgorchock/joycond).

## Input aliases

This describes the shorthand button names used in the mapping descriptions below. 

Alias   | Description
-----   | -----------
A       | A button
B       | B button
X       | X button
Y       | Y button
Up      | D-pad Up
Down    | D-pad Down
Left    | D-pad Left
Right   | D-pad Right
L       | Shoulder Left
R       | Shoulder Right
ZL      | Trigger Left
ZR      | Trigger Right
Plus    | Plus button
Minus   | Minus button
Home    | Home button
Capture | Screenshot button
RSU     | Right stick up
RSR     | Right stick right
RSL     | Right stick left
RSD     | Right stick down
RSC     | Right stick click
LSU     | Left stick up
LSR     | Left stick right
LSL     | Left stick left
LSD     | Left stick down
LSC     | Left stick click

## Mouse Controls

These are the joycon controls for controlling the mouse. All clicking inputs are chords -- they only emit actions when one of their buttons is released. A click indicated by (pulse) means that it will "tap" the click button, whereas a click indicated by (toggle) means that it will "hold" the click button until that chord is inputted again. 

Output               | Input
-------------------- | -----
Mouse movement       | Left analog stick
Left click (pulse)   | LSC
Left click (toggle)  | LSC + B
Right click (pulse)  | LSC + Y
Right click (toggle) | LSC + B + Y

## Modifiers

These are the joycon controls that are a one to one mapping. You can imagine that these buttons are the same as the keyboard buttons they represent. Holding them down is like holding down their respective output buttons. 

Output                  | Input
----------------------- | -----
Left ctrl               | ZL
Left meta               | L
Left alt                | R
Left shift              | ZR
RepeatLastChord(Toggle) | Plus

### About RepeatLastChord

This button is mapped to the previous chord that resulted in a keyboard event. For instance, the letter "m" is mapped to the combination "Right + A + B". If I wanted to input "m" thirty times normally, it would require thirty of those chord inputs. However, after one of those chord inputs, the "Plus" button gets mapped to output "m" as a modifier. This means that I can press "Right + A + B" once to load "m" into Plus, then hold down Plus until all 30 "m" letters are outputted. 

## Chords

Output           | Input
---------------- | -----
a                | Down + B
b                | Up + B
c                | Right + A
d                | Down
e                | Up + X
f                | A + B
g                | X + Y
h                | Y
i                | Right + X
j                | B
k                | X
l                | A
m                | Right + A + B
n                | Y + B
o                | Right + B
p                | Down + A
q                | Right + X + Y
r                | Down + Y + B
s                | Right + Y
t                | X + A
u                | Up
v                | Up + Y
w                | Up + A
x                | Down + X
y                | Down + Y
z                | Right + A + X
Enter            | Home
Backspace        | Minus
Esc              | Capture
Tab              | Capture + Home
0                | Right
1                | Right + RSU
2                | Right + RSU + RSR
3                | Right + RSR
4                | Right + RSR + RSD
5                | Right + RSD
6                | Right + RSD + RSL
7                | Right + RSL
8                | Right + RSL + RSU
9                | Right + RSC
[                | Minus + A
]                | Minus + Y
;                | Minus + X + A
=                | Minus + B
,                | Minus + A + B
.                | Minus + B + Y
\-               | Minus + X
/                | Minus + X + Y
\                | Up + RSL
Space            | Up + RSR
'                | Up + RSD
Up arrow key     | Left + RSU
Down arrow key   | Left + RSD
Left arrow key   | Left + RSL
Right arrow key  | Left + RSR
Toggle output    | Capture + A + B + X + Y

### About "Toggle Output"

By pressing "Capture + A + B + X + Y" you can turn off keyboard output, and by pressing that combination again you can turn keyboard output back on. This is internally done by mapping that chord input to a SwitchConfig command that hot swaps the configuration to the "joycon_blank.json" file. That file only contains one mapping, which is the chord "Capture + A + B + X + Y" that hot swaps the configuration back to "joycon_keyboard.json" which will re-enable keyboard output.  