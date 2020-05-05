Welcome to the stm8_mcp wiki!

MCP ... that's the Motor Control Project.

# Background and Motivation
Motor controls are a growing application for embedded software development.

# Quick start for software dev setup
Prerequisite: installed STVD, COSMIC compiler ... downloaded software for UM0834 (see below)
unzip  ~/gneidermeier/Desktop/STM8/en.stsw-stm8022.zip
cd um0834/stm8s-discovery_dev/Project
git clone https://github.com/gneidermeier/stm8_mcp.git
In STVD, 'File | Open Workspace' .. browse to './stm8_mcp/STVD/Cosmic/STVD_workspace.stw'


# Hardware
BLDC motor controller [DIY design](https://simple-circuit.com/wp-content/uploads/2018/02/arduino-sensorless-bldc-motor-controller-ir2101.png) 
 - based on MOSFET/IGBT driver IC (IR2104) and fairly standard application of 1/2 H-bridge driver (times 3 phases) employing bootstrap drive of hi-side N-channel FET

Prototyping:
- "breadboard" ... current around 1 Amp motor unloaded.

![The Prototype](images/cover.png)
![3 phase waveform](images/3phase.jpg)

# The PLAN
 - establish base support for timers, ADC, PWM, GPIO on MCU/platform see [MCP](https://github.com/gneidermeier/stm8_mcp). 
 - interim step is to build individual power channel to drive e.g. relay load to establish confidence w/ FET driver
 - hooked up some 1100kV drone BLDC motors and 30AMP ESC to measure PWM f=~6kHz, commutation switching rate from ~60 - 400 hz   (so RPM, right?)
 - transition the "simulator" circuit+s/w to an open-loop BLDC
 - OL BLDC to have 2  manual adjustment pots 
   1) adjusts the DC of a 8Khz PWM
   2) adjusts rate of commutation for the 3 enables on each phase (/SD of IR2104) 
    manual adjustment of 2 pots to get a fixed  initial values of parameters to use at motor startup 

# Installing STM8 tools

https://www.st.com/en/development-tools/stvd-stm8.html#getsoftware-scroll

run 'sttoolset_pack42.exe'

COSMIC download, install, restart machine (to update PATH etc.)

Register to receive COSMIC  license by web and save to e.g :
C:\Program Files (x86)\COSMIC\FSE_Compilers\CXSTM8\License


Create new STVD project for STM8 Discovery board
Select Toolchain 'STM8 Cosmic' and Toolchain root e.g.: 'C:\Program Files (x86)\COSMIC\FSE_Compilers\CXSTM8'

MCU Selection should be 'STM8S105C6'

# Install ST library
Refer to UM0834
https://www.st.com/resource/en/user_manual/cd00252856-developing-and-debugging-your-stm8sdiscovery-application-code-stmicroelectronics.pdf

Download software install for STSW-STM8022
Developing and debugging your STM8S-DISCOVERY application code (UM0834)
https://www.st.com/en/embedded-software/stsw-stm8022.html
'en.stsw-stm8022.zip'

Select File→Open Workspace. Open one of the included project files e.g. 
./Discover/STVD/Cosmic/Discover.stw
./ADC/STVD/Cosmic/ADC.stw
./PWM/STVD/Cosmic/PWM.stw

If you now click Debug→Start Debugging (or the blue "D" in the toolbar) the IDE should program the evaluation board and then enter the debugger in "Break" mode. Press Continue (F5) to start running the program.

There is a project template included. Recommended copy this template for new project:  
...\um0834\stm8s-discovery_dev\Project\Project_template.

Note STM8S Peripheral Driver Library may be needed for some example projects, it is relative to the template project dirctory i.e. 
../Libraries/STM8S_StdPeriph_Driver
