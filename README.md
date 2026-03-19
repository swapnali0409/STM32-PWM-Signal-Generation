# STM32-PWM-Signal-Generation
PWM signal generation using STM32 (LED fading effect)
# STM32 PWM Signal Generation (LED Fading)

## About this project

In this project, I generated a PWM signal using TIM2 of STM32.
The duty cycle is continuously increased and decreased, which creates a fading effect (like LED brightness increasing and decreasing).

---

## How it works

I used Timer 2 (TIM2) in PWM mode.

* PWM signal is generated on Channel 1
* Duty cycle is controlled using:
  __HAL_TIM_SET_COMPARE()

The value is gradually increased and decreased inside a loop:

* Increasing → brightness increases
* Decreasing → brightness decreases

---

## Timer configuration

* Prescaler: 19
* Period: 209
* PWM Mode: PWM1

---

## What I learned

* PWM concept
* Timer configuration in STM32
* Duty cycle control

---

## Tools used

* STM32CubeIDE
* HAL Library

---

## Output

LED brightness smoothly increases and decreases.

---

## Note

This project helped me understand how PWM works practically in embedded systems.
