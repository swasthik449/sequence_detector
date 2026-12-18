# Sequence Detector for 110010001 (Mealy)

This project detects the bit sequence 110010001 in a serial input using a Mealy FSM written in Verilog. I simulated it in Icarus Verilog and synthesized it with Yosys on EDA Playground.

## Files

- seq_detector_110010001_mealy.v : the design
- tb_seq_detector.v : the testbench
- output_waveform.png : simulation waveform
- schematic.png : schematic from Yosys

## Design

The FSM takes one bit per clock on `din` and has 9 states (S0 to S8). Each state tells how many bits of the pattern have matched so far. The output is

```verilog
assign detected = (state == S8) && din;
```

so it goes high in the same cycle the last 1 comes in. Overlapping is allowed, so the last 1 of one match can be the first 1 of the next.

Ports: `clk`, `rst` (synchronous, active high), `din`, `detected`.

## Testbench

It makes a clock, applies reset, and then sends the bits one by one every 10 ns: first 110010001, then 10010001 to check the overlap. It also dumps a VCD file for the waveform. `detected` should go high two times.

## Waveform

output_waveform.png shows `clk`, `rst`, `din` and `detected`. `detected` goes high at the last bit of each pattern.

## Schematic

schematic.png is the circuit made by Yosys: state flip-flops, the next-state logic, and the output logic.

## How to run

```
iverilog -o sim seq_detector_110010001_mealy.v tb_seq_detector.v
vvp sim
```

On EDA Playground, choose Icarus Verilog to simulate and turn on Yosys to get the schematic.
