# STM32 Blink

A simple LED blink project for the NUCLEO-F446RE development board, written in C with the STM32 HAL
library.

# Description
Pin PA5, connected to the on-board LED (LD2), is configured as a push-pull GPIO output. The LED is
toggled in the main loop using 'HAL_GPIO_TogglePin()' with a 250 ms delay ('HAL_Delay(250)').

## Hardware
+ NUCLEO-F446RE (STM32F446RET, ARM Cortex-M4)

## Clock configuration
+ HSE is set to Bypass mode: the 8 MHz clock is provided by the on-board ST-LINK (MC0 output), as the
NUCLEO-F446RE has no crystal for HSE.

## Debug interface
+ Serial Wire Debud (SWD) enalbled via the on-board ST-LINK.

## Software / Evironment
+ STM32CubeIDE (with CubeMX configuration, '.ioc' file included)
+ Ubuntu Linux
+ STM32 HAL drivers

## Lessons learned
+ The pin must be configured as push-pull, not open-drain. With open-drain and no external pull-up, 
the LED does not light up.

## Build and flash
1. Open the project in STM32CubeIDE.
2. Build the project.
3. Connect the board over USB and click Run.


  
