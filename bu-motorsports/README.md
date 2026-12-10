# BU Motorsports — Motor Control Project

An electrical engineering onboarding project for BU Motorsports focused on designing, building, and testing an Arduino-based DC motor control and monitoring circuit.

The project uses an Arduino to control a DC motor through a MOSFET, while shunt resistors and an LM358 operational amplifier are used to measure motor current. It also includes a 555 timer circuit to control a blinking LED.

*Documentation of my Arduino-based DC motor control project.*

## Project Progress
- Initial circuit design
- KiCad schematic development
- Circuit assembly and soldering
- Component testing and revisions
- Motor control and current sensing

# Schematics
The following schematic versions document the development of the electrical system, from the initial motor-control design to expanded sensing and battery-protection circuitry.

## Schematic V1 — Initial Circuit Design
The first version of the schematic was created in KiCad to outline the main electrical components and how they would work together.

The design includes an Arduino Nano to control a DC motor through a MOSFET, a flyback diode for motor protection, and a 555 timer circuit for blinking an LED. It also introduces a shunt resistor and LM358 operational amplifier for measuring motor current, along with a voltage divider for monitoring battery voltage.

The initial design also includes a proposed 3S2P AA battery configuration, a 5V boost converter, and a potential wheel-speed sensor.

At this stage, the schematic was mainly focused on planning component connections and overall circuit functionality. Several components and connections were still marked as TBD, particularly the current-sensing circuit, power supply, and wheel-speed sensor. These would be addressed in later revisions.

[View Schematic V1](schematics/Motorsports_Onboarding_Schematic1.pdf)

## Schematic V2 — Current Sensing and Battery Protection

Version 2 expands the initial motor-control schematic with additional monitoring and protection circuitry.

**11/14 Key updates:**
- Added shunt-based motor current sensing with an LM358 operational amplifier.
- Incorporated signal filtering for Arduino current measurements.
- Expanded the battery system into a series-parallel configuration.
- Added preliminary MOSFET-based power cutoff circuitry.
- Introduced LM393 comparator circuits for battery-voltage monitoring and protection.

The design is still in progress. Battery protection thresholds, component ratings, and final electrical validation have not yet been completed.

[View Schematic V2](schematics/Motorsports_Onboarding_Schematic2.pdf)

## Schematic V3 — Protection Circuit Development and Design Review

Version 3 builds on the previous schematic by further developing the battery-protection and motor-current monitoring systems.

**11/17 Key updates:**
- Expanded the LM393 comparator circuitry for battery undervoltage detection.
- Added a MOSFET-based battery cutoff stage.
- Developed motor overcurrent detection using the existing LM358 current-sensing circuit.
- Added an overcurrent alert signal to the Arduino Nano.
- Updated provisional resistor values and voltage thresholds.
- Selected a proposed 6S2P configuration using standard 1.5V alkaline AA batteries.

**Current Status: Design Review**

The schematic has reached a preliminary design-review stage. Battery protection, fuse and component ratings, power distribution, and shutdown behavior still require verification.

The next phase will involve incorporating team-lead feedback, finalizing the electrical design, and preparing for physical assembly and testing.

[View Schematic V3](schematics/Motorsports_Onboarding_Schematic3.pdf)

# Building Progress Log

## 11/21 — 555 Timer LED Blinking Circuit

**Objective: Build and test an LED blinking circuit using a 555 timer IC.**

Successfully demonstrated an LED blinking using a 555 timer configured in astable mode. In this configuration, the timer continuously switches its output between HIGH and LOW, allowing the LED to blink automatically without requiring an Arduino or programmed instructions.

The blinking frequency is controlled by the resistors and capacitor connected to the timer. As the capacitor charges and discharges, the 555 timer switches its output, turning the LED on and off.

## 11/22 — Motor Control and Current Sensing

**Objective: Work on the motor-driving circuit and develop a method to monitor the current flowing through the motor.**

This stage focuses on three main components:
- Shunt resistors: Two 0.05 Ω (R05) resistors connected in series, creating a combined resistance of 0.1 Ω. The voltage drop across the shunt provides a way to measure current flowing through the motor circuit.
- MOSFET: Used as an electronic switch to control the DC motor. The Arduino can send a PWM signal to the MOSFET gate to regulate motor operation.
- LM358 operational amplifier: Amplifies the small voltage difference across the shunt resistors, making the signal easier for the Arduino to measure.

Together, these components form the motor-control and current-sensing portion of the onboarding project. The goal is to control the motor electronically while using its current draw to help determine whether it is operating.

[View MOSFET V1](pictures/Onboarding_MOSFET_V1.pdf)
[View LM358 V1](pictures/Onboarding_LM358_V1.pdf)

## 11/23 — Circuit Assembly and Motor Testing

**Objective:** Assemble and test the motor control circuit, including the MOSFET, shunt resistors, and battery connections.

Continued assembling the circuit by soldering components and connecting the motor to its power supply. Added the shunt resistors for current sensing, connected the MOSFET for motor control, and wired the battery holder to provide power to the motor. Also incorporated a flyback diode for protection against voltage spikes when switching the motor off.

After completing the connections, tested the motor using an Arduino Uno and a simple control program. Successfully got the motor to spin and stop using commands sent through the Arduino Serial Monitor, confirming that the basic motor-driving circuit was functional.

The 555 timer LED circuit was also tested alongside the motor. While the LED blinked normally when the motor was off, its blinking became irregular when the motor started running. This will require further troubleshooting, particularly around the timer's control signal and potential electrical interference from the motor.

**Results:**
- Soldered and connected the main motor-driving components.
- Installed the shunt resistors for future current measurements.
- Connected the battery holder and motor power supply.
- Successfully controlled the motor through the Arduino.
- Identified an issue with the 555 timer's blinking behavior during motor operation.

**Next Steps:** Troubleshoot the LED timing issue, complete the LM358 current-sensing connections, and continue integrating the remaining components.

[View MOSFET V2](pictures/MOSFET_V2.pdf)
[View Fuses](pictures/Fuses.pdf)
[View LM358 V1](pictures/LM358_V2.pdf)
[View Battery + Shunts](pictures/Battery_Shunts_V1.pdf)

## 11/24 — Autonomous Motor Control and Battery Power

**Objective:** Get the motor and Arduino running independently without needing a laptop connection.

Added a second three-AA battery holder and connected both holders in series. This gave me approximately 9V to power the Arduino through VIN, while the motor received around 4.5V from the midpoint between the holders.

I also updated my Arduino code so the motor would start automatically after a delay, run for a set amount of time, and then stop. This replaced the previous setup where I had to send commands through the Serial Monitor.

After testing the circuit, I was able to run everything using just the batteries. However, I ran into another issue after resoldering a connection near the motor fuse. The motor started running immediately when the batteries were connected, even when it wasn't supposed to.

**Results:**
- Added a second battery holder to power the Arduino independently.
- Successfully powered the Arduino through VIN using six AA batteries.
- Got the motor running automatically without a laptop.
- Identified an issue where the motor would turn on unexpectedly.

**Next Steps:** Troubleshoot the MOSFET connections and continue working on the current-sensing and battery-monitoring circuits.

---

## 12/3 — MOSFET Troubleshooting and Circuit Updates

**Objective:** Fix the motor turning on unexpectedly and continue updating the circuit.

Spent time troubleshooting the MOSFET because the motor had previously been turning on as soon as the batteries were connected.

Checked the Gate, Drain, and Source connections and found an issue with the gate pull-down resistor. Corrected the connection so the MOSFET would stay off when the Arduino wasn't sending a control signal.

After making the changes, tested the motor again and confirmed that the Arduino could control when it started and stopped.

I also continued working on my KiCad schematic, mainly updating the Arduino connections because I decided to use the Uno instead of the Nano.

**Results:**
- Checked and corrected the MOSFET wiring.
- Fixed the gate pull-down resistor connection.
- Got the motor switching on and off correctly again.
- Continued updating the KiCad schematic.

**Next Steps:** Work on battery-voltage monitoring and get usable readings from the LM358 current-sensing circuit.

---

## 12/4 — Battery Monitoring and BMS Programming

**Objective:** Add battery-voltage and current monitoring to the Arduino program.

Built a voltage divider using three 10kΩ resistors so the Arduino could safely measure the battery voltage through A0. Since the total battery voltage was around 9V, the divider reduced it to approximately 3V. I then multiplied the Arduino's reading by three in the code to estimate the original voltage.

Tested the circuit using both the Serial Monitor and a multimeter, and the readings were pretty close.

I also continued working with the LM358 amplifier and finally started getting usable readings through A1 when the motor was running.

After getting both inputs working, I combined them into one Arduino program. I added temporary thresholds for low battery voltage and high current-sensor output. The program checks for three consecutive readings beyond either threshold before shutting down the motor, which helps avoid false shutdowns from brief fluctuations.

I tested both shutdown conditions by temporarily adjusting the thresholds to make sure the code responded correctly.

**Results:**
- Built and tested the voltage divider.
- Successfully measured battery voltage through A0.
- Got usable current-sensor readings through A1.
- Combined both measurements into the motor-control code.
- Successfully tested low-voltage and current-signal shutdowns.

**Next Steps:** Connect the circuit to the actual mini-car motor and continue finalizing the Arduino code and KiCad schematic.

---

## 12/6 — Mini-Car Integration and KiCad Updates

**Objective:** Connect the electrical circuit to the shared mini-car and prepare the schematic for the final presentation.

Worked on connecting my motor-control circuit to the motor already installed in the mini-car. I prepared additional wiring connections and connected the shared motor to the breadboard while keeping the MOSFET and flyback diode in the circuit.

After testing everything, I successfully got the car to drive on the floor!

I also updated the Arduino code to use a three-second startup delay and ten seconds of motor operation while continuing to monitor battery voltage and the current-sensor signal.

Spent more time on my KiCad schematic, updating the battery arrangement, Arduino Uno connections, voltage divider, MOSFET circuit, and current-sensing components.

I kept the LM393 comparator circuit in the schematic as a proposed design, since I hadn't physically implemented it.

One remaining issue was that the 555 timer LED continued blinking even after the motor stopped.

**Results:**
- Connected the circuit to the shared mini-car motor.
- Successfully got the car driving.
- Updated the motor timing in the Arduino code.
- Continued refining the KiCad schematic.
- Identified the remaining issue with the LED timer.

**Next Steps:** Fix the LED blinking issue, test the complete system, and prepare for the final design review.

---

## 12/8 — LED Troubleshooting and Final Circuit Testing

**Objective:** Fix the 555 timer so the LED only blinks when the motor is running.

Spent time troubleshooting the 555 timer because the LED would keep blinking even when Arduino D4 was supposed to turn it off.

After testing the RESET connection and checking the voltage with a multimeter, I found that an extra jumper was connecting the 555 RESET pin directly to 5V. This kept the timer enabled the entire time, regardless of what the Arduino was doing.

Removed the incorrect jumper and connected RESET with a 10kΩ pull-down resistor. I then tested the circuit with a separate Arduino program that repeatedly enabled and disabled the timer.

The LED finally worked correctly, blinking when D4 was HIGH and stopping when D4 was LOW.

After that, I uploaded my full motor-control and monitoring program again and reconnected the battery supply. Everything worked together as intended.

**Results:**
- Found the incorrect jumper connection on the 555 timer.
- Fixed the RESET wiring.
- Successfully controlled the LED using Arduino D4.
- Confirmed that the LED only blinks while the motor is running.
- Successfully tested the complete battery-powered circuit.
- Verified the three-second delay, ten-second motor run, and automatic stop.

**Next Steps:** Prepare for the final presentation and explain the completed schematic and circuit design.

---

## 12/9 — Final Electrical Onboarding Presentation

**Objective:** Present my completed electrical onboarding project and explain the design and components.

Presented my final KiCad schematic to the BU Motorsports electrical team.

Walked through the different parts of my circuit, including the battery supply, Arduino Uno, MOSFET motor control, voltage divider, current-sensing circuit, and 555 timer LED.

I also explained some of the calculations behind my component choices, including the PWM duty cycle, LM358 amplifier gain, and 555 timer frequency.

Discussed how my Arduino code controls the motor and monitors the battery voltage and current-sensor signal. I also explained the LM393 comparator circuit that I had designed but hadn't implemented in the actual prototype.

The presentation went really well, and I received positive feedback on my KiCad schematic, especially the amount of detail I included.

[View Final Schematic](schematics/Onboarding_Schematic_Uno_FINAL.pdf)

**Results:**
- Successfully completed the final electrical onboarding presentation.
- Presented and explained my KiCad schematic.
- Discussed the main components, calculations, and Arduino code.
- Received positive feedback on my schematic.
- Finished onboarding with a working electrical prototype.

**Final Project Status:** Successfully built and tested a battery-powered motor-control system with Arduino monitoring and a 555 timer LED circuit. The circuit was also connected to the shared mini-car and successfully drove it on the floor.
