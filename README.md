# Distance-controlled LED brightness on Raspberry Pi

SIT210 Task 7.3D · Python · RPi.GPIO · Pulse-width modulation

[View the Python implementation](code.py)

An ultrasonic sensor measures the time between a trigger pulse and the returning echo. The program converts that round-trip time into distance and uses it to vary the duty cycle of a 100 Hz PWM signal.

## What to observe

Move an object towards the sensor and compare the printed distance with LED brightness. The duty cycle rises as the distance falls within the active range. A useful reliability test is to simulate a missing echo and check how long the measurement loop waits.
