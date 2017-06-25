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

### Steps: 

#### 1. Download the [Arduino IDE](https://www.arduino.cc/en/Main/Software) if you haven't.

#### 2. Connect your USB-TTL converter to your SPEEEduino

<p align="center"><img src="https://github.com/sammy0025/SPEEEduino/raw/master/Image%20Assets/Documentation/CP2102_Connected.jpg" width=85% alt="CP2102 USB-TTL converter attached to SPEEEduino" /></p>

Use the following table to wire your SPEEEduino up correctly. In this page, we are using a CP2102 USB-TTL converter. Your converter might be different, but make sure that it uses 5V logic levels and outputs 5V power, not 3.3V.

| USB-TTL converter | SPEEEduino |
| --- | --- |
| DTR | DTR |
| TX | RX |
| RX | TX |
| 5V or VCC | VCC |
| GND | GND |

#### 3. Plug your USB-TTL converter into your computer and select the correct COM port on the Tools menu

<p align="center"><img src="https://github.com/sammy0025/SPEEEduino/raw/master/Image%20Assets/Documentation/Serial_Port_Select.png" width=85% alt="Selecting serial port" /></p>

There should only be 1 COM port visible if you have not plugged in any other serial devices. The picture depicted is for macOS users.

#### 4. Select "Arduino Uno" from Tools > Boards, as the SPEEEduino is based off the Arduino Uno.

<p align="center"><img src="https://github.com/sammy0025/SPEEEduino/raw/master/Image%20Assets/Documentation/Board_Select.png" width=85% alt="Selecting board type" /></p>

#### 5. Go to File > Examples > 01.Basics > Blink and click it. Press the Upload button to upload the simplest "Blink" program to the SPEEEduino, which simply blinks a LED on the board.

<p align="center"><img src="https://github.com/sammy0025/SPEEEduino/raw/master/Image%20Assets/Documentation/Blink_Select.png" width=85% alt="Selecting Blink program" /></p>

That's it! You're done with uploading your very first program onto an SPEEEduino board!

### Burning Bootloader to SPEEEDuino

**Note: This is for advanced users only**

* **REMEMBER NOT TO** insert ESP-01 into the board first. 
* Launch Arduino IDE, and follow these steps: 
    1. Connect the circuit as shown in the picture below.

    <p align="center"><img 
    src="https://github.com/sammy0025/SPEEEduino/raw/master/Image%20Assets/Documentation/CP2102_Connected.jpg" 
    width=85% alt="CP2102 USB-TTL converter attached to SPEEEduino" /></p>


    2. Connect the Arduino Uno to your computer, then go to:
       > File > Examples > ArduinoISP 


       > Tools > Board : Arduino/Genuino Uno > Select Port > Burn Bootloader 
    3. The bootloader would take some time to burn, so relax for a bit :)
* To test that it works, go to:
    > File > Examples > 01.Basics > Blink


    before connecting the CP2102 to the SPEEEduino and uploading the code.

Does it work? If it does, give yourself a pat on the back, and maybe ~~crack open a cold one~~. Cheers and have fun! :) 