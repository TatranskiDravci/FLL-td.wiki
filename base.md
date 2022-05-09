Contains basic functions to control dual-motor robot with a gyroscopic sensor.

# `base` type
The struct type for PID is defined as
```c
typedef struct Base
{
    motor  lmotor, rmotor;
    sensor gyro;
}
base;
```
consisting of left and right motors (`lomtor` and `rmotor` respectively), and a gyroscopic sensor (`gyro`) fields. These are all defined in `src/drivers/`.

## Constructor
The constructor for base is defined as
```c
base baseNew(char lport, char rport, char gyroport);
```
taking three ports in a character format, each corresponding to the designated motor/sensor.

For example, if the robot has its
 - left motor connected port A,
 - right motor connected port D,
 - gyro sensor connected port 1,

the corresponding `base` would be constructed as
```c
base foo;
foo = baseNew('A', 'D', '1');
```