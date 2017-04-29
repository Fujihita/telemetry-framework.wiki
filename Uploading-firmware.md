# Uploading firmware

Telemetry framework supports two types of node clients: SIM800A + Arduino client and ESP8266 client. This section documents the parameters that need to be changed in the firmware files before using them and how to upload the firmware to the actual hardware (Arduino or ESP8266) using Arduino IDE.

## Modifying firmware parameters

By default, each client device can only open 10 ports. If you have Arduino Mega and need to operate more peripherals, you can increase the driver array size by changing this line

```
DriverManager driver[10];
```

You will also want to change the host server address and IP in these header lines. 

```
#define HOST "telemetryapp.azurewebsites.net"
#define HOST_IP "23.101.27.182"
```

or for SIM800A_firmware.ino file, it's this line:

```
#define HOST_URL ""
```
### GPRS users only

Connecting to GPRS service requires additional credentials in particular, you'll need to change these header lines according to the SIM card you're using. This should be public information so when in doubt, contact your mobile company and ask them directly (or google it).

```
#define APN_NAME "v-internet"
#define APN_USER ""
#define APN_PASSWORD ""
```

## Uploading sketch using Arduino IDE

Choose the correct firmware file in /Client firmware to compile in [Arduino IDE](https://www.arduino.cc/en/Main/Software). You will need [DriverManager library](https://github.com/Fujihita/telemetry-framework/tree/master/Client/DriverManager), which you can only get from this repository. Download the entire folder and put it in /libraries folder of your IDE's directory.

>*Despite the misleading name, please upload SIM800A_firmware.ino sketch to your Arduino and NOT your SIM800A GPRS module.*

To use ESP8266 firmware, you will also need [tzapu's WifiManager library](https://github.com/tzapu/WiFiManager). If you don't know how to upload firmware to ESP8266 using Arduino IDE, here's a handy [guide](http://ediy.com.my/blog/item/133-upload-sketch-to-the-esp8266-esp-07-esp-12-using-arduino-ide) to help you get started.

 