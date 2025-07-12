By inspecting the [original CyberBrick MicroPython code](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/) and the info provided at the [CyberBrick Quick reference](https://makerworld.com/en/cyberbrick/api-doc/cyberbrick_core/quickref.html), I was able to extract the full ESP32-C3 pin-mapping (GPIO 0 to 21) for the [transmitter side X12 shield](https://eu.store.bambulab.com/de/products/remote-control-transmitter-shield-1pcs).

<img height="200" alt="CyberBrick transmitter shield" src="https://github.com/user-attachments/assets/7968186c-e6d8-4b83-96ba-7f2e9a301d47" /> <img height="200" alt="CyberBrick Controller Core" src="https://github.com/user-attachments/assets/ba607dd4-ff1b-40a7-9765-c07d1b804628" />

The X12 shield has the following mapping to the [CyberBrick core](https://eu.store.bambulab.com/de/products/multi-function-controller-core-1pcs) ESP32-C3 GPIO pins:

* Pin 0 - analog input L1 (as written on X12 shield silk-screen) (on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote) used for 3-way switch)
* Pin 1 - analog input L2 (on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote) used for left joystick horizontal (x) axis)
* Pin 2 - analog input L3 (on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote) used for left joystick vertical (y) axis)
* Pin 3 - analog input R1 (on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote) used for single axis joystick)
* Pin 4 - analog input R2 (on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote) used for right joystick horizontal (x) axis)
* Pin 5 - analog input R3 (on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote) used for right joystick vertical (y) axis)
* Pin 6 - digital input K1 (as written on X12 shield silk-screen) (on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote) used for the button)
* Pin 7 - digital input K2 (not used on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote))
* Pin 9 - user button/key on CyberBrick core PCB, available on X12, but unused.
* Pin 10 - Master or slave role pin, pulled via 36 kOhms (two 18 kOhm resistor in series) to +3.3V on X12
* Pin 20 - digital input K4 (not used on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote))
* Pin 21 - digital input K3 (not used on [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote))

In addition (from [Quick reference](https://makerworld.com/en/cyberbrick/api-doc/cyberbrick_core/quickref.html#pins-and-gpio)):

* Pin 8 - NeoPixel LED on CyberBrick core PCB, pin not routed out of CyberBrick Core and thus not available on X12.
* GPIO Pins 18 & 19 are used for REPL USB D- and D+ respectively
* GPIO Pins 12 to 17 are used for connecting the embedded flash

Analog inputs expect a signal in the voltage range of 0 to +2.5V (with max. 11 dB attentuation, as in https://docs.espressif.com/projects/esp-idf/en/v4.4.2/esp32c3/api-reference/peripherals/adc.html). The X12 shield has 1 kOhm resistor in-between L(-eft) and R(-ight) analog inputs and CyberBrick Core pins in addition to GND connected filter capacitor (I did not de-solder the cap to figure out it's value).

The CyberBrick kit 3-position switch is connected to the 3-pin analog port, where one pin is GND, other +3.3V and third signal. The signal pin has two 10 kOhm resistors connected to it, one to GND and other to +3.3V. The switch in the middle is floating, thus half the +3.3V voltage is supplied via two 10 kOhm resistor voltage divider to the signal pin. By actuating the switch to either one or the other side, the signal pin is shorted either to GND or to +3.3V.

Digital inputs are similarly protected with a 1 kOhm resistor in series between the K pins and CyberBrick Core pins. In addition there is a filter cap to GND after the resistor, similar to analog inputs. In addition the digital pins are pulled high by a 18 kOhm resistor each on the CyberBrick Core side. The digital inputs expect to be shorted between GND and the signal pin.

Interestingly, the 5V pin of CyberBrick Core is not supplied with 5V by the X12 transmitter shield - I could measure only roughly +2V on that pin, whereas the battery pin was at over +8V with full battery and +3.3V pin correctly at +3.3V (+3.36V in my measurement).

The [original CyberBrick rc_app MicroPython code](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/tree/master/src/app_rc) does not include the source files for the transmitter side. We can only see frozen Python library `rc_module` being imported, [rc_module.rc_master_init()](https://makerworld.com/en/cyberbrick/api-doc/cyberbrick_core/lib/rc_module.html#rc_master_init) called and a call inside an infite loop polling an undocumented [rc_module.file_transfer()](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/app/rc_main.py#L20-L34) for any configuration updates.

--------------------------

I wrote a small test program (below) and checked the raw ADC values from the control elements included in the original [CyberBrick Hardware Kit](https://eu.store.bambulab.com/de/products/cyberbrick-hardware-kit) in a REPL terminal using the [CyberBrick official standard remote](https://makerworld.com/de/models/1395991-cyberbrick-official-standard-remote) hookup scheme:

```python
from machine import Pin, ADC
from time import sleep

# Comments list controls as used by the CyberBrick official standard remote
l1 = ADC(Pin(0), atten=ADC.ATTN_11DB) # 3-way-switch
l2 = ADC(Pin(1), atten=ADC.ATTN_11DB) # Left horizontal (LH) stick
l3 = ADC(Pin(2), atten=ADC.ATTN_11DB) # Left vertical (LV) stick
r1 = ADC(Pin(3), atten=ADC.ATTN_11DB) # Slider
r2 = ADC(Pin(4), atten=ADC.ATTN_11DB) # RH
r3 = ADC(Pin(5), atten=ADC.ATTN_11DB) # RV

k1 = Pin(6, Pin.IN)  # Button
k2 = Pin(7, Pin.IN)  # Not used
k3 = Pin(21, Pin.IN) # Not used
k4 = Pin(20, Pin.IN) # Not used

while True:
  print("{};{};{}; {};{};{}; {};{};{};{}".format(l1.read(), l2.read(), l3.read(), r1.read(), r2.read(), r3.read(), k1.value(), k2.value(), k3.value(), k4.value()))
  sleep(0.5)
```

The results (CyberBrick Core has ESP32-C3 with 12-bit ADC, range 0 to 4095):
* L1 (3-way-switch): right 8 to 20, middle 2297 to 2300, left 4095
* L2 (Left horizontal (LH) stick): right 17 to 20, center 2042 to 2136, left 4093 to 4095
* L3 (Left vertical (LV) stick): up 17 to 20, center 1931 to 1982, down 4095
* R1 (Slider): up 8 to 18, center 1788 to 1835, down 4095
* R2 (RH): right 7 to 18, center 1928 to 1992, left 4095
* R3 (RV): up 5 to 8, center 1869 to 1964, down 4095

The good news is that the full ADC range is nicely used by the CyberBrick system proportional inputs, the bad the relatively high noise and center hysterisis, which also explains, why stock code uses such a large deadzone value of 200 (code segments [here](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/app/control.py#L608), [here](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/app/control.py#L514) and [here](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/app/control.py#L539)) or even [500](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/app/control.py#L1106).

The default state of digital inputs K is high (=1), when actuated/pressed/shorted, they turn to 0. Thus they are low-active.