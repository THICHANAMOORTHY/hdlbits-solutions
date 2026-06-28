# HDLBits Solutions

My personal solutions to [HDLBits](https://hdlbits.01xz.net/wiki/) Verilog practice problems.

## Structure

- `basics/` — Introductory combinational logic problems (constant outputs, basic gates, wires)

## Problems solved so far

### 1. Step one — `basics/01_step_one.v`
Output a constant 1.

### 2. Zero — `basics/02_zero.v`
Output a constant 0.

### 3. Combinational logic circuit — `basics/basic_gates.v`
Circuit with 4 inputs (`a, b, c, d`) and 2 outputs (`out`, `out_n`):
- `out = (a & b) | (c & d)`
- `out_n = ~out`

Uses `` `default_nettype none `` to enforce explicit wire declarations
(no implicit nets allowed).

## About me

Third-year ECE student exploring Verilog HDL, FSM design, and FPGA development
(Vivado / Artix-7) as part of VLSI and embedded systems coursework.
