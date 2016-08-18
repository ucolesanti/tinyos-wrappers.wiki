# Updated port status:
|Functionality| D20Xpro | D21Xpro | R21Xpro | Notes |
|---|---|---|---|---|
| McuSleep | yes | yes | yes | Errata avoids the platforms to reach their full sleep state (which sould be around 2uA). The measured sleep current is approx. 80uA. |
| GeneralIO | yes | yes | yes ||
| GpioInterrupt | yes | yes | yes ||
| BusyWait (TMicro, uint16_t) | yes | yes | yes | Uses the Systick timer. |
| Counter (T32khz, uint32_t) | yes | yes | yes |Uses RTC (active in sleep mode), the component is reserved for Counter(TMilli) implementation.|
| Alarm (T32khz, uint32_t) | yes | yes | yes | Uses RTC (active in sleep mode), the component is reserved for Alarm (TMilli) implementation. |
| Counter (TMilli, uint32_t) | yes | yes | yes | The component is reserved for Timer(TMilli). |
| Alarm (TMilli, uint32_t) | yes | yes | yes | The component is reserved for Timer(TMilli). |
| Timer (TMilli) | yes | yes | yes ||
| LocalTime (TMilli) | yes | yes | yes ||
| Alarm (T32khz, uint32_t) | yes  | yes  | yes | This is an alternative implementation for Alarm(T32khz,uint32_t) which actually operates at 31khz and is based on the system main clock (assuming 8mhz). When the alarm is enabled, the MCU does not go to sleep. This component is reserved for RadioAlarm component on SamR21 and on SamD20/D21 when using reb233xpro. |
| UartByte| yes | yes | yes ||
| UartStream | partial | partial | partial | Transmit not tested, interrupt not implemented.|
| SpiByte | yes | yes | yes ||
| FastSpiByte| yes | yes | yes ||
| SpiPacket| yes | yes | yes ||
| I2CPacket| no | no | no | The port will be made soon. |
| USB (CDC) | N/A | no | partial | Still under test, sleep not supported. Disabled by default. |
| SerialActiveMessage | yes | yes | yes ||
| Printf | yes | yes | yes ||
| ActiveMessage (RfxLink) | yes | yes | yes | For D20 and D21 the reb233xpro sensorboard is required. Still need more debug, LowPowerListening in particular. |
| TimeSync | no | no | no | Planned. |


# Clock configuration
The clock configuration file for Sam M0+ chips is located in tos/platforms/platform_name/config/conf_clocks.h . Basically the clock system of M0+ architecture is extremely flexible: it is based on 7 clock sources and 9 clock generators.
The clock sources are:
* An 8Mhz internal oscillator (default clock source at power on)
* An external multi-purpose crystall oscillator: can operate with an external clock or with a 0.4..32Mhz crystal
* A 32Khz external crystal oscillator: can operate with an external clock or with a 32768hz crystal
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
The conf_clock.h file of the SamD20/D21/R21 Xplained Pro platform is configured as follows:
* 8Mhz internal oscillator: enabled, OnDemand and RunStandby enabled
* External oscillator: disabled
* External 32Khz oscillator: disabled
* Internal 32Khz oscillator: enabled, OnDemand and RunStdby enabled
* Ultra-low power 32Khz oscillator: always enabled
* DFLL@48Mhz: enabled, OnDemand enabled, running in USB recovery mode (for R21 only, disabled for D20 and D21)
* FDPLL@96Mhz: disabled

The generic clocks are mapped as follows:
* GCLK0: enabled, takes internal 8Mhz oscillator as input - used as main clock source
* GCLK1: disabled
* GCLK2: enabled, takes internal 32Khz oscillator as input - used as RTC clock source
* GCLK3: enabled, takes internal 8Mhz oscillator as input - used for most peripherals such as Sercom (Spi,Usart,I2C), Port, ExtI
* GCLK4: enabled, takes DFLL@48Mhz as input - used for USB peripheral (for R21 onlu, disabled for D20 and D21)
* GCLK5-8: disabled

## Increasing clock up to 48Mhz
The Main System clock can be clocked by the DPLL running up to 48Mhz. All you need to do is to modify the conf_clocks.h file as follows:

1. In the System clock bus configuration increase wait states to 2:
`#  define CONF_CLOCK_FLASH_WAIT_STATES            2`

2. In the System clock source DFLL configuration change Loop Mode to Open:
`#  define CONF_CLOCK_DFLL_LOOP_MODE               SYSTEM_CLOCK_DFLL_LOOP_MODE_OPEN`

3. In the Configure GCLK generator 0 (Main Clock), update the clock source to DFLL:
`#  define CONF_CLOCK_GCLK_0_CLOCK_SOURCE          SYSTEM_CLOCK_SOURCE_DFLL`

4. In the Configure GCLK generator 4 disable the generic clock:
`#  define CONF_CLOCK_GCLK_4_ENABLE                false`

These settings will increase the system clock to 48Mhz, but will disable the Usb peripheral on SamR21 platform (which can be re-enabled using the DPLL and an external 32khz crystal, click [here](USB_clock) to check how)

# Serial Configuration
The SamD20/D21 and R21 provide up to 6 serial peripherals named **SERCOM**. Each one can be configured to act as an SPI, USART or I2C interface and can be mapped on different port pins based on Port function multiplexing (check table 5-1 "PORT Function Multiplexing" on the SamR21 datasheet for multiplexer configuration and port mapping based on the chip model). In addition, the SPI, I2C and Usart have signals that are routed to the Sercom pads through an additional multiplexer which allows to switch the serial signals (e.g. CLK,MISO,MOSI) between Sercom pads.

In **tos/platforms/platform_name/config/conf_sercom.h** you can edit sercom configuration by selecting the sercom speed, the generic clock generator that it uses (by default they all use GCLK3 which is clocked by the internal 8Mhz oscillator), the multiplexer configuration and the pins to which it maps the serial functionality. 

## Spi Configuration Example (on SamR21 Xplained Pro)
As an example, SERCOM4 configuration, which acts as an SPI interface and is internally connected to the RF233 transceiver on the SamR21, is configured in conf_sercom.h as follows:

```
#define SERCOM4_SPEED 4000000UL
#define SERCOM4_GENERATOR GCLK_GENERATOR_3
#define SERCOM4_MUX RF_SPI_SERCOM_MUX_SETTING
#define SERCOM4_PAD0 RF_SPI_SERCOM_PINMUX_PAD0
#define SERCOM4_PAD1 PINMUX_UNUSED
#define SERCOM4_PAD2 RF_SPI_SERCOM_PINMUX_PAD2
#define SERCOM4_PAD3 RF_SPI_SERCOM_PINMUX_PAD3
```

Thus, the SPI is configured to run at 4Mhz taking the clock from GCLK3. In the third line, RF_SPI_SERCOM_MUX_SETTING is  defined in the platform file **/tos/chips/cortex/sam/xdk-asf-3.32.0/boards/samr21_xplained_pro.h** as follows:

```
#define RF_SPI_SERCOM_MUX_SETTING  SPI_SIGNAL_MUX_SETTING_E
```
This value sets the internal multiplexer to route MISO on Pad0, MOSI on Pad2, SCK on Pad3 and SlaveSelect on Pad1. 

Lines 4-7 set the Sercom to map Pad0 (MISO) on Port PC19 with Port Function multiplexing F, do not use Pad1 (we are not using the SlaveSelect functionality), map Pad2 (MOSI) on Port PB30 with Port Function multiplexing F, finally it maps Pad3 (CLK) on Port PC18 with Port Function multiplexing F (again, check table 5-1 "PORT Function Multiplexing" on the SamR21 datasheet for multiplexer configuration and port mapping based on the chip model). Please note that RF_SPI_SERCOM_PINMUX_PADx are defined in the platform file **/tos/chips/cortex/sam/xdk-asf-3.32.0/boards/samr21_xplained_pro.h** as follows:
```
#define RF_SPI_SERCOM_PINMUX_PAD0  PINMUX_PC19F_SERCOM4_PAD0
#define RF_SPI_SERCOM_PINMUX_PAD2  PINMUX_PB30F_SERCOM4_PAD2
#define RF_SPI_SERCOM_PINMUX_PAD3  PINMUX_PC18F_SERCOM4_PAD3
```

## Usart Configuration Example (on SamR21 Xplained Pro)
The PlatformSerial configuration (for SerialActiveMessage) on the R21 uses SERCOM0 which is connected to the debugger chip (EDBG) which in turn provides a Virtual Com Port (VCP) over the debugger USB port. The SERCOM0 configuration in conf_sercom.h can be found below:
```
#define SERCOM0_SPEED 115200UL
#define SERCOM0_GENERATOR GCLK_GENERATOR_3
#define SERCOM0_MUX EDBG_CDC_SERCOM_MUX_SETTING
#define SERCOM0_PAD0 EDBG_CDC_SERCOM_PINMUX_PAD0
#define SERCOM0_PAD1 EDBG_CDC_SERCOM_PINMUX_PAD1
#define SERCOM0_PAD2 EDBG_CDC_SERCOM_PINMUX_PAD2
#define SERCOM0_PAD3 EDBG_CDC_SERCOM_PINMUX_PAD3
```
Again, the first two lines set the interface speed to 115200kbps and clock generator 3 as the peripheral clock. In line 3, EDBG_CDC_SERCOM_MUX_SETTING is defined in the platform file **/tos/chips/cortex/sam/xdk-asf-3.32.0/boards/samr21_xplained_pro.h** as follows:
```
#define EDBG_CDC_SERCOM_MUX_SETTING  USART_RX_1_TX_0_XCK_1
```
This value sets the internal multiplexer to route TX on Pad0, and RX on Pad1. Finally, lines 4-7 map Pad0 (TX) on Port PA04 with Port Function multiplexing D and  Pad1 (RX) on Port PA05 with Port Function multiplexing D. Pad 3 and Pad 4 are left unused. As for the SPI, EDBG_CDC_SERCOM_PINMUX_PADx are defined in the platform file **/tos/chips/cortex/sam/xdk-asf-3.32.0/boards/samr21_xplained_pro.h** as follows:
```
#define EDBG_CDC_SERCOM_PINMUX_PAD0  PINMUX_PA04D_SERCOM0_PAD0
#define EDBG_CDC_SERCOM_PINMUX_PAD1  PINMUX_PA05D_SERCOM0_PAD1
#define EDBG_CDC_SERCOM_PINMUX_PAD2  PINMUX_UNUSED
#define EDBG_CDC_SERCOM_PINMUX_PAD3  PINMUX_UNUSED
```
