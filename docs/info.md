<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works
This project is a BCD (Binary-Coded Decimal) to 7-segment display decoder designed using combinational logic gates.

The circuit receives a 4-bit BCD input (W, X, Y, Z), where W represents the most significant bit (MSB) and Z represents the least significant bit (LSB).

The input signals are processed through a combination of AND, OR, and NOT logic gates to generate the seven output signals required to control a common-cathode 7-segment display.

The seven outputs (a, b, c, d, e, f, g) control each segment of the display to represent decimal digits from 0 to 9.

The circuit operates according to the following logic:

0000 displays 0.

0001 displays 1.

0010 displays 2.

0011 displays 3.

0100 displays 4.

0101 displays 5.

0110 displays 6.

0111 displays 7.

1000 displays 8.

1001 displays 9.

The combinations from 1010 to 1111 are considered invalid BCD inputs.

The project demonstrates the practical application of Boolean algebra and combinational digital logic.

Explain how your project works

## How to test
Start the simulation by clicking the green Run button.

Use the 4 switches of the DIP switch to select a 4-bit binary input.

The switches represent the following input signals:

W: Bit 3 (MSB)

X: Bit 2

Y: Bit 1

Z: Bit 0 (LSB)

Apply different binary combinations from 0000 to 1001.

Observe the 7-segment display and verify that the corresponding decimal digit is displayed.

Repeat the process to test all ten valid BCD combinations.

The expected result is that the display correctly represents decimal digits from 0 to 9 according to the selected binary input.

Explain how to use your project

## External hardware
No external hardware is required to run the project in the Wokwi simulation environment.

The simulated circuit includes:

4-bit DIP switch for binary inputs.

AND logic gates.

OR logic gates.

NOT logic gates.

Tiny Tapeout input and output interfaces.

One common-cathode 7-segment display.

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
