
## Role of Constraints

- Constraints are written by designers to encode requirements tools cannot infer.
- Synthesis strives to meet constraints (if a RTL statement has multiple realizations in the netlist, the synthesis tool chooses the appropriate realization depending on these constraints); STA verifies if they are met.

![[constraints.excalidraw]]

- Format: ASCII `.sdc` (TCL syntax) with commands that reference design objects.

---

## Clock Constraints

### Primary and Generated Clocks

- These are the two types of clock sources
- Primary: `create_clock -name CLK -period 10 -waveform {0 4} [get_ports clk_in]` (waveform independent of other clock sources in that design)
	- `-waveform`: time when the clock edge occur starting from rise-edge
- Generated: `create_generated_clock -name GCLK -divide_by 2 -source [get_pins U1/clk] [get_pins U2/gclk]` (depends on other clock sources)
- The time units are derived by the tool along with the technology library, else there is a `set_unit` command to explicitly define the units

### Latency and Uncertainty

- Source latency (external), network latency (internal)
  - `set_clock_latency -source 5 [get_clocks CLK]`
  - `set_clock_latency 10 [get_clocks CLK]`
- Uncertainty (jitter+skew+margins): pessimistic
  - Setup: subtract from required time; Hold: add to required time
  - `set_clock_uncertainty -setup 20 [get_clocks CLK]`
  - `set_clock_uncertainty -hold 15 [get_clocks CLK]`

### Clock Transition

- Models finite clock slew; affects FF setup/hold
  - `set_clock_transition 10 [get_clocks CLK]`

---

## I/O Constraints

### Input Delay and Transition

- `set_input_delay <val> -clock CLK [get_ports IN]`
  - External FF clk→q + external comb delay + wire
- Slew: `set_input_transition <val> [get_ports IN]` or more accurate `set_driving_cell -lib_cell <cell> [get_ports IN]`

### Output Delay and Load

- `set_output_delay <val> -clock CLK [get_ports OUT]`
  - Derivation (setup): wire − external clock delay + external setup
- Load: `set_load <cap> [get_ports OUT]` (wire + pin capacitance)

### Virtual FF Model

- STA assumes ideal FF at output ports (setup/hold=0)
- `set_output_delay` encodes external FF constraints equivalently

---

## Timing Exceptions

### False Path

- Disable timing analysis along functional non-propagating paths
  - `set_false_path -from [get_pins FF1/Q] -to [get_pins FF2/D]`

### Multi-Cycle Path

- Allow N cycles for data propagation
  - `set_multi_cycle_path N -setup -from <start> -to <end>`
  - `set_multi_cycle_path N-1 -hold -from <start> -to <end>`

### Case Analysis (Mode-specific)

- Force signals for mode SDCs: `set_case_analysis 1 [get_ports scan_enable]`

# Timing-Driven Optimization

## Flow Overview

1. Run STA → identify critical/near-critical paths
2. If slack < target → optimize
3. Apply transformations (iteratively)
4. Incremental STA on affected cones
5. Stop when timing target met or no improvement
6. Area recovery on non-critical paths

Slack target > 0 before physical design (unknown wire delays) → margin (e.g., 100ps). After P&R, target can be 0.

---

## 2. Transformations

### 2.1 Resizing (Gate Sizing)

- Upsize: faster, lower output slew; higher area/power; higher input cap (hurts driver)
- Downsize: smaller, lower input cap; higher delay/output slew
- Balance fan-in vs fan-out effects; iterate

### 2.2 Restructuring / Rewiring

- Move late-arriving signals closer to outputs
- Symmetric gates: reorder inputs; Asymmetric: Shannon expansion → MUX with cofactors
- Improves critical arrival; increases area (extra MUX, cofactors)

### 2.3 Fan-out Optimization (Buffering)

- High fan-out nets → high load
- Insert buffers to isolate critical sinks or build buffer trees
- Fix max transition/cap violations and improve critical path delay

### 2.4 Retiming

- Move FFs to balance logic across stages
- May add FFs; preserves functional behavior (cycle shift)
- Improves f_max; area/power increase from extra FFs

### 2.5 Area Recovery

- After timing met, downsize non-critical cells to reduce area/power within slack budget