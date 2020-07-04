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

### Launch μSim

After setting up the board, compile and upload the script at `/src/arduinousim` directory into the _Arduino_. Before compile, makes sure to select the correct board type from the _Arduino IDE_.

To run the simulation, copy the _bin_ file into the micro SD card and rename it as `usimboot.bin`. As the last step insert micro SD card into the SD card module and press the _Reset_ button at the _Arduino_ board.

### Port mapping

In _Arduino_ platforms, `PORTA` and `PORTB` registers are mapped to the hardware ports of the _Arduino_ board. The mapping details are listed in the below table.

| PORT      | Arduino Uno Pin | Arduino MEGA 2560 Pin |
|-----------|-----------------|-----------------------|
| PORTA [0] | A0              | 22                    |
| PORTA [1] | A1              | 23                    |
| PORTA [2] | A2              | 24                    |
| PORTA [3] | A3              | 25                    |
| PORTA [4] | A4              | 26                    |
| PORTA [5] | A5              | 27                    |
| PORTA [6] | _RESET_         | 28                    |
| PORTA [7] | _N/A_           | 29                    |


| PORT      | Arduino Uno Pin | Arduino MEGA 2560 Pin |
|-----------|-----------------|-----------------------|
| PORTB [0] | 0               | 37                    |
| PORTB [1] | 1               | 36                    |
| PORTB [2] | 2               | 35                    |
| PORTB [3] | 3               | 34                    |
| PORTB [4] | 4               | 33                    |
| PORTB [5] | 5               | 32                    |
| PORTB [6] | 6               | 31                    |
| PORTB [7] | 7               | 30                    |