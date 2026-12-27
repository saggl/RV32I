# RV32I

A single-cycle RISC-V processor in Verilog for studying how instructions move
through a 32-bit datapath. The [core](rtl/rv32i.v) has separate instruction
and data memory interfaces. The [system testbench](tb/testbench.v) connects
both to a simulated memory.

## Run the tests

From the repository root, use GNU Make, Bash and Icarus Verilog
(`iverilog` and `vvp`) to run the seven module and processor testbenches.

```sh
make test-unit
```

The system test also needs Python 3 and a RISC-V GNU toolchain with RV32I/ILP32
support. The [Makefile](Makefile) looks for `riscv64-unknown-elf-gcc` first,
then falls back to the `riscv64-elf-` prefix.

```sh
make test-system
```

This builds the [assembly tests](tests/) into `firmware/firmware.hex` and
runs the processor against that image. Use `make test` to run both suites.

## Explore the design

To follow a load instruction, start with the [control unit](rtl/controlunit.v),
then look at the [ALU](rtl/alu.v) for the address calculation and the
[load/store unit](rtl/loadstoreunit.v) for byte selection and sign extension.
The [load/store testbench](tb/loadstoreunit_tb.v) exercises that unit in isolation.

| Path | Contents |
| --- | --- |
| [rtl/](rtl/) | Processor and component implementations |
| [tb/](tb/) | Verilog testbenches and test vectors |
| [tb/cocotb/](tb/cocotb/) | Python testbenches for Verilator and cocotb |
| [firmware/](firmware/) | Startup code, linker script and memory image generator |
| [tests/](tests/) | RISC-V assembly tests and supporting headers |

With Verilator installed, run `make lint` to check the RTL. With cocotb
installed as well, run `make test-verilator` for the processor test.

## Support

If you find this project useful, you can [support my open-source work through GitHub Sponsors](https://github.com/sponsors/saggl).
