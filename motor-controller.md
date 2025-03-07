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

# Updated Pin Configuration for STM32F446RE & L298N

| **Component**  | **Pin on L298N**  | **New Pin on STM32F446RE** |
|--------------|------------------|----------------------|
| **L298N (Right Motors)** | | |
| ENA (PWM Speed Control for Front Right)  | Any PWM-capable pin | **PA0 (TIM2_CH1)** |
| IN1  | GPIO Output | **PA4** (Moved from PA1) |
| IN2  | GPIO Output | **PA5** (Moved from PA2) |
| ENB (PWM Speed Control for Rear Right)  | Any PWM-capable pin | **PA6 (TIM3_CH1)** |
| IN3  | GPIO Output | **PA7** (Moved from PA4) |
| IN4  | GPIO Output | **PB0** (Moved from PA5) |
| **L298N (Left Motors)** | | |
| ENA (PWM Speed Control for Front Left)  | Any PWM-capable pin | **PB1 (TIM3_CH4)** |
| IN1  | GPIO Output | **PB2** (Moved from PA7) |
| IN2  | GPIO Output | **PB3** (Moved from PB0) |
| ENB (PWM Speed Control for Rear Left)  | Any PWM-capable pin | **PB4 (TIM3_CH2)** |
| IN3  | GPIO Output | **PB5** (Moved from PB2) |
| IN4  | GPIO Output | **PB6** (Moved from PB3) |
| **USART2 (Serial Communication)** | | |
| TX  | **PA2** |
| RX  | **PA3** |


