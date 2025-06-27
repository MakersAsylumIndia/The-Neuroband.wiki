**A day full of roadblocks, but also full of breakthroughs!**

* We also worked on our circuit, and we had to change our code to adapt to the ESP32, as our original code was meant for the Arduino board.
* We worked on perfecting the code for our wristband, but we faced some issues with our heart rate sensor.
* Instead of giving up at this roadblock, we stayed persistent, asking for help from almost every one of the mentors and ensuring that the ESP32 received the correct readings from the pulse sensor. This took a while, since erroneous readings had to be mitigated too.
* Finally, we succeeded and the pulse sensor's readings were being displayed perfectly. 
* We also made sure that the heart rate sensor senses the heart rate even while the vibration motors are pulsing. 

* We also found an issue with the electrical aspect of the project. The board would not be able to supply enough current to run the vibration motors without getting damaged. 
* To fix this problem, we simply used a transistor so we could use the voltage from the pin simply as an amplifier for the vibration motors which were connected to an external 6V battery.
* The addition of diodes in parallel with the vibration motors ensured that there was no damage due to voltage spikes. 