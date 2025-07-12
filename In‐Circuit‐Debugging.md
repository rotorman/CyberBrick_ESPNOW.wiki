The development and testing of the code in this repository was carried out using an [ESP32DevKitCv4](https://www.az-delivery.de/en/products/esp-32-dev-kit-c-v4), paired with a radio running [EdgeTX](https://edgetx.org/) firmware.

For in-circuit-debugging, [ESP-Prog](https://docs.espressif.com/projects/esp-iot-solution/en/latest/hw-reference/ESP-Prog_guide.html) on [ESP32DevKitCv4 target](https://github.com/rotorman/CyberBrick_ESPNOW/blob/c47778de16daed2436808f35ab7fbcbef78b65b6/ELRS_TX/platformio.ini#L35) with the following hookup-scheme was used:

<img alt="InCiruitDebugging" src="https://github.com/user-attachments/assets/e9500384-e0d4-487a-a51e-7efa3b67ce03" />

For successful connection, use ribbon cable for the ESP-Prog JTAG connector and keep the cable length less than 20cm (8"). Also, the cable connecting ESP32 development board to the radio, should use short and ideally twisted wires.

Further detailed description about the Espressif ESP-Prog debugging adapter can be found at the [Espressif's docu pages](https://docs.espressif.com/projects/esp-iot-solution/en/latest/hw-reference/ESP-Prog_guide.html).

For more information regarding setting up Visual Studio Code, PlatformIO and ESP-Prog on your system for in-circuit-debugging, check out a [wonderful article with informational video by Brian Lough](https://www.hackster.io/brian-lough/use-the-platformio-debugger-on-the-esp32-using-an-esp-prog-f633b6).

