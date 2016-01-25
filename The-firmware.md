Before talking about firmware and how we imagine "the beast", let's talk a couple of words about the heart of the Analyzer. 

## Arduino Nano development board
To make things easier, and because I don't have the pretention to make better, I decided to use the well known development board [Arduino Nano](https://www.arduino.cc/en/Main/ArduinoBoardNano) that encloses an ATmega328.

There is advantages and inconvenients to use such kind of development boards but for the current purpose the advantages are much more than inconvenients : It's ready to use :) and it provides with all I/O I need to achieve this project.

* Multiple digital I/O for button pooling, leds, flux sensor etc
* Multiple analog inputs to get remaining battery voltage, o2 cell value, etc
* Built-in I2C bus
* And the most important, lots of well tested libraries ready to use

## Screens
The screen UI was replaced by a more exciting Android App UI. [Read more](https://github.com/sergio-alves/NitroxAnalyzer/blob/master/software/android/NitroxAnalyzer/README.md)
