In Arduino platforms, μSim is designed to load bin data from the SD card. To implement this setup use commonly available [micro SD card module](https://www.amazon.com/dp/B07BJ2P6X6), which comes with level-shifter. 

The suggested wiring layouts for _Arduino Uno_ and _Arduino MEGA 2560_ are illustrated below.

### Arduino Uno

![Arduino Uno SD Card Connection](https://raw.githubusercontent.com/wiki/dilshan/usim/images/sdcard_arduino.jpg)

| Card Module Pin | Pin ID | Arduino Pin |
|-----------------|--------|-------------|
| 1               | GND    | GND         |
| 2               | VCC    | 5V          |
| 3               | MISO   | 12          |
| 4               | MOSI   | 11          |
| 5               | SCK    | 13          |
| 6               | CS     | 10          |

### Arduino MEGA 2560

![Arduino MEGA 2560 SD Card Connection](https://raw.githubusercontent.com/wiki/dilshan/usim/images/sdcard2560_arduino2.jpg)

| Card Module Pin | Pin ID | Arduino Pin |
|-----------------|--------|-------------|
| 1               | GND    | GND         |
| 2               | VCC    | 5V          |
| 3               | MISO   | 50          |
| 4               | MOSI   | 51          |
| 5               | SCK    | 52          |
| 6               | CS     | 53          |

After setting up the board, compile and upload the script at `/src/arduinousim` directory into the _Arduino_. Before compile, makes sure to select the correct board type from the _Arduino IDE_.

To run the simulation, copy the _bin_ file into the micro SD card and rename it as `usimboot.bin`. As the last step insert micro SD card into the SD card module and press the _Reset_ button at the _Arduino_ board.