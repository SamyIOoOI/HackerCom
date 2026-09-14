# Fixing My UART & The Resulting Consequences [PCB 1 Redesign] [Schematic] || Time: NONE

*Next time before you pull those traces, make sure your UART signal can travel 20-30 meters. if not make sure that you have proper modules that allow it to do so. Otherwise if you don't have room for upgrade on your board, you might have to do it all over again! :D -Me, sometime not so long ago..*

# The Problem UART Travel Distance

**Signal Integrity.** Falls apart for some signals over long distances. UART happens to be one of them. It is definitely not realiable to push it through 20 meters of CAT6 Cables as it can result in data loss and corrupted packets, or in other words it wouldnt work. Something I did not know till I thought I had finally finished my PCB & Schematic.

# The Solution UART - TTL TO RS-485 Signal Conversion [MAX485 IC]

**What** did I do about it? I chose to use a MAX485 IC/Module, because It was straight forward and supported up to like 2000 meters which is crazy for my requirements & also more than enough [duh]. How does it work? Well the bare IC would have you select a direction, you either send or recieve signals, it takes your data and turns it into a pair called RS-485, which means it needs two wires (which lead me to give up support for radio audio on substations to free up an extra wire for the control BUS).

# MAX485 Modules

**Bare** MAX485 IC requires the person to choose the direction of the signals through external pins, however many modules fix this issue with a simple circuit consisted of some resistors, transistor and caps. Initially I made a custom symbol to use with these kinds of modules and I actually designed it in my schematic till I removed it for a cheaper alternative.

![image](https://cdn.hackclub.com/019fd535-a4f7-7d3c-b8a4-42d1eb4a11d5/image.png)

# MAX485 DIY Modules

**Cheaper Alternative?** Yes, making it by myself was indeed the much cheaper alternative in this case. Needless to say it's a simple circuit, the incoming data trigger the mode of the IC to recieve and sent data trigger it to send. 

![image](https://cdn.hackclub.com/019fd537-5104-71ec-81c2-42f5ea0e426e/image.png)

> Row of MAX485 DIY Modules used in Station 1 Schematic / PCB

# PCB & Schematic Redesign

**Since** there was no space left in station 1's pcb design, it had to be completely scrapped and I took that chance to put it in proper order. Meanwhile station 2's pcb was organized and has leftover space which was used to incorporate the new IC Circuit without further modifications. 

> Station 1 PCB & Schematic [Redesigned]

![image](https://cdn.hackclub.com/019fd539-7494-7957-818c-4bdd0c608c80/PCB%20Station%201.png)

![image](https://cdn.hackclub.com/019fd53a-518d-76ee-8581-c9e37a3100e6/Schematic%20Station%201.png)

> Station 2 PCB & Schematic [Improved]

![image](https://cdn.hackclub.com/019fd53a-c89d-759e-a99c-17a2f56560a8/PCB%20Station%202.png)

![image](https://cdn.hackclub.com/019fd53a-e29d-7155-b99b-f82d0c2cc58b/Schematic%20Station%202.png)


That's another 5 lapses down!

[https://lapse.hackclub.com/timelapse/gSlIRN67QZkj](url)

[https://lapse.hackclub.com/timelapse/DQSAVAraXLiB](url)

[https://lapse.hackclub.com/timelapse/PzWD2tJXXZ6t](url)

[https://lapse.hackclub.com/timelapse/8-1M-4EFgmMN](url)

[https://lapse.hackclub.com/timelapse/H8zgl9ppiBqM](url)