# OpenXC7 FPGA toolchain demo projects

This repository contains demo projects for various Xilinx Series 7
development boards. They are intended to give you a quick
and easy template to use as a basis for your own projects,
and also to demonstrate the current capabilites of the toolchain.

[![NLnet Foundation](https://img.shields.io/badge/funded%20by-NLnet%20Foundation-74AA00)](https://nlnet.nl/)
[![smoke](https://github.com/openXC7/demo-projects/actions/workflows/smoke.yml/badge.svg)](https://github.com/openXC7/demo-projects/actions/workflows/smoke.yml)
[![test matrix](https://img.shields.io/badge/test%20matrix-dashboard-blue)](https://openXC7.github.io/demo-projects/)

The [test matrix dashboard](https://openXC7.github.io/demo-projects/) shows
the pass/fail status of every demo project across recent CI runs; the table
below is the same matrix, embedded and updated by CI.

<!-- matrix-report:start -->
| project | [heavy #7](https://github.com/cavearr/demo-projects/actions/runs/48327719885) | [heavy #6](https://github.com/cavearr/demo-projects/actions/runs/48066896013) | [heavy #5](https://github.com/cavearr/demo-projects/actions/runs/47810425652) | [heavy #4](https://github.com/cavearr/demo-projects/actions/runs/47637667787) | [heavy #3](https://github.com/cavearr/demo-projects/actions/runs/47510348983) | [heavy #2](https://github.com/cavearr/demo-projects/actions/runs/47256694751) | [heavy #1](https://github.com/cavearr/demo-projects/actions/runs/47002632575) | [smoke #1](https://github.com/cavearr/demo-projects/actions/runs/46592700055) | pass rate |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `blinky-digilent-arty` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730375) | 100% |
| `blinky-digilent-basys-3` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730523) | 100% |
| `blinky-digilent-zybo` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730427) | 100% |
| `blinky-genesys2` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730381) | 100% |
| `blinky-kc705` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730431) | 100% |
| `blinky-qmtech` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730443) | 100% |
| `blinky-stlv7325` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730409) | 100% |
| `bscan-user1-alinx-ax7035b` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730500) | 100% |
| `ddr3-test-arty-s7` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730371) | 100% |
| `dsp-test-arty-s7` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730335) | 100% |
| `litex-ddr-arty-s7` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730442) | 100% |
| `litex-ddr-enclustra-kx2` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730463) | 100% |
| `litex-ddr-hdmi-enclustra-kx2` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730548) | 100% |
| `litex-ddr-hdmi-stlv7325` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730541) | 100% |
| `litex-ddr-hpcstore-k420t` | [✔](https://github.com/cavearr/demo-projects/actions/runs/48327719885/job/148387960438) | [✔](https://github.com/cavearr/demo-projects/actions/runs/48066896013/job/147479666070) | [✔](https://github.com/cavearr/demo-projects/actions/runs/47810425652/job/146599723775) | [✔](https://github.com/cavearr/demo-projects/actions/runs/47637667787/job/146044752896) | [✔](https://github.com/cavearr/demo-projects/actions/runs/47510348983/job/145644312848) | [✔](https://github.com/cavearr/demo-projects/actions/runs/47256694751/job/144786104484) | [✔](https://github.com/cavearr/demo-projects/actions/runs/47002632575/job/143908407269) | · | 100% |
| `litex-ddr-kc705` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730543) | 100% |
| `litex-ddr-qmtech-artix7` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730456) | 100% |
| `litex-ddr-qmtech-kintex7` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730462) | 100% |
| `litex-ddr-stlv7325` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730515) | 100% |
| `litex-minimal-arty-s7` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730451) | 100% |
| `litex-sata-alientek-davincipro` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730516) | 100% |
| `picosoc` | · | · | · | · | · | · | · | [✔](https://github.com/cavearr/demo-projects/actions/runs/46592700055/job/142463730487) | 100% |

✔ pass · ✖ fail · … running / cancelled · · not in run. Newest run left. Cells link to the workflow job.

<!-- matrix-report:end -->

## Hardware checks

The matrix above is hardware-free: it proves a bitstream builds, not that it
behaves. Four demos ship a host-side check to run against a real board.
These are manual checks by design — CI has no board attached, so nothing here
runs in a workflow; flash the design and run the script yourself.

- `dsp-test-arty-s7/verify.py` — captures the UART (115200 8N1) and checks
  `p == a*b` on every snapshot line, which is the signature of
  nextpnr-xilinx#159's missing DSP tile-constant bits.
- `lutram-test-arty-s7/verify.py` — checks a 64 x 8 distributed RAM, which
  yosys infers as 8 x `RAM64X1S` in 2 SLICEM sites (nextpnr-xilinx#195: those
  used to abort at packing). Four write/read passes (address-as-data,
  complement, and two mixed patterns) are re-derived host-side from the
  streamed `p<a> a=<addr> d=<data> e=<on-chip error count>` lines, so a packer
  that agrees with itself still fails. This demo cannot be built by the pinned
  toolchain until #195 is released, so it is not in the matrix yet.
- `ddr3-test-arty-s7/verify.py` — drives the controller's UART bridge
  (9600 8N1: write bytes `'a'..'z'`, read them back with `'A'..'Z'`) and
  checks the write/read-back pairs. A served read proves the controller
  reached DONE_CALIBRATE and that data survives the DDR3 round trip; the four
  debug LEDs only show the calibration state and cannot be scripted.
- `bscan-user1-alinx-ax7035b/user1-test.tcl` — an OpenOCD script (`make test`)
  for an 8-bit register behind the JTAG USER1 instruction (`BSCANE2`): it
  writes eight values to the board's LEDs through the JTAG cable and reads each
  one back from the register, so the write, UPDATE and capture paths are
  checked without a UART and without anyone looking at the LEDs.
