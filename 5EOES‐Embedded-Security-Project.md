This project aims to attack and find the password securing a vault represented by an 'arduino Uno'. The embedded device is flashed with an unknown firmware. The goal must be achieved by a hardware attack using a fault injection and/or power analysis.


![Arduino](https://github.com/user-attachments/assets/05a44c70-fbb9-42de-8ef7-e2aea082703d)

## Firmware
First of all, the firmware needs to be flashed on the arduino uno using the following command in the avrdude folder : 

    .\avrdude.exe -v -patmega328p -carduino -P COMXX -b115200 -Uflash:w:secure_sketch_v20251015.2.elf 
Important : use the correct COM port and copy the firmware into the avrdude folder before exuting the command.

## Communication 

### Serial COM
After flashing the firmware, we can see that the usb serial port of the arduino uno is unusable :

<img width="523" height="198" alt="image" src="https://github.com/user-attachments/assets/0973288e-ea62-4b0d-8166-5c2942ceb74b" />

Another entry point can be exploited using a UART communication port.

### UART COM
This means finding an available UART communication and adapting the Baud rate to try finding an entry point.
To do so, we use a CH340 HW-193 board : a USB to UART adapter.

![CH340](https://i0.wp.com/makerselectronics.com/wp-content/uploads/2024/03/CH340G-RS232-Upgrade-To-USB-TTL-Converter-Upgrade-USB-To-Serial-Port-USB-TTL-Serial-Adapter-2-1001x1001.jpg?resize=300%2C300&ssl=1)

The correct pins are the **_pin 11_** connected to **Rx** and the **_pin 10_** connected to **Tx** with a Baud rate of **115200**. Do not forget the **5V** and **GND** pins and be careful to plug only the CH340 on your PC, not the arduino.
Well done, a password can be entered but the access is denied.

<img width="513" height="303" alt="image" src="https://github.com/user-attachments/assets/9ca96482-770d-48e6-9c96-13142783d035" />

Well done, a password can be entered but the access is denied. A valid password must be entered to access the secret key phrase hidden into the vault.

### Preparation to Analysis
Before going further, we need to make the arduino open to attack. Meaning that we can access the pins of the ATMEGA328p microcontroller for future measures. 
First, remove the ATMEGA328p mcu then wire it according to the following schematic : 

![ATMEGA328p schematic](https://github.com/Arthuritopy/Uno-Attack/blob/main/Image/ATMEGA328p%20schematic)

Note that the values of the resistors and capacitors are respectively : 100 Ohms and between 100 to 300 µF.

## Power Analysis 