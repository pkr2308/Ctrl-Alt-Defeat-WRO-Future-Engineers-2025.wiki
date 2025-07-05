## Tools required
The peripherals board uses an RP2040. C++ code is written using VSCode, and compiled/uploaded using the PlatformIO extension.

> [!NOTE]
>This board was programmed using Windows 10/11. The general steps stay the same for Linux and MacOS, but the specifics might differ.

You'll need the following software:
- VSCode (other editors should work, if they support PlatformIO projects)
- The PlatformIO extension for VSCode
- The RP2040 C/C++ SDK
- Picotool
- USB drivers for the RP2040

<br>

## Installing tools
### VSCode
You can get VSCode from [here](https://code.visualstudio.com/download). Follow the instructions the installer shows.



### PlatformIO
Follow [these](https://platformio.org/install/ide?install=vscode) instructions to get the PlatformIO extension for VSCode. If you don't want to use VSCode, PlatformIO has extensions for most IDEs. They also have an IDE of their own. **Note:** I have only tested with VSCode. You may need to do additional steps, depending on your IDE.


### RP2040 C/C++ SDK
You'll need the RP2040 C/C++ SDK installed and the `PICO_SDK_PATH` system variable set. Get the SDK from [here](https://github.com/raspberrypi/pico-sdk).
> [!WARNING]
>Changing system variables is dangerous if you do not know what you are doing. Only do the following steps if you are comfortable.

 To set the `PICO_SDK_PATH` variable (on Windows 10/11), open *Edit the system environment variables* from the control panel. Open `Environment Variables`. Navigate to `System Variables`. Press `New`. Set the variable name to `PICO_SDK_PATH` and the variable value to the location where you installed the SDK. This lets other programs find the SDK.


### Picotool
Picotool is what lets PlatformIO upload code to the RP2040. Get the Picotool source code from [here](https://github.com/raspberrypi/picotool), and follow the instructions in the README to compile and install Picotool.


### USB Drivers
You may need specific USB drivers. The recommended way to download these is to use [Zadig](https://zadig.akeo.ie/). Plug in your RP2040 and open Zadig. Select it in the dropdown list. Choose a driver (I used WinUSB). Press `Install Driver`.

<br>

Congratulations! At this stage, you should be able to open up the Peripherals Board PlatformIO project, and flash your RP2040! The first compilation might take a while, since PlatformIO may need to download the Arduino-Pico board core and other SDKs.