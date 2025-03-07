In an L298N Motor Driver Module, the pins are used to control the speed and direction of the connected motors. Here’s how the pins are related:

L298N Motor Driver Pinout Explanation
Power Pins:
VCC – Motor power supply (5V–35V)
GND – Ground
5V – Logic voltage output (if using a supply >7V, the onboard regulator provides 5V)
Control Pins (for Motor A & B):
Each motor has three control pins:

Motor A:
ENA (Enable A) – Controls the speed of Motor A (PWM input)
IN1 – Motor A control (Direction)
IN2 – Motor A control (Direction)
Motor B:
ENB (Enable B) – Controls the speed of Motor B (PWM input)
IN3 – Motor B control (Direction)
IN4 – Motor B control (Direction)
Output Pins (Connected to Motors):
OUT1 – Motor A terminal 1
OUT2 – Motor A terminal 2
OUT3 – Motor B terminal 1
OUT4 – Motor B terminal 2



front right- rear right

front left - rear left



# Connections Overview

| **Component**  | **Pin on L298N**  | **Pin on STM32F446RE**  |
|--------------|------------------|----------------------|
| **L298N (Right Motors)** | | |
| ENA (PWM Speed Control for Front Right)  | Any PWM-capable pin | `PA0 (TIM2_CH1)` |
| IN1  | GPIO Output | `PA1` |
| IN2  | GPIO Output | `PA2` |
| ENB (PWM Speed Control for Rear Right)  | Any PWM-capable pin | `PA3 (TIM2_CH4)` |
| IN3  | GPIO Output | `PA4` |
| IN4  | GPIO Output | `PA5` |
| OUT1, OUT2 | Connected to **Front Right Motor** | - |
| OUT3, OUT4 | Connected to **Rear Right Motor** | - |
| **L298N (Left Motors)** | | |
| ENA (PWM Speed Control for Front Left)  | Any PWM-capable pin | `PA6 (TIM3_CH1)` |
| IN1  | GPIO Output | `PA7` |
| IN2  | GPIO Output | `PB0` |
| ENB (PWM Speed Control for Rear Left)  | Any PWM-capable pin | `PB1 (TIM3_CH4)` |
| IN3  | GPIO Output | `PB2` |
| IN4  | GPIO Output | `PB3` |
| OUT1, OUT2 | Connected to **Front Left Motor** | - |
| OUT3, OUT4 | Connected to **Rear Left Motor** | - |


