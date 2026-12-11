# Decisions

## D-01: Simulator
Decided Dec 10, 2026 (Task-02).

Vivado 2024.2 xsim is the main simulator. EDA Playground with a commercial simulator is a cross-check at milestones, first at Task-21.

Why: xsim ran a UVM 1.2 hello-world on my laptop with 0 errors, and a planted `uvm_error` was counted (UVM_ERROR: 1). It's free and already installed, and I don't have Cadence or Synopsys access.

Limits found: `randc` wider than 8 bits is treated as `rand`. xsim exits normally even when UVM_ERROR > 0, so scripts must check the report summary.
