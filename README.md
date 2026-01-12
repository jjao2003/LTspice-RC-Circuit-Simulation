# LTspice Exercise 2: R-C Circuit Transient Analysis

This repository contains an LTspice simulation of a basic Resistor-Capacitor (R-C) low-pass circuit subjected to a pulse waveform.

## Circuit Description
The circuit consists of a voltage pulse source, a series resistor, and a shunt capacitor. It demonstrates the charging and discharging characteristics of a capacitor (RC time constant).

### Components
- **V1 (Voltage Source):** PULSE(0V 5V 0s 1ns 1ns 10ms 20ms 10)
- **R1 (Resistor):** 1kΩ
- **C1 (Capacitor):** 1µF

### Time Constant Calculation
The time constant ($\tau$) for this circuit is:
$$\tau = R \times C = 1000\Omega \times 1\mu F = 1ms$$

## Simulation Results
The simulation is set to run for 200ms (`.tran 200m`).

![Simulation Waveform](images/LTSpice_Exercise_2_R-C_Circuit_Screenshot.png)

### Observations
- **Green Trace (Vin):** A 5V square wave with a 20ms period (50% duty cycle).
- **Blue Trace (Vout):** The voltage across the capacitor. 
- You can observe the exponential rise and fall. Since the pulse width (10ms) is much greater than $5\tau$ (5ms), the capacitor reaches a full charge of 5V before the pulse drops.
