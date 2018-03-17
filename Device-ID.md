Enum represents connected device:

| Byte | Device | Notes |
| --- | --- | --- |
| 0x00 | DUMMY | Empty port with default settings | 
| 0x01 | MOTOR_S | Small motor (Overload current depends on motor size) |
| 0x02 | MOTOR_M | Medium motor |
| 0x03 | MOTOR_L | Large motor |
| 0x10 | SERVO | Servomotor |
| 0x20 | BUTTON | [Pushbutton](#button-0x20) |
| 0x28 | ENCODER | Encoder |
| 0x30 | ULTRASONIC | [Ultrasonic range sensor](#ultrasonic-0x30) |
| 0x40 | LIGHT | Light brick |
| ... | | |
| 0xC0 | INTERNAL | Value to split devices (internal and external) |
| 0xC1 | LED | [RGB LED](#led-0xc1) on box top |
| 0xC2 | GYRO | Internal gyroscope/accelerometer |
| 0xC3 | BUZZ | Internal buzzer |
| 0xC4 | BATT | [Battery](#battery-0xc4) |
| 0xFE | KEEP | Code for [Port Settings](Port-settings) indicating "Keep previous setting" |

***

## Motor (any)

## Servomotor

| Command | Bytes | Description |
| --- | --- | --- |
| GET | 1 |  |
| SET | 1 |  | 

## Button (0x20)

| Command | Bytes | Description |
| --- | --- | --- |
| GET | 1 | Return 1 if buttom pressed |
| SET | 1 | 1 = Enable notifications on press/release |

## Ultrasonic (0x30)

Note: _Only one ultrasonic sensor supported in current version._

| Command | Bytes | Description |
| --- | --- | --- |
| GET | 1 | Return range value in steps (2-100). One step equal ~2mm |
| SET | 1 | 1 = Enable measurement |

## LED (0xC1)

| Command | Bytes | Description |
| --- | --- | --- |
| SET | 2 | RGB565 code |
| SET | 0 | stop color indication |

## Gyro (0xC2)

| Command | Bytes | Description |
| --- | --- | --- |
| GET | 3 | Accelerometer values (X,Y,Z) |


## Battery (0xC4)

User can calibrate battery ADC to get correct fuel gauge.

| Command | Bytes | Description |
| --- | --- | --- |
| GET | 2 | ADC value |
| SET | 2 | Linear coefficient for level calculation |

### Battery notification

One byte with flags:

| 00000 | Charging | Charged | Low |
| --- | --- | --- | --- |
