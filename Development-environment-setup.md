_The version numbers are the ones that has been tested and working with this project!_

## Install Arduino IDE

- Download and install [Arduino IDE](https://www.arduino.cc/en/Main/OldSoftwareReleases#previous). Version 1.8.2 on Windows 10 works fine!

## Install ESP8266 board

- Start Arduino and open **File** > **Preferences** window.
- Enter `http://arduino.esp8266.com/stable/package_esp8266com_index.json` into Additional Board Manager URLs field. 
  - You can add multiple URLs, separating them with commas.
- Open **Tools** > **Board** > **Boards Manager** and search for **esp8266** platform.
- Select version **2.3.0** from a drop-down box.
- Click install button.
- Don't forget to select **WeMos D1 R2 & Mini** from **Tools** > **Board** menu after installation.

## Install libraries

Install these libraries from the Library Manager:

- In Arduino, open **Sketch** > **Include Library** > **Manage Libraries**
- Search and install the following:
  - FastLED (3.1.3)
  - ArduinoJson (5.13.2)

Install these libraries using the **Add .ZIP library** function:

- Download the following repositories as zip:
  - easyMesh: https://github.com/sfranzyshen/easyMesh
  - ArduLibraries: https://github.com/blackhack/ArduLibraries
- In Arduino, open **Sketch** > **Include Library** > **Add .ZIP Libraries...**
- Select the zip files you just downloaded (or any other zip library) and click **Open**