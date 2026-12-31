![LucyFEAR_fix](./LucyFEAR_fix_GitHub.png)
Drone Pilot Assistant

😈 LucyFEAR_fix v.1.2.0
Application Features
LucyFEAR_fix is a tool designed for installing and repairing USB drivers and performing diagnostics on FPV drone flight controllers.

🔧 1. Driver Installation and Repair
- Automatic detection of connected USB devices.
- Installation of missing drivers.
- Repair of incorrectly assigned drivers.
- Driver reinstallation.
- Restoration of Virtual COM Ports (VCP).
- DFU mode driver repair.
- WinUSB installation and restoration.
- USB Composite device repair.
- Re-enabling devices disabled in Windows.
- Automatic verification of successful repairs.

🧠 2. Supported Microcontrollers
STMicroelectronics
- STM32 F405
- STM32 F411
- STM32 F722
- STM32 F745
- STM32 F765
- STM32 H723
- STM32 H743
- STM32 H750
- STM32 G4
ArteryTek
- AT32 F435
- AT32 F437
- Other compatible AT32 devices.
Other families
- Geehy APM32
- GigaDevice GD32
Support depends on the device's USB identifier and interface type.

🔌 3. USB-to-UART Converter Support
- Silicon Labs CP210x
- WCH CH340
- WCH CH341
- WCH CH343
- WCH CH343C
- WCH CH9102
- FTDI FT232

🛠️ 4. Advanced ArteryTek AT32 Repair
- Virtual serial port repair.
- Composite interface repair.
- DFU bootloader interface repair.
- Restoration of missing WinUSB interfaces.
- Additional repair method using the original VirtualCOM Composite v1.0.31 installer.
- Additional repair method using the original Artery DFU v1.0.30 installer.
- Automatic verification of installation results.

🔍 5. Intelligent USB Diagnostics
- Identification of connected device types.
- Reading USB VID and PID identifiers.
- Detection of VCP, DFU and Composite modes.
- Display of currently assigned and expected drivers.
- Driver version verification.
- Detection of conflicts involving WinUSB, libusbK, libusb0 and usbser.
- Detection of DFU interface issues.
- Detection of missing COM port assignments.
- Identification of selected USB descriptor errors.
- Automatic troubleshooting recommendations.
- Interpretation of Windows error codes 10, 14, 22, 28, 31, 43 and 52.

🔗 6. COM Port Diagnostics
- Detection of available serial ports.
- Display of COM port numbers.
- COM port availability testing.
- Detection of busy ports or insufficient access permissions.
- Verification of correct COM port mapping in Windows.
- Port availability checks before driver reinstallation.

📡 7. MSP Communication
- Establishing communication with compatible flight controllers.
- Testing flight controller responses.
- Betaflight and INAV identification.
- Reading the MSP API version.
- Flight controller firmware identification.
- Validation of received data.
- Detection of unresponsive flight controllers.

🚀 8. Automatic DFU Mode Switching
- Switching compatible Betaflight flight controllers into bootloader mode without physically pressing the BOOT button.
- Checking the arming status before restarting.
- Flight controller identity verification.
- Protection against accidentally restarting the wrong flight controller.
- Automatic bootloader detection after restarting.
- Verification of successful DFU mode activation.
  
🔬 9. FC Inspector
Flight Controller Information
- Flight controller name.
- Manufacturer identifier.
- Microcontroller model.
- Firmware target.
- Betaflight or INAV version.
- MSP API version.
- ARM/DISARM status.
Hardware Diagnostics
- Gyroscope detection.
- Dual gyroscope detection support.
- Accelerometer identification.
- Barometer identification.
- CPU temperature monitoring.
- CPU load monitoring.
- Blackbox storage information.
- Flash memory and SD card capacity and available space checks.
Arming Disable Diagnostics
- Detection of conditions preventing the drone from arming.
- Display of arming disable flags.
- Explanation of individual errors.
- Identification of flags including RXLOSS, FAILSAFE, NOGYRO, THROTTLE, MSP and GPS.
- Display of multiple simultaneous arming disable conditions.
Additional Features
- Data refreshing using the Refresh button or F5 key.
- Timestamp of the last data reading.
- Copying a complete flight controller report.
- Diagnostics without modifying the flight controller configuration.
The availability of individual parameters depends on the firmware version and flight controller capabilities.

💾 10. Offline Operation
- Driver installation without an internet connection.
- Embedded STM32 driver packages.
- Embedded ArteryTek installers.
- Embedded Silicon Labs drivers.
- Embedded WCH drivers.
- Support for the local FTDI.cab package.
- Automatic extraction of required files.
- Driver package integrity verification using SHA-256.
- Ability to run the application directly from a USB flash drive.

📋 11. Diagnostic Reports
- Generation of detected device reports.
- Generation of FC Inspector reports.
- Copying reports to the clipboard.
- Driver and device status information.
- Information about performed repairs.
- Report generation in the selected language.

🛡️ 12. Safety and Protection
- Confirmation before making driver changes.
- Device identifier verification before repair.
- Administrator privilege verification.
- Protection against accidentally switching an armed flight controller into DFU mode.
- Integrity verification of included drivers.
- Detection of required Windows restarts.
- No automatic transmission of diagnostic reports over the internet.
- Preservation of flight controller configuration and firmware.

🌍 13. Five Supported Languages
- 🇵🇱 Polish
- 🇺🇦 Ukrainian
- 🇬🇧 English
- 🇩🇪 German
- 🇫🇷 French
- Persistent user preferences.
- Built-in help section.
