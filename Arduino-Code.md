There are three main files that are part of the Arduino component of the platform:

- pin_layout.h
  * Contains the pin mappings to the MultiMotos and actuators.
- platform.h
   - Contains various constants and variable declarations related to platform motion, including logging flags, PID constants, and various delay constants.
- platform.ino
    - Implements the functions required for platform movement and logging. It is not recommended to modify this file unless you know what you are doing.