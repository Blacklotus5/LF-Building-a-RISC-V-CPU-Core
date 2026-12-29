# Building a RISC-V CPU Core

This repository is a fork of the workshop repository by Steve Hoover (Redwood EDA), the Linux Foundation, and RISC-V International for the Building a RISC-V CPU Core course. Using the Makerchip online IDE and Transaction-Level Verilog (TL-Verilog), the course walks from basic logic gates to a simple working RISC-V CPU core.

The course material is hosted at the [upstream course repository](https://github.com/stevehoover/LF-Building-a-RISC-V-CPU-Core-Course/blob/main/course.md) and on [EdX](https://www.edx.org/course/building-a-risc-v-cpu-core).

![VIZ](LF_VIZ.png)

## Contents

- `risc-v_shell.tlv` - Starting-point TL-Verilog code for the labs.
- `risc-v_solutions.tlv` - Reference solution code to compare against if you get stuck.
- `lib/riscv.svg` - Diagram of the final CPU core.
- `LF_VIZ.png` - Visualization image from the Makerchip environment.
- `LICENSE.md` - Repository license.

![Final Core](lib/riscv.svg)

## Opening the Files in Makerchip

- Starting code: [Open `risc-v_shell.tlv` in Makerchip](https://makerchip.com/sandbox?code_url=https:%2F%2Fraw.githubusercontent.com%2Fstevehoover%2FLF-Building-a-RISC-V-CPU-Core%2Fmaster%2Frisc-v_shell.tlv)
- Reference solution: [Open `risc-v_solutions.tlv` in Makerchip](https://makerchip.com/sandbox?code_url=https:%2F%2Fraw.githubusercontent.com%2Fstevehoover%2FLF-Building-a-RISC-V-CPU-Core%2Fmain%2Frisc-v_solutions.tlv)

## Further Reading

- [Makerchip](https://makerchip.com) tutorials
- [TL-Verilog](https://redwoodeda.com/tl-verilog) documentation and [Redwood EDA](https://www.redwoodeda.com/products) tools
- [RISC-V International](https://riscv.org)
- [WARP-V](https://github.com/stevehoover/warp-v) CPU core generator
- FPGA examples: [1st-CLaaS](https://github.com/stevehoover/1st-CLaaS) and [risc-v-core](https://github.com/shivanishah269/risc-v-core/)
