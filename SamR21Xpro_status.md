#Clock configuration
The clock configuration file for Sam M0+ chips is located in tos/platforms/platform_name/config/conf_clocks.h . Basically the clock system of M0+ architecture is extremely flexible: it is based on 7 clock sources and 8 clock generators.
The clock sources are:
* An 8Mhz internal oscillator (default clock source at power on)
* An external multi-purpose crystall oscillator: can operate with an external clock or with a 0.4..32Mhz crystal
* A 32Khz external crystal oscillator: can operate with an external clock or with a 32768Khz crystal
* An internal 32Khz oscillator
* An ultra-low power 32Khz oscillator which is always on
* A Digital Frequency Locked Loop (DFLL) up to 48Mhz which can operate in closed-loop or open-loop mode
* A Fractional Digital Phase-Locked Loop Controller (FDPLL) up to 96Mhz

Each of these clocks can be plugged in one or more Clock generators that feed buses and peripherals (Clock generator 0 is used as System Main Clock source, clock generator 2 is used as RTC clock source).