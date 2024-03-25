<div align = "center"><h1>HC-SR04 Ultrasonic Sensor</h1></div>
<div align = "center"><h2>Chris Lallo</h2></div>

<h2>Background</h2>
<p>The HC-SR04 is a common, affordable ultrasonic sensor, useful for low-range distance measurement and object detection. This device (and other ultrasonic sensors like it) waits for a trigger before sending an ultrasonic pulse through its transmitter. If the transmitted wave bounces back into the receiver, the device outputs a signal, denoting a received echo. Due to the simplicity of its operation and its cost-effectiveness (<$4.00), the HC-SR04 is commonly used in DIY embedded systems.</p>

<h2>Overview</h2>
<p>This repository houses a solution for interfacing with the HC-SR04 on an Arduino Uno R3, using an AVR toolchain to compile low-level embedded C and upload it to the Arduino. The example functionality given here intends for the user to connect a serial terminal (PuTTY, Tera Term, etc.) after uploading to the Arduino, at which point distance measurements in centimeters will be outputted every 0.2 seconds.</p>

<h2>Circuit Setup</h2>
Basic wiring for this circuit is shown in the diagram below. This schematic assumes that TRIG has been assigned to pin 2 and ECHO to pin 3. Ensure VCC goes to 5V and GND goes to an appropriate ground pin. <b>Note:</b> for pin configurations, see <b>ultrasonic.h</b>. See the README for more details.

![image](https://github.com/ChrisLalloMiami/ECE484-Ultrasonic-Sensor/assets/118037135/b6dc38ed-7e3e-481c-8fee-e6439e2a72ea)


<h2>Embedded Analysis</h2>
To interface with the ultrasonic sensor, the embedded C must correctly configure and interface with the appropriate built-in timers and pin interrupts on the Arduino. The Arduino Uno features pin interrupts on pins 2 and 3 (INT0 and INT1). Thus, the HC-SR04's ECHO output is restricted to one of these pins (to avoid a polling solution). Depending on which pins are selected in the configuration file (<b>ultrasonic.h</b>), different registers on the Arduino will be configured. Both configurations are shown and explained below.


```cpp
// Register configurations for ECHO on pin 2
EIMSK |= (1 << INT0); // Enables interrupt on pin 2 (INT0) through the external interrupt mask register (EIMSK)
EICRA |= (1 << ISC00); // Any logical change on INT0 generates an interrupt request

// Register configurations for ECHO on pin 3
EIMSK |= (1 << INT1); // Enables interrupt on pin 3 (INT1) through the external interrupt mask register (EIMSK)
EICRA |= (1 << ISC10); // Any logical change on INT1 generates an interrupt request
```

In addition, a hardware timer must be configured with the desired prescaler to time the response of each echo. In this design, a prescaler of 64 is used. That is, the 16MHz clock is divided by 64, resulting in a 250kHz clock.

```cpp
// Configure Timer1
TCCR1B = (0 << CS12) | (1 << CS11) | (1 << CS10); 
```

After configuring all timers and interrupt pins, an interrupt is attached to the appropriate interrupt pin through the interrupt service routine (ISR).

```cpp
ISR(INTERRUPT_VECT) {
    if (PIN_PORT & (1 << ECHO_PIN)) {
        TCNT1 = 0;
    } else {
        counter = TCNT1;
    }
}
```

Using the ISR with the configurations above, each time a logical change is detected on the ECHO pin, the timer's counter is reset.

<h2>Video Demonstration</h2>
A video demonstration of the project can be found <a href="https://www.youtube.com/shorts/Cq_knt2UaZ4">here</a>.