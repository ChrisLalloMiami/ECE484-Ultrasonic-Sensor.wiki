<div align = "center"><h1>HC-SR04 Ultrasonic Sensor</h1></div>
<div align = "center"><h2>Chris Lallo</h2></div>

<h2>Background</h2>
<p>The HC-SR04 is a common, affordable ultrasonic sensor, useful for low-range distance measurement and object detection. This device (and other ultrasonic sensors like it) waits for a trigger before sending an ultrasonic pulse through its transmitter. If the transmitted wave bounces back into the receiver, the device outputs a signal, denoting a received echo. Due to the simplicity of its operation and its cost-effectiveness (<$4.00), the HC-SR04 is commonly used in DIY embedded systems.</p>

<h2>Overview</h2>
This repository houses a solution for interfacing with the HC-SR04 on an Arduino Uno R3, using an AVR toolchain to compile low-level embedded C and upload it to the Arduino. The example functionality of **main.c**