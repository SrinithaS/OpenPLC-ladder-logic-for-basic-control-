# EX 2: OpenPLC Ladder Logic for Basic Control

## Aim
To implement NO/NC contacts, AND/OR logic, latch control and a simple motor permissive rung in OpenPLC Ladder Logic.

## Learning Objectives
- Create Boolean variables and location mappings.
- Build AND and OR logic.
- Use a Start/Stop latch.
- Understand normally-open and normally-closed contacts.

## Required Components / Software
- PC with OpenPLC
- OpenPLC Editor/Runtime
- Optional digital I/O trainer or simulator

## Theory
Ladder Logic represents control relationships using contacts and coils. The same Boolean rules used in relay logic can be modeled in a soft PLC.

A latch/selfhold circuit is common in industrial motor-start applications, but real machinery additionally requires safety circuits, interlocks and appropriately rated hardware.

## Connection / Tag Table

| Point | Connection / Tag | Purpose |
|---|---|---|
| START | Input `%IX0.0` | START |
| STOP | NO contact Input `%IX0.1` | MOTOR |
| PERMISSIVE | Input `%IX0.2` | Coil Safety/interlock condition |
| MOTOR | Output `%QX0.0` | |

## Procedure
1. Create variables START, STOP, PERMISSIVE and MOTOR.
2. Build the following self-hold logic.
3. Compile and run the project.
4. Test start, stop and permissive behavior.
5. Add an interlock that prevents MOTOR when PERMISSIVE is false.

## Program / Logic

### Ladder Concept

**Rung 1 – Start/Stop latch**

```text
STOP       START        MOTOR
---[/]--------+--[ ]--------( )---
              |
              +--[ MOTOR ]--|
```

**Rung 2 – Permissive**

```text
PERMISSIVE            MOTOR_ENABLE
---[ ]--------------------( )--------
```

Use the variable/address mapping supplied by your selected OpenPLC target.

## Expected Output

- START while STOP is healthy -> MOTOR latches ON.
- STOP activated -> MOTOR OFF.
- PERMISSIVE false -> output must remain OFF.

## Practical Implementation / Results

### 1. Ladder Logic Implementation

<img width="1000" height="513" alt="download" src="https://github.com/user-attachments/assets/3c906fe1-7414-484e-81c6-0c8958a44914" />

### 2. Input/Output Verification

<img width="1000" height="468" alt="download" src="https://github.com/user-attachments/assets/26a52273-a72b-4158-9c7b-31a85a47ace9" />


## Result
A basic OpenPLC ladder control with start/stop and permissive logic is implemented and tested.
