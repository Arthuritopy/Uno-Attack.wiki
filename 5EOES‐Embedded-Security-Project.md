This project aims to attack and find the password securing a vault represented by an 'arduino Uno'. The embedded device is flashed with an unknown firmware. The goal must be achieved by a hardware attack using a fault injection and/or power analysis.


![Arduino](https://github.com/user-attachments/assets/05a44c70-fbb9-42de-8ef7-e2aea082703d)

## Firmware
First of all, the firmware needs to be flashed on the arduino uno using the following command in the avrdude folder : 

**Windows**

    .\avrdude.exe -v -patmega328p -carduino -P COMXX -b115200 -Uflash:w:secure_sketch_v20251015.2.elf 
Important : use the correct COM port (check your Device Manager) and copy the firmware into the avrdude folder before exuting the command.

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

## Preparation to Analysis
Before going further, we need to make the arduino open to attack. Meaning that we can access the pins of the ATMEGA328p microcontroller for future measures. 
First, remove the ATMEGA328p mcu then wire it according to the following schematic : 

![ATMEGA328p schematic](https://github.com/Arthuritopy/Uno-Attack/blob/main/Image/ATMEGA328p%20schematic)

Note that the values of the resistors and capacitors are respectively : 100 Ohms and between 100 to 300 µF. The Tx and Rx can be connect to the Pin 16 and 17 on the ATMEGA : 

![ATMEGA328p](https://www.bitfoic.com/upload/20231213/25844c0c0e8684550735d6f25012063d.jpg)

### ChipWhisperer 

To make this analysis work, we have to use a CW Nano. 
First of all, the ChipWhisperer toolchain must be downloaded following this guide : https://chipwhisperer.readthedocs.io/en/latest/

According to the [Chiwhisperer Pinout](https://chipwhisperer.readthedocs.io/en/v6.0.0b/Capture/20-pin-connector.html#id15), we can connect the arduino to the CW nano as follows : 

| Pin CW | Name      | Pin Arduino |
|-------------|-----------|-------------|
| 8           | VREF      | 5V
| 10          | UART Rx   | 16
| 11          | UART Tx   | 17
| 17          | GND       | GND

To prevent from interference and noise with the integrated target in the nano board , you have to desolder those pads : 

![CW Nano pads](https://github.com/parastuffs/Embedded-Security/raw/main/Images/cw-nano-jumpers.jpg)

Before moving on, the last step is to configure this embedded target as high impedance following this guide [Configure the embedded target as high Z](https://github.com/parastuffs/Embedded-Security/wiki/Connecting-to-an-external-target#configure-the-embedded-target-as-high-z)

## Power Analysis 
Power Analysis is a form of side-channel attack used to break password checks an real cryptographic systems. The most basic type of power analysis is a simple extension of a timing analysis attack, used to find a 4 digit PIN for example, except that the analysis inspects the power profile during execution. Power analysis can be separated in two categories : simple (SPA) and differential (DPA). 

### Simple vs Differential Power Analysis
An SPA allows to examine, visually in general, the execution of an algorithm via the power consumption. The power trace of an execution can show a identifiable pattern from specific algorithm steps. 
SPA can be more difficult than DPA in a noisy or low-resolution leakage scenario but is much simpler. It is particularly effective against weak implementations or unsecured PIN/verification routines. 

DPA uses statistical analysis of many power traces to extract secret information. It is useful when dealing with extremely small biases in power consumption that are invisible in a single power trace. DPA requires thousands to billion of traces but it is far more effective than SPA against well-designed, non-protected implementations. 

In  this project, the most appropriate approach is through a single power analysis. The Arduino and his firmware are a weak implementation than can be attacked with visible power traces. DPA would be overkill since we don't need to extract subtle correlations. The vulnerability is structural and visible in single traces.

### Vulnerability
The firmware check a password input following an early_exit_compare function. This means that the function exits immediately when it finds a mismatch and creates a distinctive power signature for each character position. The signal can be analyzed via the Chipwhisperer and the resulting plot should look like this example : 

![Power Traces Example](https://github.com/Arthuritopy/Uno-Attack/blob/main/Image/Power_Traces_example)

In this example, the power trace repeat itself each times a character input is correct. As soon as the function sees an incorrect character, the power trace switch to another step of the execution.

The important factor to keep in mind is that every correct character, the power trace length is longer than the others. 

In addition, the pin 13 is set to LOW for the entire time except for the duration of the password verification (set to HIGH).

### Attack Strategy 
First of all, the pin 13 helps to find the first correct character by making a timing analysis. When entering the password verification with a one character input, the duration of the variable set to HIGH can indicate the first character if timing is greater then the other tries.

Secondly, we can analyze the mean power trace length vulnerability. When trying every character, the returning power trace can be compared between all tries. The correct character will produce the longest trace compared to others. 

After finding that, with the help of a hint, the first character is 'f', we can try any other second character (using ASCII characters taken from the decimal range 33 (!) to 126 (~)) automatically and look at the power traces. The character associated with the longest trace length will be the correct one. The process can be applied for the rest of the password. We can continue until "Access Granted".

Unfortunately, due to a lack of time, i do not have a notebook ready for this attack.

## Countermeasures

No single-fix will work, it is better to combine multiple countermeasures to raise the attacker effort.
The following countermeasures helps to increase the security against side-channel attacks.  

### Constant Time Comparison 

This method is simple and effective. We simply remove the early exit that terminates on the first differing byte and force the firmware to check all characters in one step. 
    
    bool constant_time_compare(const char *attempt) {
        size_t pass_len = sizeof(PASSWORD) - 1;
        
        volatile uint8_t result = 0; #1

        for (size_t i = 0; i < pass_len; ++i) {
            result |= (PASSWORD[i] ^ attempt[i]); #2
        }
    return (result == 0); #3

#1 A volatile keyword is added to ensure that the compiler keeps every operation as written and keep a constant-time behavior.

#2 We calculate the XOR ('^'), meaning that if bytes are the same the result is zero and nonzero otherwise. The OR ('|') accumulate all XORs, meaning that if a single bit differs, the mismatch will be remembered. 

#3 It returns a result == 0 only if all characters matched but we always check all 8 characters. 

### Hash-based Comparison 

This second option can be added to the first countermeasure to increase security. 

The idea is to hash the password with a salt so that we never store the actual password into the firmware. The hash is stored and compared with the hash of the challenge password. The major advantage is that even one false character will result in a complete different hash value meaning that the power traces are unusable to know character is incorrect. 

Here is an example of what a hash-based comparison could look like : 

    # Store only the hash value
    const uint8_t PASSWORD_HASH[32] = { 
    0x3a, 0x7b, 0x9c, ... 
    };

    bool check(const char *attempt) {
        # Hash the attempt password
        uint8_t attempt_hash[32];
        sha3_hash(attempt, attempt_hash);
  
        # Compare hashes (constant-time)
        return constant_time_compare_bytes(attempt_hash, PASSWORD_HASH, 32);
    }

### Random Delay 

A random delay can be added to the password verification to obtain an unpredictable behavior. This delay comes at the start and/or the finish of the verification. It will transform the traces into just noise without a pattern. 

    delayMicroseconds(random(50, 200));  # Random wait before and/or after

The complete secured firmware that includes these countermeasures is available here [Secured Firmware](https://github.com/Arthuritopy/Uno-Attack/blob/main/Firmware/secure_sketch_v20251015.2_countermeasured.ino)

### Cipher Serial COM

Using Chacha20, the serial COM and UART can be ciphered. To be able to read an output in plain text, the attackers pc have to decrypt the data extracted from the execution. 

## Attack Tree 

[Attack_Tree.drawio](https://github.com/Arthuritopy/Uno-Attack/blob/main/Attack_tree.drawio)

## Vulnerability Assessment

Based on my attack strategy, i could evaluate the severity of this attack using the CVSS v4.0 : 

    CVSS:4.0/AV:P/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:N/SC:H/SI:N/SA:N/E:A/S:N/AU:Y/R:A/V:C/U:Red

This simulation gave me a score of 6.7/Medium score. The vulnerabilities found on this firmware and board are significant because it make things easy to get full access at the hash and salt protecting critical information. 


***

End of line 

***
