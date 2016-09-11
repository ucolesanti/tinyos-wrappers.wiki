Welcome to the tinyos-wrappers wiki!

# Introduction
The purpose of tinyos-wrappers is to provide TinyOS on top of other existing frameworks. This is done by implementing a set of wrapper modules in TinyOS that rely on the API of the underlying framework. The API of the underlying framwork is compiled externally as C code, thus, only the wrappers are in nesC. This implies that the 3 layers architecture of TinyOS is no longer used. The rationale behind tinyos-wrappers is to take advantage of the existing libraries (radio stack, timer management, shared resources management, etc...) and of the simple low-power design but, at the same time, to provide updated low-level code that is maintained by a larger community than the TinyOS one (which is very small actually... ;( ).

# Current status
Currently supported frameworks:
* Atmel - Atmel Software Framework (version 3.32.0.48) - checkout how the wrapping works [here](AsfPort).
* STMicroelectronics - Stm32CubeL4 (version 1.5.0) - checkout how the wrapping works [here](Stm32L4Port).

Currently supported platforms:
* Atmel Xplained Pro: SamD20, SamD21, SamR21, SamW25 - check the current port status [here](SamD20D21R21Xpro_status)
* STMicroelectronics Discovery boards: 32L476 Discovery - check the current port status [here](NucleoDisco476_status)
* STMicroelectronics Discovery boards: NUCLEO-L476RG - check the current port status [here](NucleoDisco476_status)


