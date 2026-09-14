# Code Logic Explanation [No Code Blocks Within Journal] || Time: None (Hackatime tracked)

*One of the most annoying yet most useful parts of the project was programming the code as I never had experience with C prior & had to learn it to figure out the code for this project*

``This journal entry will be quite short and will only explain the general idea of how my code's logic functions, for a detailed look on my code flow refer to the github repo src\main.c src\Station2.c``

# General Logic

![image](https://cdn.hackclub.com/019fd55c-5781-7921-9aec-c710da082333/image.png)

The main station stores a series of **variables**, falling back to bit variables to conserve on memory when possible. These variables hold the status of all the stations including the local station's status, call requests, call targets, accept/decline flags, etc. 

A **non-blocking polling loop** constantly runs inside main station, which polls the side stations in the order of 2 -> 3 -> 4 sending a packet of 8 bits, divided into different flags which dynamically change for each polled station depending on the requests on/from that station and their target's responses. 

Similarly, another loop constantly runs every 20 ms to **check button status**, detecting presses & switches to control the UI such as scrolling through stations, calling, hanging, switching radio stations and turning radio on/off

So basically It's a bunch of inputs that come from user input from all stations that change stored variables that get reset later down the line and run through if conditions that tell the AT89C52s what to do next.

This is the last journal entry for this project & It's 7:30 AM (haven't slept) time to get that cart ready! ^_^