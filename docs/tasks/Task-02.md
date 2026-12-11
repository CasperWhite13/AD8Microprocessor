# Task-02: Check xsim runs SystemVerilog and UVM

Vivado version: 2024.2. Result: xsim runs both SystemVerilog and UVM 1.2, so it's my main simulator (D-01).

## What I ran
All from the Vivado 2024.2 Tcl Shell, in a scratch folder outside the repo (commands need `exec` in front there).

1. A one-line SystemVerilog module with `initial $display(...)`: compiled, elaborated and ran.
2. The same module with a typo'd signal name: `xelab` caught it, not `xvlog`.
3. A UVM hello-world (one test class extending `uvm_test`, started with `run_test`): ran with `UVM_ERROR : 0`.
4. Same, without `-L uvm`: `xvlog` failed on the `import uvm_pkg::*` line.
5. Same, with `uvm_info` changed to `uvm_error`: summary showed `UVM_ERROR : 1`, but xsim still exited normally.

The UVM hello-world stays on my PC as a quick setup check. It's not in the repo.

## Commands
```
xvlog -sv file.sv -L uvm
xelab top -s snapshot_name -L uvm
xsim snapshot_name -R
```
`-L uvm` is only needed for UVM code. `-s` names the snapshot, `-R` runs to the end and exits.
