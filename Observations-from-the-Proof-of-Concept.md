# Challenges:
* Did not have 82k Resistor(82 amplification factor,i.e. feedback for opamp) .therefore we had to use 62 k Resistor ,thus reducing the sensitivity of the circuit(to a level that output was obtained only when LED was directly above the PIN diode)
* Loose connections caused by breadboard
* Didn't get the required output on Simulation(Proteus) due to limitations of software and unknown working conditions of the setup.
* This model of Microchip Peripheral Interface controller PIC16f886 doesn't support concurrent situations,i.e transmission and reception cannot happen at the same time.So we have to first shine the light upon the photodiode then observe the Serial port.

#Setup
* Transmitter and Receiver on the same board
* Transmitting a constant value of 1(ON) to focus more on the Receiver part of the circuit .as the Transmitter had already been tested in a separate setup.
* Pin Diode(BPW34) for Light Detection, Sourced from pin 21(RB0) of PIC16f886.
* A BPW34 P-I-N Diode acts a reverse biased photodiode which based on light falling upon it acts like a variable current source.
* The LED(10mA) which is incessantly glowing is approached slowly toward the photosensitive area of the photodiode.

# Observations
* Due to low sensitivity of the circuit,Signal is detected only when the transmitter is directly placed on top of the receiver 
*  Serial Output at Putty window as "RX 1" otherwise as "RX 0" 
* Closest to the Photodiode(90^ angle)          Serial output- "RX 1"                   Voltage ~ 3.34V  
Far ( more than 20mm from the photodiode ~ 90^ angle)                  Serial output ~ "RX 0"    Voltage ~ <2.8V (decreasing rapidly with distance away from the photodiode). 
