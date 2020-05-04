Welcome to the stm8_mcp wiki!

MCP ... that's the Motor Control Project.

# Background and Motivation

A client requests a quote for firmware to control an [exhaust gas recirculation (EGR) valve](https://x-engineer.org/automotive-engineering/internal-combustion-engines/ice-components-systems/exhaust-gas-recirculation-egr-complete-guide-components/). The device is basically a butterfly valve controlled by a brushless DC (BLDC) or stepper motor. Client also desires recommendation for MCU platform suitable for cost-sensitive embedded automotive application.  

# Customer-provided specs, requirements, constraints:
* response time
* steady-state error
* overshoot control
* no bus interfacing - 1 I/P and 1 O/P - drive and status communicated from host to firmware and to host are PWM encoded.
* MCU control loop 1mS

# Internal requirements/constraints
* MCU performance requirement relatively low as the MCU is dedicated almost completely to the motor control loop
* need hardware platform (i.e. the BLDC drive circuitry) - we actually have a Motoroloa/Freescale 24V BLDC/PMSM eval kit. However, the MCU (*9S08 series) appears to be bricked.
* DIY designs are to be found but deemed unsuitable due to lab time and comfort-level/skill required to build the h/w (potentially, over a dozen discrete ICs to assemble)
* eval boards don't always work like magic out of the box, and sometimes their suitability or other requirements are problematic to determine and surprising amount of uncertainty to justify the cost. However, a lot of the problem w/ prototyping discrete ICs these days is that SMDs aren't so easy to build in the lab on breadboards! Mostly for this reason, the eval board path is chosen vs. discrete components. 

# MCU Platform discovery

## MCP on SAME54 (ARM) (2/5/2020 - 2/21/2020)

- purchased TI DRV8813 Eval. The DRV8813 provides the 3 x 1/2-bridge and FET drivers, simpler than building a circuit out of the discrete ICs? Was able to drive the 24V BLDC motor from the Moto kit running the pre-installed software on the application MCU (TMS430) resident on the DRV8813EVAL. TI does NOT provide source of their MC software. Thus begins the string of disappointments w/ the DRV8813EVAL.
- turns out that the TMS430 MCU on the DRV8813EVAL is AFAIK not "readily" programmable - to the un-initiated, the documentation of the process is not sufficient, requires a  complicated procedure of connecting TI SimpleLink eval board as debug bridge. 
- was doing eval on SAMe54-Xplained-Pro board to bring up CAN bus and had some peripheral support worked out. Since the algorithm should be as equally at home on 32-bit ARM or 8-bit MCU, then SAM should be a suitable platform.
- TI DRV8813 Eval modified for external MCU interfacing (as advertised - remove 9 0-ohm SMD resistors), connected to SAMe54 board, and attempt to drive 3 output channels. SAMe54 was destroyed (cause: applied 24V power to motor and DRV8813Eval while MCU runnning?).
- roughly 2 weeks expended on SAMe54+DRV8813 platform.

## MCP on STM8 (+ DRV 8813?)  2/24/2020
- STM8: experience (GN, from previous projects) and availability (2 STM8 Discovery boards available from my junk-box) and suitability (multiple channels of PWM/Timers, ADC)
- the SAMe54 had been challenging to the newbie - complexity (1000 page data sheet) and also uncertainty whether to use Atmel START and Studio, Microchip MPLAB-X (with MPLAB Harmony?) and in either IDE, option to program "register-direct" (no HAL).
- the STM8 tools are spartan, but available, and all working in my computer environment w/ only a few hours effort and within a day able to demo some peripheral function of the device - decision to adopt STM8 and abandon SAMe54-XP.
- a couple weeks time to knock together a basic framework with peripheral support of PWM, Timers, ADC on the STM8/Discovery and build the "motor simulator" (LEDs).
- intent to further utilize DRV8813EVAL as the power section. However, preliminary attempt to drive output channels unsuccessful, no activity from the device, so it may have been damaged. 
- decision to go with discrete devices FETs etc. after all, and follow suitable DIY design (over a dozen discrete ICs to assemble, so drawback is lab time and skill needed to build the h/w). However upside is w/ adequate EE/tech skillset, working with transistor drivers should not be too difficult (hard to probe the insides of a VLSI chip!)

## Working with hardware (3-16 ...
BLDC motor controller [DIY design](https://simple-circuit.com/wp-content/uploads/2018/02/arduino-sensorless-bldc-motor-controller-ir2101.png) 
 - based on MOSFET/IGBT driver IC (IR2104) and fairly standard application of 1/2 H-bridge driver (times 3 phases) employing bootstrap drive of hi-side N-channel FET

Prototyping:
- MCP proto s/w on STM8 - drives PWM with e.g. 8kHz controllable by slide-pot
- attempt to breadboard a single channel of 1/2H-b driver w/ IR2104 (1/3 of BLDC): 
    https://www.instructables.com/id/DC-Motor-Driver-Using-Power-Mosfets-PWM-Controlled/
- EE newb u r judging by burnt smell from your desk?? need to start w/ some simple experiment - LED driver, NPN transistor switch, then RC charge ckt.
  In the course of this, learning NOT to omit connecting STM8 ground to "power-section" negative rail (bench p/s)
- 3/18: 1/2 H-b driver works (PWM 12v inc. bulb!)
- 3/19: another 1/2 H-b driver ... drive a LED (note connect 1/2Hb output to LED cathod thru R (a lo-side driver)
- 3/20: 3rd 1/2Hb working on brdbd (should have bought a new BB) ... try lo-side only (bottom FET)  drive LED (works, but looks like a RC circuit charge ... hmmm). Another test is check output voltage on LO and Vcc/Gnd on LI
        2nd STM8-d seems PA3 and PD3 are NG ... these are TIM2 PWM channels
- 3/23,4,5: setting up offsite lab and 2 replacement STM8d arrive 3-23. 
- 3/25: enable lines need to be brought over to /SD inputs of IR2104 and show on scpe the separate phases.
        start bulding up another breadboard . P  
- 3/26: whats up w/ PE1 & PE2 outputs ?? ... builtup 1 leg of 3 -phase w/ new breadboard
- 3/27: build leg2 & 3 on new breadboard. how I lose 1 IR2104 grrr 
        each IR2104 /SD pin(s) are driven by "Commutation" output and can show this on the scope.
        Those "phase-enables" eventually to be timed by the b-emf input. For now, are ctrld by a pot. 
        Doesn't need 3 separate PWM timers channels AFAIK if just pulling /SD low is adequate to turn the phase off.
- 3/30: add UART2 .
- 3/31: write an itoa() and finally get back to work on multi-channel ADC scan
- 4/1:  wiring/resistors for b-EMF and virtual neutral network
- 4/2:  ref. project used both LM339 and comparator function of Arduino. Timing of AINput b-emF. 
        With multi-channel ADC scan working (trigger on 5mS) look at if AIN need to sync w/ PWM for b-EMF z.c. detect.
        Moved the IR2101 enables to C5, C7, and G1 on ST8-d CN2 pin 6,8,12 so 3 leads can go in one connector shell ;)
        Also this is to expose PC2 which is TIM1 CH2 output. 
- 4/3:  I screwed up , should have bought IR2101pbf instead of IR2104  
        (IR2101 are independent high and low side referenced output channels.)
        So you would PWM the gate of alternately hi or lo side but each FET should be fully off when the other is active.
- 4/6: first time connect tail-motor ... click and whistle but no spin (it was probably a bad motor)
       Also there is a problem w/ "4/3 software" (comm. pot turn too far and resets micro?)
       To try 10000kV motor ... 
- 4/7: ckt turns the kv11000 motor if I dial the commutation in on the pot. Checkin update code.
       Check out the kv11000 motor on the actual heli ESC, on scope. Hold scope ground to batter (-). Need better conn.
- 4/8: analyze Heli ESC. , scope screen shots.
       Try to get switch rate to range of 200-800 Hz .... blew a couple caps!  
       Worked out getting a switch rate in more useful range of ~55Hz to ~900 Hz 
- 4/9: review comm. sequence, PWM rate should be at least 10x intended highest RPM 
       Finally understand motor pole-slot (thanks to Calculator!)
       Finally understand back-emf/current/voltage relationship ... zero-cross line MPS diagram had confused me - line
        of b-emf showing 30degree offset of b-emf w/ reference to Hall Eff. signal which would be coincident w/ FET turn-on/turn-off
       Definately worth looking at:
         http://fab.cba.mit.edu/classes/865.18/motion/brushless/index.html
       ... and finally ... un-F my output routine?
- 4/10: funky probes?
        start rebuilding ckt on another BB.
- 4/13: iD10t error ... motor appear to be turning way better but blew out 10uF doing "speed/comm" adjust. 
        too small (15v?) probably should be using the 50v cap.
        Seems to have taken out the output pins of another STM8-d
- 4/14: finish wiring up another BB ckt ... waveforms look good. Took pics.
        Reconnect the "old" BB (the one where the caps blew) and it appears working coorectly.
- 4/15: cleaning up funky 8-bit math. change over from 8Khz to 16kHz is easy now that I cleaned up a bit.
        11000kV motor test ... get hot (too much voltage? this was from a heli 1S battery powered)
        Got brave and spun up the "big" (1100kV) ... no smoke!
- 4/20: get some scope traces of DIY ESC ... commutation is questionable but is it able to run up to xRPM OL.
        Comparing to the "competitive analysis" and also revisiting Tosh. 120 Sq. Wv. Comm. ... 
        Seems my OL result does not match the OTS ESC.
        No tach ... the fastest speed of DIY ESC OL before losing "sync", seems to be (by analysis of scope trace) 
         the startup speed of the OTS!
- 4/22: probably needs rampup, I think my waveforms are phased correctly out of sync w/ motor results in motor 
        actually turning too slow and heats up. 
- 4/23: refactoring, rework CPU clock to 8Mhz and execute BLDC_step() from Timer1 which at least working as good as it did before.
- 4/24: found a range of commutation time/rate for OL to try rampup. S/W needs a state emum. Inputs on PB are funky?
- 4/27: getting another button on PORTE.  +/- to set speed  (OL only for now). Rampup algorithm. stop switch.
- 4/28: tuning the ramp, ramp current, RPM up to match OTS ESC idle
- 4/29: Motors Research
- 4/30: slides
- 5/ 1: documentation
- 5/ 4: transition to closed-loop needs figured out - cleanup code.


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
   
 - "sensorless" applications start up open-loop (at low RPM) while spinning up to a state where b-EMF measure is established.
 - sensorless: use back-EMF for phase-timing, this is suitable for low static loads such as airplane propellers.
 - "sensored" application: motors for hi load application would have built-in position sensor or encoder which would be measured instead of the b-EMF.



 






# Addendum: install STM8 tools

https://www.st.com/en/development-tools/stvd-stm8.html#getsoftware-scroll

run 'sttoolset_pack42.exe'

COSMIC download, install, restart machine (to update PATH etc.)

Register to receive COSMIC  license by web and save to e.g :
C:\Program Files (x86)\COSMIC\FSE_Compilers\CXSTM8\License


Tutorial:
https://maker.pro/custom/tutorial/getting-started-with-stm8-microcontrollers


Create new STVD project
Select Toolchain 'STM8 Cosmic' and Toolchain root e.g.: 'C:\Program Files (x86)\COSMIC\FSE_Compilers\CXSTM8'

UM0817 has chip part as 'STM8S105C6T6' ... MCU Selection i.e. 'STM8S105C6'



Tutorial (Timer3 & PWM using ST library API):
http://benryves.com/tutorials/stm8s-discovery/

STSW-STM8022
Developing and debugging your STM8S-DISCOVERY application code (UM0834)
https://www.st.com/en/embedded-software/stsw-stm8022.html
'en.stsw-stm8022.zip'

select File→Open Workspace. Open the file ...\STM8S-Discovery_dev\Project\Discover\STVD\Cosmic\Discover.stw


If you now click Debug→Start Debugging (or the blue "D" in the toolbar) the IDE should program the evaluation board and then enter the debugger in "Break" mode. Press Continue (F5) to start running the program; at this point you should be able to use the touch sensitive key on the board to change the rate at which the green LED flashes.

// GN: from 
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


