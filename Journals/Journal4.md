# Wires, Decentralization, Drop Voltage Issue & The Radio + Interfaces. || Time: None (all the none times are tracked via lapse)

*I guess I'm a d1 journal hater with the way I evade writing journals like I'm allergic to them. But hey at least I have it all lapsed!*

# To be exact, I have 22 Lapses. Twenty Two (╥﹏╥). 

**What am I gonna do?** 

``Well here's the plan. Each one of the following 4 (or less) journals will cover 5 (or more) lapses each and an extra journal will cover the code and the last 2 lapses. I have gone through these lapses, recalled what happened and took some notes. Time to Write This all in one setting. (Photos will be provided when fit and if possible at least one per lapse & no doodles.)``

# Well Let's Get Started [Lapse 1 (counting from the 9th lapse linked to RetroCom Onwards)]

**Wires**: The number was never enough no matter how I put it. I needed 4 wires for mic audio. 1 Wire for Radio Audio. 2 for VCC & GND plus two or more depending on what control method I could use between the stations. It simply was not enough. I went through other alternatives than CAT6 such as XLR Cables, Twisted pairs, anything and everything but it always ended the same way. Either too expensive, not available, does not have required number of wires or simply will not work. For example those xlr cables are pretty expensive. 

**What did I do then?** I kept looking for a solution until while researching I had a glimpse of something called UART Communication, which is supported by 8051/8052 MCUs. Which brings us to the next lapse.

## Lapse 2

**Decentralization**:- Just like you heard, this governance system is the solution to my wire problem (for the time being just wait till i realize i aint got enough wires for that either later by like a couple lapses.)

**So like I said previously**, I read about MCU to MCU Communication in the 8051/8052 ICs. It's a protocol that uses RX TX pins to recieve & send bytes of data between micro controllers. Alone it was pretty simple to use just wire up the rx to tx and tx to rx and life's good. But in my case it wasn't. Why? Because I had 3 stations all wanting to talk to one station. So I looked up how to handle that and I read about something called Half Duplex UART Communication. 

![image](https://cdn.hackclub.com/019fd4a5-eef6-7d88-9f06-11132b9ae4e4/image.png)

![image](https://cdn.hackclub.com/019fd4af-3eb6-7144-b5ce-38f32418382a/image.png)

**The main difference** between that and normal UART is that no chip ever talks on the line, except the master chip, unless called, so it's a little push to talk intercom of its own where chips take turn talking in something called a poll cycle. Speaking of poll cycles I'll dive into this more in the last journal (Code Lapse)

**So What did I do?** I adopted this idea & relied on it as an effective solution to my wire shortage as it only used a single wire for communication by wiring all the TX RX Pins of the MCUs together (With common ground reference of course).
## Lapse 3

**Power** Previously My Sub Stations recieved power via a shared 5V Wire on the RJ45 Connectors. Problem? It travelled 20 meters in CAT6 Wires, that thing has a much better chance learning how to swim at this point. I'd be crazy to run it that long and risk it go down due to voltage drop. 

**Not Just That** but this configuration also puts the load of all four stations on the main station's regulator. The poor guy has 1 Amp, leave him alone. 

**A Salary Increase** To solve this I decided to go ahead and pump that up to 12 DC, provided (at that time) Through my bridge rectifier (whose amp was still not specified but would come later to be a squarish 6 Amp rectifier) How does this fix my problem? Simple, voltage drops --> now we got 9 volts, which go through a local regulator to output 5 volt, does the regulator really care? No. It'll actually get less heat this way. Win Win Situation.

![image](https://cdn.hackclub.com/019fd4bf-9299-7793-ba2c-0d59b112ade0/image.png)

![image](https://cdn.hackclub.com/019fd4c0-584e-7590-9377-f993a8567cd1/image.png)

This combined with the wire problem (seemingly) solved pushed me to move onto the next step. The Radio System.

## Lapse 4

**I searched** for the radio options I had and settled for a small FM Radio IC (which sadly only comes in SMD layout) It is called RDA5807M IC. It takes power, address buses, gets pushed data and selects a specific station and outputs the preamped audio gathered from the antenna which is obviously not built in.

**After finally finding it** & finishing its basic circuit I had a problem at hand. Antenna? So I found many types of antennas like folding ones, ones that I'd see on cars and alternatives as simple and crude as coiled wire. Of course I chose the latter. Those antennas were too too expensive for my taste. (no its like each was 10 bucks or something if not more like man my entire station could be 10 bucks are we so for real)

![image](https://cdn.hackclub.com/019fd4c1-d6fc-71e3-ae46-5bb9277ce73b/image.png)

The rest of this lapse was me designing the simple buttons, LEDs & Switches (I love these old car style toggle switches with the circular chrome handles)

## Lapse 5

**MASSIVE REALIZATION**:- So I decided to look up how to design a PCB (since it is my first time making one), the video was short and fast but I noticed the guy used different "drawing" & "text" tools than the one I used in kicad. I looked them up, and realized all this time I was using **Rule Areas** as simple drawing tools & **net labels** as simple text objects. 🥀

![image](https://cdn.hackclub.com/019fd4be-3431-7617-b6f1-e33bd37a8f94/image.png)

*In the picture above you can see how I used rule areas (dashed) instead of proper drawing tools & used global labels for everything.*

**The First Refurbishment**(Yes, there were more. *~lapse 14*):- I began to strip away all of the rule areas and replaced them with drawn rectangles of the same width and color. Similarily, the net labels were replaced with regular text parameters & overrall touched up on the schematic. truly an eye opening experience for someone that used to draw dots instead of rectangles. 


That's it for journal number one of four and below are the lapse links!

``One last thing I forgot to mention, I had my project in like a tree structure where I had 4 pages on my main schematic, but that meant I only get one PCB File so I had to dismantle this later & turn it into 4 separate kicad.pro projects.``

[https://lapse.hackclub.com/timelapse/SGTjcwcw3wq7](url)

[https://lapse.hackclub.com/timelapse/HsYWoKsoKTim](url)

[https://lapse.hackclub.com/timelapse/sVdalFwZoqK0](url)

[https://lapse.hackclub.com/timelapse/ddBdO3OO9W_6](url)

[https://lapse.hackclub.com/timelapse/ZQxrikwVGPg7](url)
