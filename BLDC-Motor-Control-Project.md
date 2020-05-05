Welcome to the stm8_mcp wiki!

MCP ... that's the Motor Control Project.

# Background and Motivation
Motor controls are a growing application for embedded software development.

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


Create new STVD project
Select Toolchain 'STM8 Cosmic' and Toolchain root e.g.: 'C:\Program Files (x86)\COSMIC\FSE_Compilers\CXSTM8'

UM0817 has chip part as 'STM8S105C6T6' ... MCU Selection i.e. 'STM8S105C6'

STSW-STM8022
Developing and debugging your STM8S-DISCOVERY application code (UM0834)
https://www.st.com/en/embedded-software/stsw-stm8022.html
'en.stsw-stm8022.zip'

Select File→Open Workspace. Open the file ...\STM8S-Discovery_dev\Project\Discover\STVD\Cosmic\Discover.stw

If you now click Debug→Start Debugging (or the blue "D" in the toolbar) the IDE should program the evaluation board and then enter the debugger in "Break" mode. Press Continue (F5) to start running the program; at this point you should be able to use the touch sensitive key on the board to change the rate at which the green LED flashes.

// 'https://maker.pro/custom/tutorial/getting-started-with-stm8-microcontrollers'
//  optional, paste into sample porject... very simple LED flasher (change to GPIOD):
#include "stm8s.h"
main() {
	GPIOD->DDR = 0xFF;
	while (1) 	{
		GPIOD->ODR = ~GPIOD->ODR;
		simpleDelay(); // for ... i < 40000 .. 
	}	
}


New Project?
Recommend copy i.e. ...\um0834\stm8s-discovery_dev\Project\Project_template
e.g.  leaving work to be done in ...\um0834\stm8s-discovery_dev\Project then the perpiheral \
library is still there relative to paths in template rproject ....
...\um0834\stm8s-discovery_dev\Project\my_new_project 


