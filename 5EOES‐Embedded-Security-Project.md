This project aims to attack and find the password securing a vault represented by an 'arduino Uno'. The embedded device is flashed with an unknown firmware. The goal must be achieved by a hardware attack using a fault injection and/or power analysis.


![Arduino](https://github.com/user-attachments/assets/05a44c70-fbb9-42de-8ef7-e2aea082703d)

## Serial COM
After flashing the firmware, it quickly came that the usb serial port of the arduino uno was unusable :

<img width="523" height="198" alt="image" src="https://github.com/user-attachments/assets/0973288e-ea62-4b0d-8166-5c2942ceb74b" />

## UART COM
This means finding an available UART communication and adapting the baud rate to try seeing an entry point.
To doo so, we use a CH340 board : a USB to UART adapter.

The correct pins are the pin 11 connected to Rx and the pin 10  connected to Tx. Hourra, a password can be entered but the access is denied.

<img width="513" height="303" alt="image" src="https://github.com/user-attachments/assets/9ca96482-770d-48e6-9c96-13142783d035" />

## Attack Tree