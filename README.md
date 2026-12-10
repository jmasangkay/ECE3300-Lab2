# ECE 3300 Lab 2 - Binary to BCD

## Overview

This lab implements an 8-bit Binary-to-BCD converter using the double dabble (shift-add-3) algorithm. The converter is then used with a simple calculator that performs addition, subtraction, and multiplication and displays the result in BCD on the Nexys A7 FPGA LEDs.

---

## Part 1 - Binary to BCD Converter

The Binary-to-BCD converter takes an 8-bit binary input and converts it into a 12-bit BCD output representing the hundreds, tens, and ones digits.

The design uses:

- `add_3.v`
- `bin2bcd.v`
- `bin2bcd_tb.v`

# Lab 2 - Simulation Results

## Binary-to-BCD Converter

The simulation verifies the functionality of the 8-bit binary-to-BCD converter.

### Binary-to-BCD Simulation

![Binary-to-BCD Simulation](bin2bcd_simulation.png)

---

## Binary-to-BCD Add-3 Block

The following image shows the Add-3 block used as part of the double dabble Binary-to-BCD conversion design.

![Binary-to-BCD Add-3 Block](bin2bcd_add3block.png)

---

## Testbench

The Binary-to-BCD converter was tested using:

- `bin2bcd_tb.v`

The testbench checks multiple binary input values and verifies that the converter produces the correct 12-bit BCD output.

---

## Part 2 - Simple Calculator with BCD Output

The simple calculator accepts two 4-bit inputs and performs addition, subtraction, or multiplication.

### Inputs

- `x[3:0]` - First 4-bit input
- `y[3:0]` - Second 4-bit input
- `op_sel[1:0]` - Operation select

### Operations

- `op_sel = 00` - Addition
- `op_sel = 01` - Subtraction
- `op_sel = 10` - Multiplication
- `op_sel = 11` - Multiplication

The binary calculator result is converted into a 12-bit BCD result using the `bin2bcd` module.

For a negative subtraction result, the positive magnitude is sent to the BCD converter and LED13 is used as the negative indicator.

---

## Part 2 Block Diagram

![Simple Calculator Block Diagram](https://github.com/jmasangkay/ECE3300-Lab2/blob/main/Diagram/Lab%202%20-%20Diagram.png)


---

## FPGA I/O

### Inputs

- SW0-SW3 - `x[3:0]`
- SW4-SW7 - `y[3:0]`
- SW14-SW15 - `op_sel[1:0]`

### Outputs

- LED0-LED11 - 12-bit BCD result
- LED13 - Negative result indicator
- LED14 - Carry out
- LED15 - Overflow

---

## Test Cases

| Operation | X | Y | Result |
|---|---:|---:|---:|
| Addition | 3 | 4 | 7 |
| Subtraction | 8 | 3 | 5 |
| Negative Subtraction | 3 | 8 | -5 |
| Multiplication | 5 | 6 | 30 |
| Multiplication | 15 | 15 | 225 |

---

## Demo Video

[Watch the Lab 2 Demo Video](https://drive.google.com/file/d/1h7KZiqDggc_CwgbDbQ1PJe2nF7DBuQYZ/view?usp=drivesdk)

---

## Files

### Part 1

- `add_3.v`
- `bin2bcd.v`
- `bin2bcd_tb.v`

### Part 2

- `simple_calc.v`
- `simple_calc_tb.v`
- `adder_subtractor.v`
- `csa_multiplier.v`
- `mq_4bit.v`
- `rca_nbit.v`
- `full_adder.v`
- `half_adder.v`

### Constraints

- `Nexys-A7-100T-Master.xdc`

### Images

- `bin2bcd_simulation.png`
- `bin2bcd_add3block.png`

---

## Hardware

- Nexys A7-100T FPGA Board
- Vivado 2022.2
