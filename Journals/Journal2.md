# Figuring out a new system  || Time: None

----------------------


*This part wasn't really time tracked, and I'd rather not take a guess at the time it took so we'll stick to 0 hours for this journal entry.*

# What didn't work quite well

The old system where I'd have each MIC/SPK pair (microphone/speaker) soldered into one LM386 chipset and the control would be turning the circuit on/off with a relay didn't work quite well. Why?
It was limited to two stations, yes sure it allowed for two-way communications but it was already obsolete as it didn't allow room for station number increase or upgrades without gobbling down a huge number of LM386s and space. For instance this system would need 15 different MIC/SPK circuits for 4 stations. So it had to go.

## Inspiration

Today, I opened up a website I had left open from the day before. (or technically got back with ctrl+alt+shift on my browser) In the website, I found a little schematic with a simple push-to-talk intercom that relied on switches and a single LM386 chip. The idea was that when you push the button it would connect your mic and the recipient's speaker & the same for the other button. That gave me an idea. What If instead of turning on/off the entire sound circuits, I change their inputs?

### The New Plan

So I came up with this new totally expandable system. Each station has its own LM386 circuit, where the MIC is connected to the common of a 4-channel (or more depends on how many stations you're going) relay, each one of these is the speaker of another station. The same applies to the rest of the mics. The mic would be normally floating with no speaker connection, therefore we'd just have no connections until the MCU enabled the relays and connects two people's microphones to their speakers. This also means that more than two people can use the intercom at the same instance! I still think of the possible radio static in the speakers when I got the microphones disconnected but more about that later. Below you'll find snippets of the doodles/sketches i made while figuring this out. (yes I do like xjournal++)

![image](https://cdn.hackclub.com/019effea-6d7e-79ba-b4c9-61814c6b2db9/image.png)

![image](https://cdn.hackclub.com/019effea-a79b-78c0-9831-b39f60528259/image.png)

![image](https://cdn.hackclub.com/019effea-e834-729f-9940-dab2d57570fc/image.png)

![image](https://cdn.hackclub.com/019effeb-1d43-7a50-8679-47c1a159e678/image.png)

Thanks! ^_^