
## Library Types and Roles

There are two types of libraries used in the VLSI flow - technology and physical libraries.
### Technology Library

Also known as the timing library.

**Content:**
- Functionality (Boolean logic of pins)
- Timing (cell delay, output slew tables)
- Power (dynamic/leakage)
- Area
- Constraints (setup/hold for sequential cells)

**Format:** 
- Liberty (**.lib**)
	- Data stored as name-value pairs (attributes)
	- Data is organized as a hierarchy of groups
		- Top level contains the header which contains PVT conditions, scaling factors, units, all information that are valid for cells/pins/arcs
		- Next we have a list of cells
			- Cell contains area, cell leakage power and list of pins
		- Pins contains
			- Direction
			- Capacitance
			- Functionality (for output pins)
			- List of timing arcs for timing analysis
			- List of power arcs for power analysis
- ASCII files - Human-readable

### Physical Library

**Content:**
- Abstract layout: pin locations, cell width/height
- Technology data: layer stack, resistance/capacitance per square

**Format:** 
- Library Exchange Format (**.lef**)
- ASCII files 

### Why Libraries Matter

- Raise abstraction
	- Work at cell level, not transistors which reduces design time and effort
	- Reduce the chances of errors within the cells
- Distribute cost over many chips (1 library → many designs)
- Enable fast analysis vs SPICE (100–1000× faster)

---

## Creating a Library

Library characterization: process of creating the library (at the foundry or design house)

A library should have the following characteristics:
- Speed and accuracy: Faster than a SPICE simulation but still accurate information on power, timing etc.
- Robustness: Not dependent on the instantiation details of the cell
- Portability
- Variety and Uniformity - Multiple cells for same function,
	- **Size Variation** (1x/2x/4x etc)
		- Most common size change: Uniform height but variable width so layout is easier (because row height does not change)
	- **Flavours**
		- Low power
		- High performance
		- High density
		- Low-VT (voltage threshold)
		- High-VT 
### Characterization Flow

1. Design cell optimally (PPA) and verify (functionality)
2. SPICE simulation at the transistor level (transistor models retrieved from PDK)  
3. Extract delay, slew, voltage, capacitance, power etc  
4. Build abstract models for the cells → write Liberty `.lib`

### 2.2 PVT Corners

- Process: slow/typical/fast
- Voltage: min/typ/max
- Temperature: e.g., -40°C, 25°C, 125°C
- Separate .lib per corner; STA checks MMMC scenarios.

### Timing Arcs

Each timing arc has a:
- Start pin (A)
- End pin (Z)
- Timing arc is specified on the end pin
- Start pin is specified using the attribute **related_pin**
- Two types of timing arcs:
	- Delay arc
	- Constraint arc (setup/hold)
- Attributes in a timing arc:
	- Slew - Time for a signal to transition from lower threshold percentage (LTP) to upper threshold percentage (UTP) (e.g., 10→90%). Thresholds are defined in the header
		- Rise slew / Rise transition time / Rise time: Time taken to reach from LTP -> UTP
		- Fall slew / Fall transition time / Fall time: Time taken to reach from UTP -> LTP
	- Delay - Time for the change in input to propagate to the output
		- Delay can depend on the direction of transition (rising/falling)
			- Rise delay / Cell rise: Output rising
			- Fall delay / Cell fall: Output falling
		- Predefined threshold points on the input waveform and the output waveform
			- Input Rise Threshold Percentage (IRTP)
			- Input Fall Threshold Percentage (IFTP)
			- Output Rise Threshold Percentage (ORTP)
			- Output Fall Threshold Percentage (OFTP)
		- Delay - Time between the input waveform to cross IRTP/IFTP and output waveform to cross ORTP/OFTP

```
u_table_template(index_1){
	variable_1: input_net_transition; # slew
	variable_2: total_output_net_capacitance; # load
	index_1("10 20 30"); # 3 entries
	index_2("1.2, 5.0, 15.0, 37.5"); # 4 entries
}

pin(Z){
	direction: output;
	...
	timing() {
		related_pin: "A";
		timing_sense: positive_unate;
		cell_rise(index_1) {
			values( " 4, 5, 7, 12, ... # 3x4 table
			"
			)
		}
	}
}
```



In general the delay (D) and the output slew ($S_{OUT}$) of a given timing arc depend on:
- Input slew ($S_{IN}$)
- Output Load ($C_L$)
- $D = f(S_{IN}, C_L)$
- $S_{OUT} = g(S_{IN}, C_L)$
This relationship (f and g) maybe non-linear hence they are modeled approximately as two dimensional discrete points tables, Intermediate values are interpolated from closest match. This is known as the Non-Linear Delay Model (**NLDM**)

![[Pasted image 20260103211053.png]]


**CCS/ECS (Current Source Models):**
- CCS - Composite Current Source Model
- ECS - Effective Current Source Model
- More accurate than NLDM at advanced nodes (accounts for RC, Miller coupling)
- Preferred at 7nm/5nm; NLDM sufficient at older nodes

### Setup/Hold Modeling

- Setup: minimum time data must be stable before clock edge
- Hold: minimum time data must be stable after clock edge
- Depends on the data slew and clock slew
- Modeled as 2-D discrete points tables

Consider a flip-flop with data pin (D) and clock pin (CP)

```
u_table_template(index_1){
	variable_1: constrained_pin_transition;
	variable_2: related_pin_transition;
	index_1("10 20 30"); # 3 entries
	index_2("10, 20, 30, 40"); # 4 entries
}

pin(D){
	timing() {
		related_pin: "CP";
		timing_type: setup_rising;
		rise_constraint(index_1) {
			values( " 4, 5, 7, 12, ... # 3x4 table
			"
			)
		}
	}
}
```

# Technology Mapping

##  Inputs

- Technology libraries (.lib): functions with sizes (1x/2x/4x), flavors (LVT/HVT)
- Unmapped netlist: generic gates (AND/OR/XOR) with no transistor realization
- Constraints (.sdc): clocks, I/O delays, exceptions

##  Objectives
 
- Minimize area
- Minimize delay,
- Minimize power 
- effort-dependent??

## Output

- Mapped netlist that is **functionally equivalent** to unmapped netlist

---

## Multiple Valid Mappings (PPA Trade-offs)

Same logic function can have many implementations due to standard cell variants:

- Min-area: small cells, higher delay
- Min-delay: large cells, higher area/power
- Min-power: HVT cells, longer delay

---

## Mapping Approaches

### Structural Mapping

- Represent library and netlist in base functions (e.g., NAND, INV)
- Structurally match portions to cells; find min-cost cover
- Fast but may miss matches (same Boolean function has many structures)

### Boolean Mapping

- Functional comparison (BDDs/Boolean equivalence) between netlist portions and cells
- Canonical representations catch all matches independent of structure
- Preferred in modern tools for accuracy