## How it works

The starter circuit adds the unsigned 8-bit values on `ui_in` and `uio_in`. It drives the low 8 bits of the sum on `uo_out` and leaves the bidirectional pins configured as inputs.

## How to test

Drive decimal 20 on `ui_in` and decimal 30 on `uio_in`. Read decimal 50 on `uo_out`. The cocotb test runs this check in simulation.
