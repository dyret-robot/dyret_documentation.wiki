To compile and program the arduino for the dyret_actuatorboard:

* Download and install Arduino from their website
* Navigate to the library folder (probably ~/Arduino/libraries) and run: "rosrun rosserial_arduino make_libraries.py ."
* Open the .ino file, select arduino mega board (ATmega1280 or ATmega2560) and the correct port.
* Connect the USB port for the arduino, but do not power the robot.
* Hit compile and upload from the Arduino IDE.