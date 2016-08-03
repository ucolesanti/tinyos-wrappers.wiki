#Clock configuration
The clock configuration file for Sam M0+ chips is located in tos/platforms/platform_name/config/conf_clocks.h . Basically the clock system of M0+ architecture is extremely flexible: it is based on 7 clock sources and 9 clock generators.
The clock sources are:
* An 8Mhz internal oscillator (default clock source at power on)
* An external multi-purpose crystall oscillator: can operate with an external clock or with a 0.4..32Mhz crystal
* A 32Khz external crystal oscillator: can operate with an external clock or with a 32768Khz crystal
* An internal 32Khz oscillator
* An ultra-low power 32Khz oscillator which is always on
* A Digital Frequency Locked Loop (DFLL) up to 48Mhz which can operate in closed-loop or open-loop mode
* A Fractional Digital Phase-Locked Loop Controller (FDPLL) up to 96Mhz

Each of these clocks can be plugged in one or more clock generators that feed buses and peripherals (clock generator 0 is used as System Main clock source, clock generator 2 is used as RTC clock source). Clock generators can be freely mapped to any peripheral, giving to the user a complete flexibility and control over the clocking mechanism. 

## OnDemand and RunStandby
Another strength of this clocking mechanism is provided by the **OnDemand** and **RunStandby** options on each clock sources: when the OnDemand option of a clock source is enabled, the clock source is stopped as soon as there are no peripherals asking for it to run. The mechanism is implemented by hardware and requires no action from the user. In addition, if the RunStandby is enabled on the clock source, the clock will continue to run even in standby mode if the peripheral still needs it. The following table taken from the datasheet helps to understand clocks behavior using OnDemand and RunStandby:

| Sleep Mode| OnDemand | RunStandby | Behavior |
|---|---|---|---|
| Idle 0,1,2 | 0 | X | Run |
| Idle 0,1,2 | 1 | X | Run when requested |
| Standby | 0 | 0 | Stop|
| Standby | 0 | 1 | Run |
| Standby | 1 | 0 | Stop |
| Standby | 1 | 1 | Run when requested |

N.B. this table does not apply to the internal ultra-low power 32khz crystal which is always enabled and running.

## Default clock configuration
In this port, the default clock configuration of the SamR21 is the following:
* 8Mhz internal oscillator: enabled, OnDemand and RunStandby enabled
* External oscillator: disabled
* External 32Khz oscillator: disabled
* Internal 32Khz oscillator: enabled, OnDemand and RunStdby enabled
* Ultra-low power 32Khz oscillator: always enabled
* DFLL@48Mhz: enabled, OnDemand enabled, running in USB recovery mode
* FDPLL@96Mhz: disabled

The generic clocks are mapped as follows:
* GCLK0: enabled, takes internal 8Mhz oscillator as input - used as main clock source
* GCLK1: disabled
* GCLK2: enabled, takes internal 32Khz oscillator as input - used as RTC clock source
* GCLK3: enabled, takes internal 8Mhz oscillator as input - used for most peripherals such as Sercom (Spi,Usart,I2C), Port, ExtI
* GCLK4: enabled, takes DFLL@48Mhz as input - used for USB peripheral
* GCLK5-8: disabled