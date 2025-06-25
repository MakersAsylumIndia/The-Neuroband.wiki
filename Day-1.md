Welcome to the The-Neuroband wiki!

**Day 1**

* We got started creating the basic working model of our neuroband.

* First, we assembled our components for the prototype which included the Arduino Uno, the vibration motors, the jumper wires, the flyback diodes, the transistors, the pulse rate monitor and the breadboard which would help us bring them all together. 

* To begin the process, we ran the test code to ensure that the vibration motor was in good working condition when connected to a PWM pin. We kept a flyback diode in parallel with it nad connected it through a transistor to avoid damage of the motor or arduino.

* We then tested the pulse sensor, making sure that the correct value of BPM was being shown on the serial monitor.

* Finally, the motor and pulse monitor were connected appropriately and coded such that the vibration motor would pulse after a threshold BPM was attained.

* After creating this basic prototype, we connected an RGB LED with resistors. If the BPM was below 60, the LED would glow green. If it was above 60 but below 80, it would glow orange, and it would glow red if it exceeded 80 BPM.

* Seperately, we connected an LED screen to test if we could programme certain sentences onto it. 



