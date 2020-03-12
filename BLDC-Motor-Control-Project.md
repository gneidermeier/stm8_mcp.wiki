Welcome to the stm8_mcp wiki!

MCP ... that's the Motor Control Project.

# Background and Motivation

A client requests a quote for firmware to control an exhaust gas recirculation (EGR) [EGR value](https://x-engineer.org/automotive-engineering/internal-combustion-engines/ice-components-systems/exhaust-gas-recirculation-egr-complete-guide-components/)valve. The device is basically a butterfly valve controlled by a brushless DC (BLDC) motor. Client also desires recommendation for MCU platform suitable for cost-sensitive embedded automotive application.  

Customer-provided specs, requirements, constraints:


# MCU Platform discovery
Part I: MCP on ARM (2/5/2020 - 2/21/2020)
- MCU performance requirement is pretty low (DIY projects for BLDC on e.g. Arduino)
- Eval platforms: we actually have a Motoroloa/Freescale 24V BLDC/PMSM eval kit. However, the MCU (*9S08 series) appears to be bricked.
- purchased the TI DRV8813 Eval. The DRV8813 provides the 3 1/2-bridge and FET drivers, simpler than building a circuit out of the discrete ICs? Was able to drive the 24V BLDC motor from the Moto kit running the installed MCU software on the DRV8813EVAL. TI does NOT provide source of their MC software.
- Turns out that the TMS430 MCU on the DRV8813EVAL is AFAIK not "readily" programmable - to the un-initiated, the documentation of the process is not sufficient, requires a  complicated procedure of connecting TI SimpleLink eval board as debug bridge. 
- was doing eval on SAMe54-Xplained-Pro board to bring up CAN bus and had some peripheral support worked out. Since the algorithm should be as equally at home on 32-bit ARM or 8-bit MCU, then this should be a suitable dev platform.
- The TI DRV8813 Eval was modified (remove 9 SMD 0-ohm resistors) for external MCU interfacing (as advertised) and connected to the SAMe54 board and attempt to drive the 3 output channels. SAMe54 was destroyed (applied 24V power to motor and DRV8813Eval while MCU runnning).
- 2 weeks expended expended on SAMe54+DRV8813 platform.

Part II: MCP on STM8 (+ DRV 8813?)  2/24/2020
- STM8: experience (GN, from previous projects) and availability (2 STM8 Discovery boards availble) and suitability (multiple channels of PWM/Timers, ADC)
- a couple weeks time to knock together the basic platform with peripheral support of PWM, Timers, ADC
- intent to further utilize DRV8813EVAL. However, preliminary attempt to drive output channels unsuccessful, no actitity from the deivce so it mayhave been damaged. 
- decision to go with discreet devices FETs etc. and follow suitable DIY design (over a dozen discrete ICs to assemble, so drawback is lab time and skill needed to build the h/w)

