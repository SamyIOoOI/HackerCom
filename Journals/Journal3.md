
# RetroCom: The Rabbit Hole -= A New System (again) =-  Time: None

*From this journal onwards, all the time will be tracked via lapses, synced with the assigned hackatime entry. All the previous journals have the time assigned and the lapses linked instead. I am currently writing both journals (two days of work combined together) about 1-2 days after the actual work was done (journalling is boring compared to actual work) Have fun reading! :D*

# One: The Already-Obsolete "New System"
Looking back at the last journal, I realized how narrow-minded & non-expandable the mechanism was. 
1. It relied on two direct simple mechanical relay controlled connections between MIC/SPK pairs of two stations. *If this was to continue I'd need each station to have about 4 speakers and 4 mics, not to count the amount of pins needed for each relay module and the constant clicking*
2. There was a single LM386 chip, without a preamp, directly connected to the electret mic with filtering causing horrible audio quality & causing issues with moving the signal later on. *I didn't even notice this until I had shifted my focus on the station's connections*
3. Only had one power source, a 5V USB Input, so you had to have a usb hub or device nearby to run it instead of a wire-based power source.
*So you're roasting your own old system..?* Yes, that's the development process.

## New station system *Mic cables move, not pairs*
*So the old system had connected pairs that consisted of one microphone and one speaker connected to an LM386 chipset with 200 gain (no preamp) and the whole pair circuit would be either on or off.*
The solution was simple, only the microphone(s) signal is transferred between all the stations, where the processor controls what channel to put each station's speaker on. Simple, yet it brought up other problems that didn't have my attention.
I wanted a relay, or similar device that connected one input to one of four different output, in a rotary manner I thought initially. After searching for something that does exactly this I found out about the CD4051 chip, It takes one input and connects it to only one output at a time based on the address pin's signal. Each station will have one of these, used to control which mic (or floating none) the speaker will be connected to. One tiny problem, the chipset cannot move power amplified mic signals due to its max current or the IC will just get fried. I was also supposed to supply a negative power rail to even pass the AC analog mic signals (which I later did through an ICL7660) but I had that rail connected to GND, so if I hadn't fixed my power rails I'd be passing half the thing :p.
## Moving the signal *figuring out station2station connections*
At first I was going to move the power amplified speaker-ready signals and directly connect them to their speakers, which would have no issue travelling distances of up to 20-25 meters which I needed. However, while searching about multiplexing I found out that the CD4051 actually can't pass that signal. So I thought about instead moving the unamplified mic signal. Which brought me to the issue of distance. I tried to find a cable solution, XLR cables are too expensive and the signal is too weak. I read a bit about preamps, chose to instead put two LM386s with a gain of 20, one before the signal is sent through the wire and one before the speaker, so that it can travel the distance, basically making a horrible preamp and a reasonable poweramp circuit, so instead of the wires going to the speakers, they go to a speaker circuit, amplified, filtered then thrown into the speaker. Shortly after I read on DIYAudio & google more about the LM386 and learnt the importance of preamps, and after taking a look at the chart below (which showed how bad the LM386 was at being a preamp) I decided to replace the first LM386 with a TL072.
![image](https://cdn.hackclub.com/019f1f27-be20-7d73-bf5f-aabd122ab6ca/image.png)
When selecting what type of wires // How many wires will connect the stations, I had the idea of passing all data through one wire instead of one wire per speaker. It was later abandoned in favour of the Ethernet Cable solution as it would cause low audio quality and stuttering if clock frequencies were too low, and going digital would be too complex and yield a similar issue.
These ideas were reserved later, if the count of stations goes beyond 4/6 stations and the expansion of the Ethernet Cable Count is not possible. 
> Digital -> Digital Time Division Multiplexing: *Data is converted to digital format and then sent in slices that are accepted by another chipset in the destination based on a common clock wire.*
> Analog -> Analog Time Division Multiplexing: *Same as digital except its kept in original analog format*
> Combining Signals --> The signals are all combined and encoded with different frequencies with gaps in between then moved in a single wire. Works with Encoder/Decoder bits & has a digital alternative based on the same idea. (FDM (Frequency-Division Multiplexing) & OFDM (Orthogonal Frequency-Division Multiplexing))
Again, they were ignored in favour of a simple 8 wire Ethernet Cable setup where it acts as a common bus between all stations. Why? As they would be too complicated and if configured incorrectly would cause poor audio quality. Applying such measurements is not required unless the count of RetroCom Stations exceeds 6 and even then it can be solved by simply using more Ethernet Cables between every two stations.
## Negative 5V Rail
Just like GND, and 5 VCC, this will be a single circuit/wire passing from the mother station to all other stations to be used in the CD4051 circuits. It is based on a TL072 Chip. The circuit can be seen below.
![image](https://cdn.hackclub.com/019f1f29-822b-755b-83de-de7c6ec52ea6/image.png)
## Preamps & Poweramps
To simplify this, the preamp boosts the very weak mic (electret mic in my case) signal to a line-level signal that can be processed, moved and recorded. It can pass through the CD4051 and in theory should be able to travel the required distance inside the CAT6 Ethernet Cable. The preamp (paired with microphone) & poweramp (paired with speaker) signals can be seen below.
![image](https://cdn.hackclub.com/019f1f2a-15da-770a-8abb-3827b31851e4/image.png)
![image](https://cdn.hackclub.com/019f1f29-d7e8-7663-8b0e-b82011924adf/image.png)
## Shift Registers
An issue that was in the back of my head while working on this project is my limited amount of IO pins that I can use. 32. A little research on I/O expansion for my chip lead me to shift registers, they take some pins on my mcu, just like address pins, and can control 8, 16 or as many output/input pins as I want. (Depends on how many shift registers I connect together)
## Radio Broadcast
An idea that got to my head while working on the project is why not combine all this with a built in radio? The idea is simple, the mother station would have a radio, antenna, and radio controls. It would be always broadcasting to all other intercom stations unless they disable it, or they get a call. For this I needed an alternative to the CD4051 that could connected more than one output to the common input at the same time. Which lead me to the AD8113, which is a cross-point switch matrix, I can have many inputs, and many outputs, and it uses address pins to control what to connect to what. Exactly what I need, one input, many outputs. 
## LED Indicators [Obsolete]
I had made a simple YELLOW/RED/GREEN LED setup controlled directly, without level shifters, by the MCU. It is mostly obsolete as I think of instead using 2 LEDs per station, one power and one that either flickers or stays ON or turns OFF depending on CALL/PENDING/IDLE status. However they might still be used but rely on level shifters to save up MCU pins. The current circuit can be seen below.
![image](https://cdn.hackclub.com/019f1f2a-60b1-73dd-a172-1475984e08dd/image.png)
The entire current schematic can be seen below:
![image](https://cdn.hackclub.com/019f1f2a-fbc6-7055-a1b0-a5de0ecb5020/image.png)
And here are my doodles (again):-
![image](https://cdn.hackclub.com/019f1f2b-8453-77f1-80bf-c6a4fee9d49d/image.png)
![image](https://cdn.hackclub.com/019f1f2b-b7eb-765c-ab74-227c92cb9108/image.png)
![image](https://cdn.hackclub.com/019f1f2b-ebfb-7f43-9b34-63b5585c4a47/image.png)
![image](https://cdn.hackclub.com/019f1f2c-1e42-7286-ac59-f60d8d4658bc/image.png)
![image](https://cdn.hackclub.com/019f1f2c-7399-7630-9a46-a51dca4381f0/image.png)
![image](https://cdn.hackclub.com/019f1f2c-8c1d-73e4-86ab-e7697fd398de/image.png)
![image](https://cdn.hackclub.com/019f1f2c-bd1b-7f37-ad3d-590dd609c37d/image.png)
![image](https://cdn.hackclub.com/019f1f2c-e734-77e3-8b6f-c5cfae80e694/image.png)
![image](https://cdn.hackclub.com/019f1f2d-1287-7717-8a03-19a3d16c3127/image.png)
![image](https://cdn.hackclub.com/019f1f2d-3a4b-7db9-ac00-f9288028881e/image.png)

Below are links to the lapses associated with this journal. (6.5 Hours)

[https://lapse.hackclub.com/timelapse/DASfWjHpx5MX](url)

[https://lapse.hackclub.com/timelapse/pD20nMmJK-wa](url)

[https://lapse.hackclub.com/timelapse/MI-TkGuoKlce](url)

[https://lapse.hackclub.com/timelapse/jxxkMsqKvRWy](url)

Thanks :D