The electronic board is a very simple one where the main goal is to bind components together. 

Below a picture of the schematic and of the routed board.

<img src="https://raw.githubusercontent.com/sergio-alves/NitroxAnalyzer/master/docs/images/schematic.png" height=300/> <img src="https://raw.githubusercontent.com/sergio-alves/NitroxAnalyzer/master/docs/images/board.png" height=300/>

### The controller

To avoid to reinvent the wheel I decided to use an arduino nano board, but feel free to create your own controller. It should at least have a serial port (rx/tx) to communicate with the bluetooth module.

### The ADC

Even if nano board has an ADC with 7/8 channels, the precision needed by the application is far more important than the one available with a simple ATmega328 (only a resolution of 10 bits) while the [ADS1210](http://www.ti.com/product/ads1210) has a precision of 24 bits.

The R17 O2 Cell returns a voltage going from ~0 mv for a 0% O2 rate while with a 100% O2 mix we can expect a 50mV output.

With a 10 bits resolution for a normal 5V range means that each step is equivalent to 4.8828125 mV/bit, that's clearly not precise enough, even if we use the ATmega328 internal reference of 1.1 V the precision is 1.1/2^10 = 1.07421875 mV/bit that's bigger than 1% O2 change for each measured bit. 

It means that any small change in signal means 1 or more % error in the measurement. Still a bad solution.

With the ADS1210 from Texas Instruments and the 23 bits resolution (5 / 2^23) = 298.023223876953125 nV we can get very clean measurements.

## Board UV Insolation, revelation, engraving

Do a google search to get some methods to do it. The results can be seen below, the engraved board ready to be drilled and then soldered.

<img src="https://raw.githubusercontent.com/sergio-alves/NitroxAnalyzer/master/docs/images/20160121_104506.jpg" height=300/>

## The complete main board

The resulting board after being drilled, 

<img src="https://raw.githubusercontent.com/sergio-alves/NitroxAnalyzer/master/docs/images/20160121_110440.jpg" height=300/>

And now after being soldered.

<img src="https://raw.githubusercontent.com/sergio-alves/NitroxAnalyzer/master/docs/images/20160121_151821.jpg" height=300/>