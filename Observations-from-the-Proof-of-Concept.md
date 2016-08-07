# Challenges:
* Did not have 82k Resistor(82 amplification factor) .therefore we had to use 62 k Resistor ,thus reducing the sensitivity of the circuit(to a level that output was obtained only when LED was directly above the PIN diode)
* Loose connections caused by breadboard
* Didn't get the required output on Simulation due to limitations of software and unknown working conditions of the setup.

#Setup
* Transmitter and Receiver on the same board
* Transmitting a constant value of 1(ON) to focus more on the Receiver part of the circuit .as the Transmitter had already been tested in a separate setup.
* Pin Diode(BPW34) for Light Detection, Sourced from pin 21(RB0) of PIC16f886.

# Observations
* Due to low sensitivity of the circuit,Signal is detected only when the transmitter is directly placed on top of the receiver 