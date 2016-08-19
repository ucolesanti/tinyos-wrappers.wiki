# Principle
The wrapping is made by providing a glueing code in **tos/chips/cortex/sam/samm0p/wrapper** folder. Here, each component provides one or more tinyos interface and implements it by using Atmel Software Framework (ASF) functions. As an example, SamGpioP.nc component provides GeneralIO interfaces for all pins of the mcu. The implementation makes use of several ASF calls provided by the **port.c** file in **tos/chips/cortex/sam/xdk-asf-version_number/sam0/drivers/port/**. The port.c file is externally compiled by adding an entry in the **samm0p.family** file in **support/make/families** as follows:
```
TOSMAKE_ADDITIONAL_INPUTS+=$(TINYOS_ROOT_DIR_ADDITIONAL)/tos/chips/cortex/sam/xdk-asf-version_number/sam0/drivers/port/port.c
```
The family file is then included in the target file (e.g., samr21xpro.target) which causes the port.c file to be compiled toghether with the nesc code. By importing the corresponding header file **port.h** in the nesc code of the component, it is possible to use the ASF functions.

This very simple idea comes with some drawbacks:
* We completely loose the 3-layer principle of TinyOS (Hpl,Hal,Hil) and the ASF functions are visible to all the modules which is not very nice w.r.t. the component design of TinyOS.
* All the external c files will be compiled even if the relative wrapping component is never used in the TinyOS code which makes the compilation pretty slow if compared to the pure TinyOS one.
* The rom and ram footprint is greater than a pure TinyOS implementation, even if the compiler does a pretty good optimization job.

### Note
In a previous implementation of this wrapping code, I was not using external c files, rather I was creating an Hplxxxxx component for each c file of the ASF that was encapsulating the c code of the ASF. Each HPL component was providing an interface with commands that were having the same name of the c code functions. As an example, the port.c file was encapsulated in an HplSamPortP.nc component which was providing the HplPort.nc interface with the following commands:
```
interface HplPort{
async command void port_pin_set_config(
			const uint8_t gpio_pin,
			const struct port_config *const config);

	async command void port_group_set_config(
			PortGroup *const port,
			const uint32_t mask,
			const struct port_config *const config);

	async command void port_get_config_defaults(
				struct port_config *const config);

	async command asf_bool_t port_pin_get_input_level(
				const uint8_t gpio_pin);

	async command asf_bool_t port_pin_get_output_level(
				const uint8_t gpio_pin);

	async command void port_pin_set_output_level(
				const uint8_t gpio_pin,
				const asf_bool_t level);

	async command void port_pin_toggle_output_level(
				const uint8_t gpio_pin);
}
```
All these commands correspond to ASF c functions, thus by wiring the Hplxxxxx component to other components it was possible to call each ASF-like functions in the latters components. As a result, the TinyOS component based design was kept and the compilation of the code much faster and more efficient. However, this job was pretty tedious (especially re-wiring ASF functions that were called inside each c file) and it was hard to update the wrapping to new ASF versions (that changes once each 2-3 months). This is the reason why I changed the approach with a less efficient but much more flexible implementation (actually, it took me just an hour to align the previous 3.31.0.46 asf version to the new 3.32.0.48).

# Patches
Despite the inclusion of the ASF code is pretty straightforward, some changes need to be performed in some specific files due to declaration conflicts, keywords etc...

### bool conflict
In the Atmel Software Framework, the bool keyword is 32bit wide while in tinyos it is only 8 bits. For this reason, the **compiler.h** file in **tos/chips/cortex/sam/asf-sdk-version_number/sam0/utils** must be patched by commenting the stdbool.h header file that was previously included and by adding the following code:
```
typedef uint32_t asf_bool_t;
#define false     0 
#define true      1
```
this code enables the c files to compile by using the correct types, but requires the renaming of all bool variables to asf_bool_t in all the c files that are used in this port.
The stdbool.h header needs to be commented out also in the **io.h** file that can be found in **tos/chips/cortex/sam/asf-sdk-version_number/sam0/utils/header_files**.

### module keyword
Unfortunately, in some c files of the ASF, the **module** keyword in TinyOS is used for some variables name. These variables need to be renamed to something else (I used asf_module).

### C99 vs C89
The ASF code is written following ANSI C99 while TinyOS, as far as I know, must be written in C89. This is the reason why all the external files are compiled by giving the **-std=c99** argument to the compiler. However, few header files written in C99, have some inlining that are used in the TinyOS wrappers and generate compilation errors. In this case, I need to manually change the code to make it C89 compliant (which typically consists in moving local variables declaration at the beginning of the C function which is not a big deal).
