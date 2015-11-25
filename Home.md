Even if a search on google with the keywords "DIY Nitrox Analyzer" gives a lot of results, I decided to create another one because it touch 3 areas I like and would appreciate to share my competencies with others (y.c. to recruiters):

* 3D CAD software ([FreeCad](http://www.freecadweb.org/))
* conception of an electronic circuit ([Eagle](http://www.cadsoftusa.com/))
* C/C++ development ([Arduino](https://www.arduino.cc/en/Main/Software))

Of course such kind of projet is not closed to topics above mentionned but needs a lot more skills (not exhaustive list : mechanics, chemistry (we will handle with 100% O2), pcb handling, soldering, etc.

I will try to be the most explicit possible providing explanations with graphs and or pictures, but if not, just make me know. 

Then Let's Go

## 3D CAD

## Electronics

## Firmware

Before talking about firmware and how we "see the thing", let's talk a couple of words about the heart of the Analyzer. 

To make things easier, and because I don't have the pretention to make better, I decided to use the well known development board ((Arduino Nano)[https://www.arduino.cc/en/Main/ArduinoBoardNano]) that encloses an ATmega328.

There is advantages and inconvenients to use such kind of development boards but for the current purpose the advantages are much more than inconvenients : It's ready to use :) and it provides with all I/O I need to achieve this project.

### Screens
![Splash Screen](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/firmware_splash_screen.png?raw=true)
![Idle Screen](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/firmware_idle_mode.png?raw=true)
![Flow Detection And Calibration](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/firmware_flow_detection_and_calibration.png?raw=true)
![Analyse results](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/firmware_measuring_nitrox.png?raw=true)

### Flowchart
![](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/flowchart.png?raw=true)