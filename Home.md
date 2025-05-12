📦 Arduino Backup Tool
Arduino Backup Tool is a graphical utility designed to extract and restore the firmware (.hex) and EEPROM (.eep) memory from Arduino boards (like the Nano or Uno) using AVRDUDE.

This tool is ideal for creating backups of an already programmed Arduino board or cloning its firmware to other devices. It is especially useful when the original source code or project file is unavailable.

🧠 Why Backup Instead of Reverse Engineering?
Arduino compilers (like the Arduino IDE) translate human-readable C/C++ source code into machine code stored in the board as a .hex file. This file:

Cannot be converted back to the original source code,

Loses all comments, variable names, and structure,

Is meant solely for execution by the microcontroller.

Therefore, this tool does not retrieve your sketches or source code, but only the compiled binary (the firmware running on the device), which can be:

Used to replicate the behavior of the board,

Restored in case of memory corruption or reprogramming,

Shared to flash other identical boards (useful in production or maintenance).

🧰 Use Cases
Backup firmware before reprogramming a board

Flash identical firmware to multiple boards (duplication)

Save EEPROM contents that hold configuration or calibration data

Avoid accidental loss of working firmware when the source is gone
