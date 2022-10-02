This guide will assist setup of the Arduino IDE for the MWR.

<br>

> Install the Arduino IDE
1. Download and install the lastest Arduino IDE

    https://www.arduino.cc/en/software

<br>

> Setup for ESP32
1. Open Arduino IDE and select **File** > **Preferences**
2. Enter the following into the **Additional Boards Manager URL** field

```https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json```

3. Open the Boards Manager. Go to **Tools** > **Board** > **Boards Manager**
4. Search for _esp32_ and install **esp32 by Espressif Systems**
5. Once installed close the Arduino IDE and relaunch it

<br>

> Install the SPIFFS Uploader tool

1. Download **ESP32FS-1.0.zip**

   https://github.com/me-no-dev/arduino-esp32fs-plugin/releases/

2. Find your _Sketchbook location_. In your Arduino IDE, go to **File** > **Preferences** and check your Sketchbook location
3. Go to your _Sketchbook location_ (Windows Users: Copy and paste the Sketchbook location into file explorer)
4. Create an new folder called **Tools**
5. Copy the ***contents*** of the ESP32FS-1.0.zip into the tools folder created in the last step. The created file structure should look like:

``` <Sketchbook-location>/tools/ESP32FS/tool/esp32fs.jar ```

6. Restart the Arduino IDE

<br>

> Install ESPAsyncWebServer module
1. Download ESPAsyncWebServer (Select **Code** then **Download as Zip**)

    https://github.com/me-no-dev/ESPAsyncWebServer

2. In Arduino IDE, go to **Sketch** > **Include Libary** > **Add .zip Libary**
3. Select the ZIP file downloaded

<br>

> Install AsyncTCP
1. Download AsyncTCP (Select **Code** then **Download as Zip**)

https://github.com/me-no-dev/AsyncTCP

2. In Arduino IDE, go to **Sketch** > **Include Libary** > **Add .zip Libary**
3. Select the ZIP file downloaded

<br>

> Install ESP32-AudioI2S
1. Download ESP32-AudioI2S

    https://github.com/schreibfaul1/ESP32-audioI2S

2. In Arduino IDE, go to **Sketch** > **Include Libary** > **Add .zip Libary**
3. Select the ZIP file downloaded

<br>

> Download The MWR code
1. Download or Clone this repository
2. Open in the Arduino IDE
3. Connect the Lolin32 board via USB
4. Goto **Tools** > **Board** and Select **WEMOS LOLIN32**
5. Select the **Port** (eg COM1)
6. Select **Upload** (Right facing arrow)
7. Once the code has uploaded succesfully, select **Tools** > **ESP32 Sketch Data Upload** to upload data files
8. Restart the Lolin32 and follow configuration instructions to connect to Wifi
