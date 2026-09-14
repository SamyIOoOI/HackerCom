# Last Minute Edit(s) | Time: None



*Always check your logic kids!*

# Long story short, one problem lead to another.

**While** selecting what buzzer to use & creating my BOM I gave Gemini two buzzers to select which one was more suitable or maybe know the reputation of that part. (Thankfully) 

**What** happened? It mentioned something about their current consumption and how the GPIO pins of the AT89 cannot provide that. Which means they should be controlled via GND to GPIO connections. (The exact opposite of what I had designed)

> Needless to say that was the last straw that broke me into insanity, However I had to suck it up & fix it anyways.

# Other Fixes

**As** frustrating as this was, It lead me to discover other issues such as one with the buzzer timer where it could go off forever without turning off & a missing block of code in my LCD_STOP Code. All of which got patched up in v1.0.1 Release.

![image](https://cdn.hackclub.com/019fd78b-60c7-7151-b331-ea4a2429b2e8/Schematic%20Station%201.png)

**After** realizing that I forgot leaving room for the volume & mic control knobs in the front panel of the 3D Case, I made a quick touch up on the case. All repository files related to this part of the case were also updated.

![image](https://cdn.hackclub.com/019fd92b-1c05-7b72-aa05-505cde1a1dc9/image.png)

``After fixing these issues I updated the kicad source files & all the PCB/Schematic Pictures of the github readme/repository & Switched to the AT89S52-PU24 Chip, which is the same as the C52 with SPI Support.``


https://lapse.hackclub.com/timelapse/xCxL23JhLMLW
https://lapse.hackclub.com/timelapse/tLP61kWpGvBH