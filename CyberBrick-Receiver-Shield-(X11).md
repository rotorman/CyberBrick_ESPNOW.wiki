By inspecting the [original CyberBrick MicroPython code](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/) and the info provided at the [CyberBrick Quick reference](https://makerworld.com/en/cyberbrick/api-doc/cyberbrick_core/quickref.html), I was able to extract the full ESP32-C3 pin-mapping (GPIO 0 to 21) for the [receiver side X11 shield](https://eu.store.bambulab.com/de/products/remote-control-receiver-shield-1pcs).

<img height="200" alt="CyberBrick receiver shield" src="https://github.com/user-attachments/assets/192ff758-1d92-4fb5-9184-e7e166675e0b" /> <img height="200" alt="CyberBrick Controller Core" src="https://github.com/user-attachments/assets/ba607dd4-ff1b-40a7-9765-c07d1b804628" />

The X11 shield has the following mapping to the [CyberBrick core](https://eu.store.bambulab.com/de/products/multi-function-controller-core-1pcs) ESP32-C3 GPIO pins:

* GPIO Pin 0 - [Servo 4](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/servos.py#L13)
* GPIO Pin 1 - [Servo 3](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/servos.py#L12)
* GPIO Pin 2 - [Servo 2](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/servos.py#L11)
* GPIO pin 3 - [Servo 1](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/servos.py#L10)
* GPIO Pins 4 & 5 - [Brushed motor 1](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/motors.py#L10-L11) (See<a href="#footnote1" id="note1ref"><sup>1</sup></a> for more info why two pins are required)
* GPIO Pins 6 & 7 - [Brushed motor 2](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/motors.py#L12-L13) (See<a href="#footnote1" id="note2ref"><sup>1</sup></a> for more info why two pins are required)
* GPIO Pin 8 - NeoPixel LED on CyberBrick core PCB (from image above)
* GPIO Pin 9 - user button/key (from image above)
* GPIO Pin 10 - [Master or slave role pin](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/app/rc_main.py#L201-L205), for Master it needs to be pulled high, for Slave pulled low (apparently works also as Slave when unconnected).
* GPIO Pin 20 - [NeoPixel LED channel 2](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/leds.py#L14) or alternatively [PWM controlled buzzer channel 2](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/buzzer.py#L12)
* GPIO Pin 21 - [NeoPixel LED channel 1](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/leds.py#L13) or alternatively [PWM controlled buzzer channel 1](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/buzzer.py#L11)

In addition (from https://makerworld.com/en/cyberbrick/api-doc/cyberbrick_core/quickref.html#pins-and-gpio ):

* GPIO Pins 18 & 19 are used for REPL USB D- and D+ respectively
* GPIO Pins 12 to 17 are used for connecting the embedded flash

-----------------------------------------------------------------------------

In the original CyberBrick core MicroPython code, the PWM output is controlled via [MicroPython.timer0](https://docs.micropython.org/en/latest/library/machine.Timer.html) at 50 Hz PWM frequency and has only 20 steps (various output duty cycles) per movement direction (20 steps forward, 20 steps backwards plus off, thus 41 various steps/options per motor channel).

Timer0 is initialized to run at 1 kHz and the duty cycle is generated in software code in Timer0 callback:
https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/app/control.py#L602-L605 ->
https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/app/control.py#L1013-L1014 ->
https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/motors.py#L74-L113 ->
https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/motors.py#L15

My guess is, that CyberBrick developers opted for Timer0 based solution for the PWM, and NOT the much simpler and better [machine.pwm](https://docs.micropython.org/en/latest/esp32/tutorial/pwm.html) option that is available for ESP32-C3, as ESP32-C3 can have a maximum of 6 PWM outputs, as also written in the [quick reference](https://makerworld.com/en/cyberbrick/api-doc/cyberbrick_core/quickref.html#pwm-pulse-width-modulation). The HTD8811 dual brushed motor controller, as used on the X11 receiver shield, needs two pins per motor. With 4 servo outputs, this would sum up to a total of 8 PWM channels needed, which is more than ESP32-C3 on the CyberBrick core can do in hardware. Even though it would be possible to drive one motor from the hardware PWM, the other motor would then still need a different solution. Likely, to have both motors behave similarly, a decision was made to drive both from Timer0 software PWM routing.

20 steps per direction is pretty coarse when compared with typical todays RC toys, where typically 9 to 12 bits per proportional channel are used (512 to 4096 steps over both movement directions combined). Also most todays motor controllers run at higher PWM frequencies, typically between 1 and 30 kHz, whereas indeed there are higher switching losses at higher frequencies. Higher frequencies cause less vibration, especially on smaller motors with not so much inertia weight.

Servo outputs on the other hand do use [machine.pwm](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/servos.py#L8).
As the code implements [PWM.duty()](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/servos.py#L86), instead of [PWM.duty_u16()](https://makerworld.com/en/cyberbrick/api-doc/library/machine.PWM.html#machine.PWM.duty_u16), only 10 bit resolution (instead of full 16 bit) can be utilized with the original CyberBrick MicroPython code for the full duty cycle (for more see [here](https://github.com/micropython/micropython/blob/4bd99260dc31ab5dbc8dcfb64a6255cd50eb4de7/ports/esp32/machine_pwm.c#L85)).

In [set_angle()](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/servos.py#L77) mode, this evaluates to values 25 to 127 in full 1024 step range for the full 20ms PWM period, which 
results in `25/1024 * 20=0.49ms` to `127/1024 * 20=2.48ms` servo pulse range for the 0 to 180 degree input value.

In [set_speed()](https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/servos.py#L195) mode `(76.8-51.2)/1024 * 20=0.5ms` to `(51.2+76.8)/1024 * 20=2.5ms` servo pulse is used.

The resolution in `set_angle()` mode is `127-25=102` steps or `1.77°`, which is not great, especially for steering a model. In `set_speed()` mode the resolution is `201` steps (integers from `-100` to `+100`).

Do note that the proportional input from the remote control is [12-bit (4096 steps)](https://makerworld.com/en/cyberbrick/api-doc/cyberbrick_core/lib/rc_module.html#rc_slave_data).

<sup id="footnote1">1</sup>Both brushed motor outputs are controlled via Heroic HTD8811 that uses two pins per motor. The speed value is converted into these two outputs in code in: https://github.com/CyberBrick-Official/CyberBrick_Controller_Core/blob/b5fc07d44d65143cfef1164ae6234099fcb11d62/src/app_rc/bbl/motors.py#L308-L327 (alternatively see [Heroic HTD8811 datasheet](https://datasheet4u.com/pdf-down/H/T/D/HTD8811-HEROIC.pdf) page 8 for this info).