Welcome to the stm8_mcp wiki!

MCP ... that's the Motor Control Project.

# Background and Motivation
Motor controls are a growing application for embedded software development.

# Setup Development Environment
I have installed ST Visual Developer and COSMIC C compiler tools (free licenses, but Windows only). 

Please see User manual [UM0834 Developing STM8S-DISCOVERY](https://www.st.com/resource/en/user_manual/cd00252856-developing-and-debugging-your-stm8sdiscovery-application-code-stmicroelectronics.pdf), particularly Section 2 Installing the development toolchain.

Prerequisite: 
* Download STVD [STVD](https://www.st.com/en/development-tools/stvd-stm8.html)
* Installed STVD 
**  run the downloaded STVD installer 'sttoolset_pack42.exe'
* Download COSMIC [STM8 C Compiler](https://www.cosmicsoftware.com/download_stm8_free.php)
* Install Download COSMIC STM8 C Compiler and restart machine (to update PATH etc.)
* Follow instructions to obtain and install free license for COSMIC STM8 C Compiler
* Follow instructions to  register by web to receive free license for COSMIC STM8 C Compiler 
* Save COSMIC license file to e.g : _C:\Program Files (x86)\COSMIC\FSE_Compilers\CXSTM8\License_
* Download [software for UM0834](https://www.st.com/en/embedded-software/stsw-stm8022.html) (see below)

Setup:
```
unzip  ~/gneidermeier/Desktop/STM8/en.stsw-stm8022.zip
cd um0834/stm8s-discovery_dev/Project
git clone https://github.com/gneidermeier/stm8_mcp.git
```
* Open project in STVD, 'File | Open Workspace' .. browse to './stm8_mcp/STVD/Cosmic/STVD_workspace.stw'
* open _Debug | Start Debugging_ (or the blue "D" in the toolbar) the IDE should program the evaluation board and then enter the debugger in "Break" mode. Press _Continue (F5)_ to start running the program.
* If creating new projects:
** Toolchain selection e.g. 'STM8 Cosmic' and Toolchain root e.g.: 'C:\Program Files (x86)\COSMIC\FSE_Compilers\CXSTM8'
** MCU Selection for STM8 Discovery board should be 'STM8S105C6'

# Hardware
BLDC motor controller [DIY design](https://simple-circuit.com/wp-content/uploads/2018/02/arduino-sensorless-bldc-motor-controller-ir2101.png) 
 - based on MOSFET/IGBT driver IC (IR2104) and fairly standard application of 1/2 H-bridge driver (times 3 phases) employing bootstrap drive of hi-side N-channel FET

![The Prototype](images/cover.png)

Prototyping:
- "breadboard" ... current around 1 Amp motor unloaded.

![3 phase waveform](images/3phase.jpg)

# Usage of STM8 Peripheral Library
Follow instructions above to download and install STM8 Peripheral Library. 
The STM8 Peripheral Library is pretty light and used for convenience or where copied example code may have used it. 

For convenience STM8S Peripheral Driver Library can be relative to the template project directory e.g.  
_../Libraries/STM8S_StdPeriph_Driver_

There are also some example projects included with STM8 Peripheral Library - included project files: 
* ./Discover/STVD/Cosmic/Discover.stw
* ./ADC/STVD/Cosmic/ADC.stw
* ./PWM/STVD/Cosmic/PWM.stw

# The PLAN
 - establish base support for timers, ADC, PWM, GPIO on MCU/platform see [MCP](https://github.com/gneidermeier/stm8_mcp). 
 - interim step is to build individual power channel to drive e.g. relay load to establish confidence w/ FET driver
 - hooked up some 1100kV drone BLDC motors and 30AMP ESC to measure PWM f=~6kHz, commutation switching rate from ~60 - 400 hz   (so RPM, right?)
 - transition the "simulator" circuit+s/w to an open-loop BLDC
 - OL BLDC to have 2  manual adjustment pots 
   1) adjusts the DC of a 8Khz PWM
   2) adjusts rate of commutation for the 3 enables on each phase (/SD of IR2104) 
    manual adjustment of 2 pots to get a fixed  initial values of parameters to use at motor startup 
