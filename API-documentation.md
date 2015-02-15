## Introduction
Here you can find the Smartcar Core API documentation that will allow you to use the Smartcar Core library in order to easily control the Smartcar. You can find the various accessible API components as well as usage examples. If you want to review how these components are used in a common sketch, please refer to the [Example sketches](https://github.com/platisd/smartcar_sensors/wiki/Example-sketches) section. Currently, the library supports the following sensors:
* The the **HC-SR04 & SRF05** ultra sound sensors that measures distance.
* The **SHARP GP2Y0A02** infrared sensor  that measures distance.

You can use as many infra red and ultra sound sensors your development platform allows. They should all be running independently from each other. Moreover, when using the Arduino IDE, the available API components will be color-coded after being typed, which should help you acclimatize yourself and review code faster.

## Contents
* [Dependencies](#dependencies)
* [API Components](#api-components)
    * [Sonar()](#sonar)
        * [void attach(int triggerPin, int echoPin)](#void-begin)
        * [unsigned int getDistance()](#void-goforward)
        * [unsigned int getMedianDistance()](#void-goforwardint-centimeters)
        * [unsigned int getMedianDistance(int iterations)](#void-gobackward)
    * [Sharp_IR()](#void-gobackwardint-centimeters)
        * [void attach(int IR_pin)](#void-stop)
        * [unsigned int getDistance()](#void-turnfrontright)

## Dependencies
In order to start using the Smartcar Sensors library in your Arduino sketch, you have to include the _Smartcar Sensor library. You can achieve that in the _standard C_ way, by using the `#include` statements like this:

    #include <Smartcar_sensors.h>

The above lines are strongly suggested to be written **every** time, if you want to use the Smartcar Sensors library.

## API components
### Sonar()
The constructor of a Sonar instance, representing programmatically an ultra sound sensor that measures distance . You have to _instantiate_ a Sonar in order to be able to control it. You should do this _before_ your `void setup()` function in order for the instance variable to be globally accessible in your sketch and after the include statements.

**Example**

    #include <Smartcar_sensors.h>
    
    Sonar rearSonar;
    
    void setup(){
    /* put your setup code here to run once */
    }
    void loop(){
    /* your main loop code here to run repeatedly */
    }

### void attach(int triggerPin, int echoPin)
Always use this function **first** in the `void setup()` in order to initialize the Sonar and define the pins that it will be connected to, namely the echo pin and the trigger pin. Don't forget that you can attach many sensors as long as they are on different pins.

**Example**
    
    #include <Smartcar_sensors.h>

    Sonar rearSonar;
    const int TRIG_PIN = 38; //sensor's trig pin
    const int ECHO_PIN = 39; //sensor's echo pin
    void setup(){
        rearSonar.attach(TRIG_PIN, ECHO_PIN);
    }

### unsigned int getDistance()
Get the distance measured by the specific ultra sound sensor in centimeters. The maximum distance that the ultra sound sensor can reliably measure in real life conditions is set to 150 centimeters. If a distance is out of range (either too close or too far away) 0 will be returned instead, as an indication of an error.

**Example**

    int rearDistance = rearSonar.getDistance();

### unsigned int getMedianDistance()
Drive the Smartcar forward at the default speed until for the specified distance. When the Smartcar has traveled the specified distance in centimeters, it will stop. The argument should be in centimeters and a positive integer. Keep in mind that the Smartcar will not actually lock the motors, halting the Smartcar immediately, but will merely stop spinning them. This means that the car might drift for a couple centimeters after "stopping".

**Example**

    simeon.goForward(100); //drive 1 meter forward

### unsigned int getMedianDistance(int iterations)
Keep driving the Smartcar backward at the default speed. Driving backward means that all motors are spinning towards the rear of the car, at the same (default in this case) speed.

**Example**

    simeon.goBackward();

### void goBackward(int centimeters)
Drive the Smartcar backward at the default speed until for the specified distance. When the Smartcar has traveled the specified distance in centimeters, it will stop. The argument should be in centimeters and a positive integer. Keep in mind that the Smartcar will not actually lock the motors, halting the Smartcar immediately, but will merely stop spinning them. This means that the car might drift for a couple centimeters after "stopping".

**Example**

    simeon.goBackward(100); //drive 1 meter backward

### void stop()
Stop the car. This is achieved not providing additional spin to the motors. This function does not the completely immobilize the motors, due to hardware limitations. Always keep in mind that the Smartcar will not actually lock the motors, halting the Smartcar immediately, but will merely stop spinning them. This means that the car might drift for a couple centimeters after "stopping". If you want to avoid drifting, try to move towards the opposite direction for a few centimeters.

**Example**

    simeon.stop();

### void turnFrontRight()
The Smartcar will keep performing a fixed-angle, steep turn to the right, while driving towards the front at the default speed. This will be achieved by decreasing the speed of the right side motors and increasing the speed of the left side ones.

**Example**

    simeon.turnFrontRight();

### void turnFrontLeft()
The Smartcar will keep performing a fixed-angle, steep turn to the left, while driving towards the front at the default speed. This will be achieved by decreasing the speed of the left side motors and increasing the speed of the right side ones.

**Example**

    simeon.turnFrontRight();

### void turnBackRight()
The Smartcar will keep performing a fixed-angle, steep turn to the right, while driving towards the back at the default speed. This will be achieved by decreasing the speed of the right side motors and increasing the speed of the left side ones.

**Example**

    simeon.turnFrontRight();

### void turnBackLeft()
The Smartcar will keep performing a fixed-angle, steep turn to the left, while driving towards the back at the default speed. This will be achieved by decreasing the speed of the left side motors and increasing the speed of the right side ones.

**Example**

    simeon.turnFrontRight();

### void rotateClockwise()
The Smartcar will keep rotating clockwise at the default speed. This is achieved by the left side motors spinning towards the front, while the right side ones towards the back.

**Example**

    simeon.rotateClockwise();

### void rotateClockwise(int degrees)
The Smartcar will rotate clockwise at the default speed for the specified degrees. This is achieved by the left side motors spinning towards the front, while the right side ones towards the back, until the on-board gyroscope detects the intended change in orientation. The argument has to be a positive integer between 1 and 359.

**Example**

    simeon.rotateClockwise(90);

### void rotateCounterClockwise()
The Smartcar will keep rotating counter-clockwise at the default speed. This is achieved by the right side motors spinning towards the front, while the left side ones towards the back.

**Example**

    simeon.rotateCounterClockwise();

### void rotateCounterClockwise(int degrees)
The Smartcar will rotate counter-clockwise at the default speed for the specified degrees. This is achieved by the right side motors spinning towards the front, while the left side ones towards the back, until the on-board gyroscope detects the intended change in orientation. The argument has to be a positive integer between 1 and 359.

**Example**

    simeon.rotateCounterClockwise(90);

### void setLeftMotorsDirection(int direction)
Specify the direction of left-side motors. If motors are already moving at a specific speed, then only the direction changes. The motors can also be set to stop moving, which is the equivalent of setting their speed to 0. The initial state of the motors is set to `RELEASE`. The suggested arguments are
* `FORWARD` to set the spinning direction, of the said motors, towards the front end of the car
* `BACKWARD` to set the spinning direction, of the said motors, towards the rear end of the car
* `RELEASE` to stop the spinning of the said motors (setting direction to `RELEASE` on both sides is equivalent to `stop()`)

**Example**

    simeon.setLeftMotorsDirection(FORWARD);

    simeon.setLeftMotorsDirection(BACKWARD);

    simeon.setLeftMotorsDirection(RELEASE);

### void setRightMotorsDirection(int direction)
Specify the direction of right-side motors. If motors are already moving at a specific speed, then only the direction changes. The motors can also be set to stop moving, which is the equivalent of setting their speed to 0. The initial state of the motors is set to `RELEASE`. The suggested arguments are
* `FORWARD` to set the spinning direction, of the said motors, towards the front end of the car
* `BACKWARD` to set the spinning direction, of the said motors, towards the rear end of the car
* `RELEASE` to stop the spinning of the said motors (setting direction to `RELEASE` on both sides is equivalent to `stop()`)

**Example**

    simeon.setRightMotorsDirection(FORWARD);

    simeon.setRightMotorsDirection(BACKWARD);

    simeon.setRightMotorsDirection(RELEASE);

### void setLeftMotorsSpeed(int speed)
Specify the speed of the left-side motors. If the direction of the motors is already set, then the car will move towards the set direction. If the direction of the motors is set to `RELEASE` then setting the speed will not force the car to move, until a direction has been specified. Setting the speed to 0 has a similar result to setting the motors direction to `RELEASE`. The argument should be a positive integer from 0 to 255.

**Example**

    simeon.setLeftMotorsSpeed(0);
    simeon.setLeftMotorsSpeed(150);
    simeon.setLeftMotorsSpeed(255);

### void setRightMotorsSpeed (int speed)
Specify the speed of the right-side motors. If the direction of the motors is already set, then the car will move towards the set direction. If the direction of the motors is set to `RELEASE` then setting the speed will not force the car to move, until a direction has been specified. Setting the speed to 0 has a similar result to setting the motors direction to `RELEASE`. The argument should be a positive integer from 0 to 255.

**Example**

    simeon.setRightMotorsSpeed(0);
    simeon.setRightMotorsSpeed(150);
    simeon.setRightMotorsSpeed(255);

### void setAutomationMotorSpeed (int automationSpeed)
Set the motor speed during the automated tasks of travelling forward or backward at user-specified distances. Keep in mind that this will only apply to the functions `goForward(int centimeters)` and `goBackward(int centimeters)`. The travelling speed of `goForward()` and `goBackward()` is not affected. You might need this function in order to avoid drift at high speeds and thus increase movement accuracy during automated tasks. Drift occurs due to the fact that dynamic breaking of the car is not possible because of hardware limitations. Additionally, when battery is running low then the default automation motor speed might not be enough, so you will need either to replace the battery or increase the speed. If you do not set this manually, **default value is: 85**.

**Example**

    simeon.setAutomationMotorSpeed(100);
    simeon.goForward(60);

### void setAutomationRotationSpeed (int rotationSpeed)
Set the rotation speed during the automated tasks of rotating clockwise or counter clockwise at user-specified degrees. Keep in mind that this will only apply to the functions `rotateClockwise(int degrees)` and `rotateCounterClockwise(int degrees)`. The rotation speed of `rotateClockwise()` and `rotateClockwise()` is not affected. You might need this function in order to avoid drift at high speeds and thus increase movement accuracy during automated tasks. Drift occurs due to the fact that dynamic breaking of the car is not possible because of hardware limitations. Additionally, when battery is running low then the default automation rotation speed might not be enough, so you will need either to replace the battery or increase the speed. If you do not set this manually, **default value is: 85**.

**Example**

    simeon.setAutomationRotationSpeed(70);
    simeon.rotateClockwise(120);