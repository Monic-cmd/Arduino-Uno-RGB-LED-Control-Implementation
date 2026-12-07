RGB LED Color Control Using Arduino UNO

1. Project Overview

This project demonstrates how to control an RGB LED using an Arduino UNO. By controlling the Red, Green, and Blue channels independently, different colours can be produced using Pulse Width Modulation (PWM).

The project helps understand digital output pins, PWM signals, basic circuit connections, and LED colour mixing.

2. Problem Statement

How can we control the colour of an RGB LED using a microcontroller?

This project uses Arduino UNO to control the intensity of individual RGB channels and produce a desired colour.

3. Components Required

- Arduino UNO
- RGB LED (4-pin)
- 3 × Current-limiting resistors
- Breadboard
- Jumper wires

4. Technologies Used

- Hardware: Arduino UNO, RGB LED
- Programming Language: C/C++ (Arduino)
- Platform: Arduino IDE / Online Arduino Simulator
- Concepts: PWM, Digital Output, LED Colour Mixing

5. Circuit Connections

RGB LED Channel| Arduino Pin
Red| Digital Pin 9
Green| Digital Pin 10
Blue| Digital Pin 11
Common Cathode| GND

Each RGB channel is connected through a separate current-limiting resistor.

Note: This pin mapping assumes a common-cathode RGB LED.

6. Implementation

Arduino Code

const int RED = 9;
const int GREEN = 10;
const int BLUE = 11;

void setup() {
  pinMode(RED, OUTPUT);
  pinMode(GREEN, OUTPUT);
  pinMode(BLUE, OUTPUT);
}

void loop() {
  analogWrite(RED, 170);
  analogWrite(GREEN, 0);
  analogWrite(BLUE, 255);

  delay(100);
}

Working Principle

- "pinMode()" configures the RGB pins as outputs.
- "analogWrite()" controls the brightness of each LED channel using PWM.
- The PWM values range from 0 to 255.
- Different combinations of RGB intensity produce different colours.

7. Challenges Faced

- Understanding the four terminals of an RGB LED.
- Identifying the common terminal.
- Connecting individual RGB channels through resistors.
- Understanding PWM values and their effect on LED brightness.
- Verifying the circuit connections through simulation.

8. Result

The Arduino UNO controls the RGB LED by generating PWM signals on pins 9, 10, and 11.

For a common-cathode LED, the programmed values (Red: 170, Green: 0, Blue: 255) are intended to produce a purple/magenta colour.

9. What I Learned

- Understanding Arduino UNO digital pins.
- Working with RGB LEDs and their terminals.
- Implementing PWM using "analogWrite()".
- Understanding RGB colour mixing.
- Building and testing electronic circuits using a simulator.
- Debugging basic hardware and software connections.

10. Future Improvements

- Generate multiple colours automatically.
- Create a smooth RGB colour transition.
- Control LED colours using a potentiometer.
- Implement RGB LED control using push buttons.
