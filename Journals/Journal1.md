# Finding the symbols and footprints & Figuring out the basic requirements    || Time: 2.5 Hours
---------------


*First of all, This is yesterday's work. So I'll summarise what I did yesterday in this first journal. It's all lapsed and you'll find the links at the bottom.*

*Note: I'm using KiCAD for this project's schematic & PCB design.*

# Searching for proper symbols

At first I went through snapeda, searching for the exact same chip I intended to use (AT89C52-PI24), I didn't notice that it said **no symbols exist for this component** & Just kept downloading and attempting to add it to my symbol library, then getting back an error as the .zip file clearly lacks the required files. Eventually I realized that the exact chip isn't much different from a basic AT98C52 symbol and the only difference was that the chip itself would just come in a 40 pin dip package instead. So I grabbed a basic AT89C52 symbol from snapeda, extracted the package and directly dragged & dropped the symbol into my symbol editor and then into my schematic. (kicad was js being annoying in this part).

## Making the basic circuits

After finally getting my hands on a proper symbol for my schematic I started looking for the basic requirements needed to get the IC pumping out commands. (I had already known I needed a crystal for the clock & some sort of filter for the usb power to smooth it out a little and keep it stable). The first part I began working on was the CRYS or clock crystal circuit, It was pretty simple, two capacitors and a crystal, you can see it outlined & named CRYS in the picture of the current schematic (at the end of this journal). 

Afterwards I started reading about low-band filters & CLC filters and looking for examples until I made my own and connected it to a custom micro-usb symbol that I removed all unneeded pins from and only kept VBUS & GND. The final circuit is outlined and labelled PWR, it directly connects to the VCC pin of the MCU. 

I had thought I was done but after a little bit more of research I found out theres this RESET pin that also needs a reset circuit, I saw a website that added a button to a basic reset circuit for manual fixes but instead I went for the basic approach with a one resistor and one capacitor and called it a day, it is outlined and labelled RST in the current schematic bottom half. The reset pin basically makes sure that the MCU will start executing when the clock fully starts and stabilizes so that the code doesn't get all messed up.


## Doodly Doodle (yes I felt this would be an amazing title)

**Doodling**,  an important tool in the hands of an engineer and student alike. I had conflicting ideas about the functions of the RetroCom & so for 14 minutes I opened my Xjournal++, and began drawing how the CALL & HANG functions will work. I got this simple yet limited to 2 stations (Since this is an old journal I'll be doing foreshadowing. Yes this system did get replaced by a more efficient one and yes I doodled it) where I would have two LM386 chip circuits each with a microphone and a speaker and I would just open/close relays controlling each of their common grounds.

### Endgame & The speaker looking LM386 Circuits (the art is real)
In this phase I browsed through websites for LM386 guides and some INTERCOM guide that used two switches for push-to-speak single LM386-based intercom (I got an idea from this today (foreshadowing)) & other intercom//sound systems to figure out how to wire the pinout of the LM386 such as the gain bypass capacitor and whatnot. I then connected the VCC, GND, Electret Mic and Speakes into the circuit as shown in the current schematic, shown below.


 ![image](https://cdn.hackclub.com/019effd6-eddc-7b7c-92fc-919e9d7c0182/image.png)

There are two of these circuits, each one has the mic at its holding station and a speaker in the other.

A snippet of my doodles:- 


![image](https://cdn.hackclub.com/019effd7-75b9-7765-beae-74d2f8739124/image.png)


Lapse Links:-


[https://lapse.hackclub.com/timelapse/v5EaT2M6fAJE](url)

[https://lapse.hackclub.com/timelapse/Pb2yD6awsyg0](url)

[https://lapse.hackclub.com/timelapse/80X96BJeJTFK](url)

[https://lapse.hackclub.com/timelapse/aii7qFBfO7A1](url)

This marks YESTERDAY's journal complete. Thank you :D