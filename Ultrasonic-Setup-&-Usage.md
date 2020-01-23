**Setting up the Ultrasonic Sensor:**

_Wiring_

* Bottom Most Small Pin Hole [Furthest From Square Hole] (sensor) to Bottom Most Analog In (roboRIO) 
* 2nd to Bottom Small Pin Hole (sensor) to Middle Analog In (roboRio)
* 4th to Bottom Small Pin Hole (sensor) to DIO (roboRio)
* 5th to Bottom Small Pin Hole (sensor) to Top Analog In (roboRio)

**Programming With the Ultrasonic Sensor**

Creates a ping-response Ultrasonic object on DIO 1 and 2:

`Ultrasonic ultrasonic = new Ultrasonic(1, 2);`


Starts the ultrasonic sensor running in automatic mode:

`ultrasonic.setAutomaticMode(true);`


Example of Ultrasonic Detection Code:

`public void autonomousPeriodic() {`

    if(ultrasonic.GetRangeInches() > 12) {

        drive.tankDrive(.5, .5);

    }

    else {

        drive.tankDrive(0, 0);

    }

`}`