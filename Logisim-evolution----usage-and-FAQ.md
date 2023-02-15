# Description of menu bars

### Main menu bar
[[MenuBar_Logisim.png]]

1. Poke tool : allows to modify values in the circuit (mainly for simulation mode)
2. Select : allows to select and modify an element, and to draw wires/buses
3. Text : allows to write text
4. Input PIN
5. Output PIN
6. NOT gate
7. AND gate
8. OR gate
9. Show circuits and libraries in the project tab
10. Show the simulation hierarchy of the project in the project tab
11. Modify the content of the current circuit
12. Modify the symbol of the current circuit

### Toolbar in mode "Circuit and libraries" (9.)
[[MenuBar_Logisim2.png]]

a. Add a circuit
b. Move a circuit higher
c. Move a circuit lower
d. Remove a circuit

### Toolbar in mode "Simulation hierarchy" (10.)
[[MenuBar_Logisim3.png]]

a. Activate/deactivate simulation (signal propagation)
b. ???
c. Activate/deactivate continuous ticks (at the frequency specified in _Simulate->Tick Frequency_)
d. Move simulation one tick forward
e. Move simulation one period forward or half a period of the 'mainclk' clock (selection of the step in the _Project->Options_ menu, _Simulation_ tab, _"Duration of main tick (F2)"_)

# Frequently Asked Questions
## Simulation Mode

### When I change the status of the inputs with the Poke (1.) tools, the wires do not change color
One has to check that the simulation is active: menu _Simulate->Simulation enabled_
If necessary, reset the simulation: menu _Simulate->Reset simulation_

### The simulation stops by itself
Check that the circuit you are trying to simulate does not contain one of this components: VHDL entity, Port I/O, Reptar Local Bus

### When simulating, the sub-circuit does not have the correct input/output values
Since the circuit could be used at multiple levels, it is necessary to access it respecting these levels, that is:
- either moving to "Hierarchy simulation" (10.) and double-clicking on the desired circuit
- or, from the main circuit, with the Poke tool (1.), double-clicking the lens of the subsequent sub-circuit, until the desired circuit is reached

### Transistor behavior
Logisim-evolution has the correct digital behavior. Note that the model is a simplified digital model of transistors for specific digital purposes. There are many uses of transistors that the simulation does not handle.

In digital usage, N-Type transistors can drive the output to `0`, but cannot drive the output to `1`.  
A P-Type transistor can drive the output to `1`, but cannot drive it to `0`.  
-- @davidhutchens in #1295