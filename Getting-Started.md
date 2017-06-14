**THANK YOU** for using SPEEEduino.
## Setup
### Things you need:

* *Most importantly, **yourself**.*
* Computer with Arduino IDE installed, download link [here](https://www.arduino.cc/en/Main/Software)
* An Arduino Uno with Bootloader burnt to it.
* The SPEEEduino board with:
    * CP2102 USB to TTL Converter
        * Some **Female - Female** Jumper Wires to connect from CP2102 to the board.
    * ESP-01 WIFI Chip

### Burning Bootloader to SPEEEDuino

* **REMEMBER NOT TO** insert ESP-01 into the board first. 
* Launch Arduino IDE, and follow these steps: 
    1. INSERT PICTURE OF CONNECTION HERE. Connect the circuit as show in the picture below.
    2. Connect the Arduino Uno to your computer, then go to:
        > File > Examples > ArduinoISP 


        > Tools > Board : Arduino/Genuino Uno > Select Port > Burn Bootloader 
    3. The bootloader would take some time to burn, so relax for a bit :)
* To test that it works, go to:
    > File > Examples > 01.Basics > Blink


    before connecting the CP2102 to the SPEEEduino and uploading the code.

Does it work? If it does, give yourself a pat on the back, and maybe ~~crack open a cold one~~. Cheers and have fun! :) 