This page describes the included left joycon configurations found in the `configs/left_joycon/` folder. Note that to use joycons, you must install [dkms-hid-nintendo](https://github.com/nicman23/dkms-hid-nintendo) as well as [joycond](https://github.com/DanielOgorchock/joycond).

## Input aliases

This describes the shorthand button names used in the mapping descriptions below. 

Alias   | Description
-----   | -----------
Up      | D-pad Up
Down    | D-pad Down
Left    | D-pad Left
Right   | D-pad Right
L       | Shoulder Left
ZL      | Trigger Left
Minus   | Minus button
Capture | Screenshot button
LSU     | Left stick up
LSR     | Left stick right
LSL     | Left stick left
LSD     | Left stick down
LSC     | Left stick click

The SL and SR buttons were deemed too awkward to use and are intentionally left out.

## Layout

Since there's a very limited set of input combinations that can be created using just one joycon, multiple configuration files are used to allow for different actions to be mapped to the same input, depending on the currently loaded configuration file. Each configuration file represents a different "mode" the joycon can be in, with 5 distinct modes:

- Blank - The recommended launch configuration file. It has no output actions, except for switching between other modes. 
- [Mouse](#mouse) - Controls the mouse, including clicking, right-clicking, and dragging.
- [Letters](#letters) - Outputs keys used for writing words, as well as some symbols typically found in writing.
- [Symbols](#symbols) - Outputs keys used for numbers and less common symbols. 
- [Shortcuts](#shortcuts) - A few shortcuts useful for playing media.

All modes include the following linking inputs:

Output              | Input
------------------- | -----
Switch to Blank     | Minus
Switch to Mouse     | Down
Switch to Letters   | Right
Switch to Symbols   | Up
Switch to Shortcuts | Left

All modes except for blank also include the following modifier inputs:

Output          | Input
--------------- | ------
Toggle Ctrl     | Up + Left
Toggle Super    | Up + Right
Toggle Alt      | Down + Left
Toggle Shift    | Down + Right
Unset Modifiers | Up + Down + Left + Right

Since these are toggle actions, they'll keep the modifiers pressed until their chords are inputted again, or until the chord for "Unset modifiers" is inputted. 

The main input modes (Letters, Symbols, and Shortcuts) also include a button that allows you to hold down the previously outputted chord. 

Output          | Input
--------------- | -----
RepeatLastChord | Capture

This makes it easy to do something like hold down backspace, by inputting the chord for backspace once then holding this button down. 

## Mouse 

This mode allows the joycon to control the mouse. All clicking inputs are chords -- they only emit actions when one of their buttons is released. A click indicated by (pulse) means that it will "tap" the click button, whereas a click indicated by (toggle) means that it will "hold" the click button until that chord is inputted again. 

Output               | Input
-------------------- | -----
Mouse movement       | Left analog stick
Left click (pulse)   | LSC
Left click (toggle)  | ZL + LSC
Right click (pulse)  | L + LSC
Right click (toggle) | ZL + L + LSC

## Letters

This mode allows for the joycon to output letters as well as useful writing symbols. 

Output    | Input
--------- | -----
a         | ZL + LSR
b         | L + LSL
c         | ZL + LSU + LSR
d         | ZL + LSD
e         | L + LSU
f         | LSR + LSD
g         | LSL + LSU
h         | LSL
i         | ZL + LSL
j         | LSD
k         | LSU
l         | LSR
m         | ZL + L + LSR
n         | LSD + LSL
o         | L + LSD
p         | L + LSD + LSR
q         | ZL + LSU + LSL
r         | ZL + LSD + LSL
s         | ZL + LSD + LSR
t         | LSU + LSR
u         | ZL + LSU
v         | ZL + L + LSL
w         | L + LSR
x         | L + LSU + LSL
y         | L + LSD + LSL
z         | L + LSU + LSR
Space     | LSC
Backspace | ZL + LSC
Enter     | L + LSC
.         | ZL + L + LSU
,         | ZL + L + LSD
'         | ZL + L + LSD + LSR
Esc       | ZL + L + LSC
/         | ZL + L + LSU + LSL
Tab       | ZL + L + LSU + LSR
;         | ZL + L + LSD + LSL

## Symbols

This mode allows for the joycon to output numbers as well as less common symbols. 

Output      | Input
----------- | ------
0           | L + LSC
1           | LSU
2           | LSU + LSR
3           | LSR
4           | LSD + LSR
5           | LSD
6           | LSD + LSL
7           | LSL
8           | LSU + LSL
9           | LSC
\!           | ZL + L + LSD
\@           | ZL + LSU + LSR
\#           | ZL + L + LSU + LSR
\$           | ZL + LSD + LSR
\%           | ZL + L + LSD + LSR
\^           | ZL + LSD + LSL
\&           | ZL + L + LSD + LSL
\*           | ZL + LSU + LSL
\(           | L + LSL
\)           | L + LSR
\-           | L + LSD
\=           | ZL + L + LSR
\_           | ZL + L + LSU + LSL
\+           | L + LSU
\[           | L + LSU + LSL
\]           | L + LSU + LSR
\{           | L + LSD + LSL
\}           | L + LSD + LSR
\\           | ZL + LSC
\|           | ZL + L + LSU
\~           | ZL + L + LSL
\`           | ZL + L + LSC
Up arrow    | ZL + LSU
Down arrow  | ZL + LSD
Left arrow  | ZL + LSL
Right arrow | ZL + LSR

## Shortcuts

A few shortcuts useful for playing media.

Output        | Input
------------- | ------
Volume up     | LSU
Volume down   | LSD
Play/Pause    | LSC
Next Song     | L + LSR
Previous Song | L + LSL