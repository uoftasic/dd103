# Lab 05: Elevator to GDSII

Writeup: [`docs/labs/lab-05-elevator-overview.md`](../../docs/labs/lab-05-elevator-overview.md)

In this lab you design a 4-floor elevator controller from a state table and take it all the way
to a `.gds` file that passes DRC, LVS and antenna signoff.

Run everything inside the workbench, `hpretl/iic-osic-tools:2026.11`, which ships Verilator 5.054,
Icarus 14.0, Yosys 0.71 and LibreLane 3.1.0.dev6.

```bash
. /foss/designs/common/.designinit
mod dd103
cd labs/lab-05-elevator
make lint
make sim
```

| Target | What it runs |
|---|---|
| `make` | `lint`, `sim`, `synth` |
| `make lint` | `verilator --lint-only -Wall`; exits 0 on the shipped skeleton |
| `make sim` | `iverilog` + `vvp`, eight checks; the skeleton fails three of them on purpose |
| `make synth` | Yosys → SKY130 cells, and the `stat` receipt |
| `make show` | the RTL diagram, `results/elevator_rtl.svg` (not the gate diagram) |
| `make harden TAG=v1` | `librelane config.json` → GDSII, about 2 min |
| `make metrics TAG=v1` | the numbers to write down, from `runs/<tag>/final/metrics.json` |
| `make view` | open the last run in KLayout (noVNC desktop only) |
| `make clean` | delete `results/`, keep `runs/` |
| `make distclean` | `clean`, then delete `runs/` |

`make sim` exits non-zero until all eight checks pass, and passing all eight is how you know the RTL
half of the lab is done.

If you run `make harden` again with the same `TAG`, LibreLane does not start over. It prints
`Using existing run at 'v1'` and appends stages 78, 79, 80… onto the finished run, so give each
new run its own tag, such as `make harden TAG=v2`.

## The skeleton

`src/elevator.sv` is a working 3-state machine (`IDLE / MOVING / DOORS`) that already lints,
simulates, synthesizes and hardens. It is missing two things, both marked `TODO` in the source:

| TODO | What is missing | Which check fails |
|---|---|---|
| 1 | the call queue, a `pending` register | T3, and half of T5 |
| 3 | the door-dwell timer, a `dwell` counter | T4 |

TODO(2) marks the state you add to hold the doors open while the timer runs.

## Files

| File | What it is |
|---|---|
| `src/elevator.sv` | The skeleton you edit. Ports, reset and the 7-segment decoder are done. |
| `src/tb_elevator.sv` | Eight checks. Drives on `negedge`, samples 1 ns after `posedge`. |
| `examples/vending.sv` | The vending machine from [Writing a state machine](../../docs/guide/state-machine-is-a-table.md), used in Part 1 of the writeup. |
| `config.json` | LibreLane config. `PDK` and `STD_CELL_LIBRARY` are pinned; see the writeup. |
| `Makefile` | `lint` `sim` `synth` `show` `harden` `metrics` `view` `clean` `distclean` |
| `solutions/elevator.sv` | A complete 5-state reference. Don't open it first. |
| `results/` | Logs, VCD, netlist, SVG. Gitignored except `.gitkeep`. |
| `runs/` | LibreLane run directories, about 90 MB each. Gitignored. |

## Reference numbers

These are from the skeleton and the reference implementation, `solutions/elevator.sv`, on
`hpretl/iic-osic-tools:2026.11`:

| | Skeleton | Finished |
|---|---|---|
| `yosys` cells / area | 43 / 376.61 µm² | 76 / 764.48 µm² |
| flip-flops | 7 | 17 |
| sequential share of area | 46.84 % | 55.81 % |

The LibreLane `Classic` flow runs 80 stages. Three runs in a container limited to 2 CPUs and 3 GB,
on a machine with no other jobs running, took between 2 min 8 s and 2 min 40 s of wall-clock time,
with a peak RSS of 653 MB. It produces a 65.87 × 76.59 µm die (5044.98 µm²) with +12.27 ns of setup slack and
+0.124 ns of hold slack on a 20 ns clock, and the DRC, LVS and antenna checks all report 0.
