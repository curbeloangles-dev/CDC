# Cross-Domain Clock
This repository contains CDC (Cross-Domain Clock) synchronizer modules implemented in VHDL, with testbenches written for cocotb/pytest. Each subdirectory implements a specific synchronization strategy and contains documentation, source files, and testbenches.

## Contents
- `single_bit/` — Single-bit CDC synchronizer using the Xilinx XPM `xpm_cdc_single` macro.
- `multi_bits/` — Multi-bit Gray code CDC synchronizer using the Xilinx XPM `xpm_cdc_gray` macro.

Each module follows a common folder layout:
- `package.json` — Metadata for packaging/publishing the IP (name, version).
- `README.md` — Local module readme with version history.
- `doc/` — Diagrams and additional documentation.
- `src/` — VHDL source files.
- `tb/` — Testbenches and unit tests (cocotb + pytest).

## Per-module descriptions
### single_bit
Single-bit CDC synchronizer. Wraps the Xilinx `xpm_cdc_single` parameterized macro to safely transfer a single-bit signal across clock domains. The number of destination synchronization flip-flop stages (`g_DEST_SYNC_FF`, range 2–10) and an optional input register on the source side (`g_SRC_INPUT_REG`, 0 or 1) are configurable via generics.

### multi_bits
Multi-bit CDC synchronizer based on Gray encoding. Wraps the Xilinx `xpm_cdc_gray` parameterized macro to safely transfer a binary bus across clock domains by encoding it as Gray code before synchronization and decoding it on the destination side. The bus width (`g_SIGNAL_WIDTH`, range 2–32 bits) and the number of synchronization flip-flop stages (`g_DEST_SYNC_FF`, range 2–10) are configurable via generics.

## Running tests locally
These projects use cocotb and pytest for Python-based testbenches and require QuestaSim as the simulator.

1. Install Python dependencies:
```bash
python3 -m pip install --user cocotb pytest cocotb-test
```

2. Run a module's pytest test from its `tb/` directory, for example:
```bash
cd single_bit/tb
SIM=questa pytest -o log_cli=True test_bit_cdc.py
```

## Contributing
- Update or add tests when changing behavior.
- Keep `package.json/version` bumped when you want the CI to publish a new package version.
- Open PRs for changes and ensure CI passes before merge.
