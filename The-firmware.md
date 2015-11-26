Before talking about firmware and how we imagine "the beast", let's talk a couple of words about the heart of the Analyzer. 

## Arduino Nano development board
To make things easier, and because I don't have the pretention to make better, I decided to use the well known development board ((Arduino Nano)[https://www.arduino.cc/en/Main/ArduinoBoardNano]) that encloses an ATmega328.

There is advantages and inconvenients to use such kind of development boards but for the current purpose the advantages are much more than inconvenients : It's ready to use :) and it provides with all I/O I need to achieve this project.

* Multiple digital I/O for button pooling, leds, flux sensor etc
* Multiple analog inputs to get remaining battery voltage, o2 cell value, etc
* Built-in I2C bus
* And the most important, lots of well tested libraries ready to use
  

## Screens
Well let's have a look at the future screens. 

![Splash Screen](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/firmware_splash_screen.png?raw=true)
![Idle Screen](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/firmware_idle_mode.png?raw=true) 
![Flow Detection And Calibration](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/firmware_flow_detection_and_calibration.png?raw=true)
![Analyse results](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/firmware_measuring_nitrox.png?raw=true)

The first represents the splash screen (signature screen), the second the idle screen, displayed after the splash but before any action, the third is the screen displayed after button start is pressed and the last is displayed while analyzing oxygen mix, at the end of the analyze the progress bar is clear and only remains the O2 percent and the buttons description.

## Flowchart

Let's define a little bit of the programm excution flow.

![](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/resources/flowchart.png?raw=true)

## Let's talk about the code