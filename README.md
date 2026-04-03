# STM32 System Reset

A learning project to understand and implement system reset functionality on STM32 microcontrollers.

## Overview

This project demonstrates how to properly reset an STM32F407 microcontroller. It covers various reset methods and techniques used in embedded systems development.


## Project Structure

- **Core/** - Main application code
  - `main.c` - Entry point and reset logic

## Building

This project uses CMake with ARM GCC compiler:

```bash
mkdir build
cd build
cmake -G "Ninja Multi-Config" ..
cmake --build . --config Debug
```

## Key Code

```c
HAL_NVIC_SystemReset();
```

This function triggers an immediate system reset through the NVIC (Nested Vectored Interrupt Controller).

## How It Works

- Button (PA0) is read in the main loop
- When pressed, LEDs toggle
- System reset is called immediately after
- Microcontroller restarts from the beginning

## License
This project is licensed under the MIT License. See the LICENSE file for details.