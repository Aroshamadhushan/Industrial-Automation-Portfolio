# Industrial Automation Portfolio

A collection of my practical pneumatic control circuits and PLC ladder logic simulations.

## Tools Used
- Festo FluidSIM (Pneumatics)


---

## Project 01: Two-Hand Safety Press Circuit (Festo FluidSIM)

**Objective:**  
To ensure operator safety by requiring both push buttons to be pressed simultaneously to actuate the pneumatic cylinder.

**Components Used:**
- Double-acting cylinder
- 5/2-way directional control valve
- Two 3/2-way push button valves
- AND (Twin-pressure) logic valve

**Simulation:**  
![Two-Hand Safety Press Circuit](TwoHandSafetyPressCircuit.png)

## Project 02: Electro-Pneumatic Timed Clamping Circuit

An electro-pneumatic control circuit designed and simulated in **Festo FluidSIM** to actuate a double-acting cylinder with a pushbutton start (`SW1`), latching relay (`K1`), limit-switch feedback (`A1`), and an automatic 5-second return timer (`T1`).

## System Overview
- **Actuator:** Double-acting cylinder with position label `A1`
- **Directional Valve:** 5/2-way single-solenoid spring-return valve (`Y1`)
- **Control Logic (24V DC):**
  1. `SW1` (NO) energizes and latches relay `K1` through the `T1` NC reset path and `K1` holding contact.
  2. `K1` energizes solenoid `Y1`.
  3. Valve `Y1` shifts to `1 -> 4`, extending the cylinder (exhausting `2 -> 3`).
  4. Reaching `A1` enables timer `T1` (set to `5.0 s`).
  5. After `5.0 s`, `T1` NC opens to drop `K1`, de-energizing `Y1` so the spring returns the cylinder (`1 -> 2`).

## Simulation States

### Initial State
![Initial State](Initial.png)

### Active Extend (`K1` Latched, `Y1` Energized)
![Active Extend](energize.png)

### Timer Hold (`A1` Reached, `T1` Counting)
![Timer Hold](time.png)

## Verification Notes
- Confirm `T1` is set to `5.0 s` and `A1` stroke-range linkage is verified before capturing final assets.
- Export clean screenshots without popups, tooltips, or superimposed-line markers.

## Repository Contents
- `circuit/timed_clamping_5s.ct` — FluidSIM circuit file
- `assets/initial_state.png` — Clean schematic before simulation
- `assets/active_extend.png` — Latched `K1` and energized `Y1` state
- `assets/timer_hold.png` — `A1` triggered and `T1` timing state

