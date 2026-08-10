# D Flip-Flop using Verilog

## Overview
This project implements a positive edge-triggered D Flip-Flop using Verilog HDL.

A D Flip-Flop stores one bit of data and updates its output only on the rising edge of the clock.

## Truth Table

| Clock | D | Q(next) |
|-------|---|---------|
| ↑ | 0 | 0 |
| ↑ | 1 | 1 |

## Files

- d_flipflop.v – Verilog design
- d_flipflop_tb.v – Testbench
- waveform.vcd – Simulation waveform
- waveform.png – GTKWave screenshot

## Tools Used

- Icarus Verilog
- GTKWave

## Simulation

Compile:

```bash
iverilog -o dff d_flipflop.v d_flipflop_tb.v
```

Run:

```bash
vvp dff
```

Open waveform:

```bash
gtkwave waveform.vcd
```

## Output

The output Q follows the input D only at the positive edge of the clock.

## Author

Your Name