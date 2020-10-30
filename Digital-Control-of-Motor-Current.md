This page will contain instructions for modifying a QLA board to enable digital current control on the FPGA, rather than via analog hardware.

# Block diagrams

## Block diagram of original circuit with analog motor current control

## Block diagram of new circuit with digital motor current control



# Step-by-step instructions

## Breaking the analog loop
Breaking analog  control loop:
1)	Remove R46
2)	Short R47
3)	Replace C74 (100nF) by 191kOhm (if SMD resistor available) 
OR 
Remove C74 (100nF) and insert 191kOhm between pin1 & pin3 of the OPAMP U38A (if THT resistor available)!
Choose 1 way.
4)	Insert 191kOhm from U38A pin4 (non-inverting terminal) to U39A pin 4 (non-inverting terminal), best done on the backside

## Adapting motor feedback filter cut-off frequency to 40kHz:
1)	Replace R54 by 39Ohm
2)	Replace R55 by 39Ohm




