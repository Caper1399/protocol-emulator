# Protocol Emulator

Starter project for the [Jane Street Protocol Emulator ASIC Competition](https://tinytapeout.com/competitions/jane-street-tt-protocol-emulator/). It uses the [Tiny Tapeout IHP Verilog template](https://github.com/TinyTapeout/ttihp-verilog-template), targeting IHP CMOS5L with an 8×4 tile allocation.

## Run the example

Install Icarus Verilog, GNU Make, and Python with venv support. On Ubuntu, the packages are `iverilog`, `make`, and `python3-venv`. From the repository root:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r test/requirements.txt
make -C test
python -m cocotb_tools.check_results test/results.xml
```

If using the project-local Icarus installation, add it to your shell before running Make:

```sh
export PATH="$PWD/.tools/usr/bin:$PATH"
```

The starter RTL in `src/project.v` adds two 8-bit inputs. The cocotb smoke test checks that 20 + 30 produces 50 and writes a waveform to `test/tb.fst`.

## Build the ASIC

The included `gds` GitHub Actions workflow builds the CMOS5L layout and then runs Tiny Tapeout precheck and gate-level simulation. The separate `test` workflow runs the RTL test on each push. The layout viewer uses GitHub Pages with GitHub Actions as the build source.

When you begin the emulator, update the RTL in `src/` and the tests in `test/`. Keep the source list and top module in `info.yaml` in sync with `test/Makefile` and `test/tb.v`. Describe the design and pinout in `docs/info.md` and `info.yaml`.
