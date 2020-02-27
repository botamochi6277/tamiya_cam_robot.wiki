*In Preparation*

CAMROBO has 130-type DC-motor to drive the tracks. Raspberry Pi can control these motors with [H-bridge](https://en.wikipedia.org/wiki/H_bridge) motor drivers and PWM signals from the pi's gpio. 
In this section, you learn about two motor drivers.

Following wirings are examples. You can change wirings of GPIO and yaml files.

## Wiring Example using Cytron Maker Drive

[Cytron Maker Drive](https://www.cytron.io/p-maker-drive-simplifying-h-bridge-motor-driver-for-beginner) is a good choice for beginners. You can drive the motors without microcontrollers with pushing buttons to check wiring. Indicators in this drive show status of output signals for the DC-motors.

![raspi_motor_maker-drive_bb](https://user-images.githubusercontent.com/14128408/75319749-937aac00-58b0-11ea-8559-41958ae29637.png)

| Driver | Other Device           |
|--------|------------------------|
| M1A (IN)  | Raspi-17            |
| M2A (IN)  | Raspi-18            |
| M1B (IN)  | Raspi-27            |
| M2B (IN)  | Raspi-22            |
| M1A (OUT)    | RMotor-YELLOW    |
| M2A (OUT)    | RMotor-BLUE      |
| M1B (OUT)    | LMotor-BLUE      |
| M2B (OUT)    | LMotor-YELLOW    |
| VM     | Alkaline-V+            |
| 5V0    | Raspi-5V               |
| GND    | Raspi-GND, Alkaline-V- |

## Wiring Example using TB6612

[Sparkfun TB6612 module](https://www.sparkfun.com/products/14451) is smaller module to drive DC-motors. You can put this module on breadboards and proto-boards

![raspi_motor_tb6612_bb](https://user-images.githubusercontent.com/14128408/75319772-9f666e00-58b0-11ea-809c-35d1ec701dda.png)


| TB6612 | Other Device           |
|--------|------------------------|
| A_IN1  | Raspi-22               |
| A_IN2  | Raspi-27               |
| A_PWM  | Raspi-17               |
| B_IN1  | Raspi-13               |
| B_IN2  | Raspi-19               |
| B_PWM  | Raspi-26               |
| A01    | RMotor-YELLOW          |
| A02    | RMotor-BLUE            |
| B01    | LMotor-BLUE            |
| B02    | LMotor-YELLOW          |
| VM     | Alkaline-V+            |
| VCC    | Raspi-3V3              |
| STBY   | Raspi-3V3              |
| GND    | Raspi-GND, Alkaline-V- |

## Run

- Maker Driver

```
rosparam load ~/catkin_ws/src/tamiya_cam_robot/yaml/pigpio_phat.yaml
```

- TB6612

```
rosparam load ~/catkin_ws/src/tamiya_cam_robot/yaml/pigpio_tb6612.yaml
```

- Run

```
rosrun tamiya_cam_robot test_run
```