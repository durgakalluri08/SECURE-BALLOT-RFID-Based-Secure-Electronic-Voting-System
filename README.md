# SecureBallot: RFID-Based Electronic Voting Prototype

An educational embedded-systems project for the **NXP LPC2148 (ARM7TDMI-S)**. The planned prototype demonstrates RFID identification, keypad PIN entry, LCD prompts, RTC-based scheduling, EEPROM persistence, and serial event logging.

> **Scope and safety:** This is a learning and hardware-integration prototype, not a secure or certified election system. Do not use it to conduct real elections or store real voter data. RFID cards and PINs are not strong identity proof, and a microcontroller prototype cannot provide the independent auditing, accessibility, tamper resistance, or legal assurance required for public elections.

## Project status

This repository is being built incrementally. The initial focus is a clear, testable design before adding hardware-dependent code.

1. **Foundation** — define scope, repository layout, and test approach.
2. **Hardware and memory design** — confirm LPC2148 pin multiplexing, peripheral connections, and EEPROM record layout.
3. **Drivers** — implement and test UART/RFID, I²C/EEPROM, LCD, keypad, and RTC modules individually.
4. **Application flows** — add officer setup and voter demonstration flows with explicit state transitions.
5. **Verification** — test invalid credentials, duplicate attempts, EEPROM boundaries, scheduling, and power-cycle behavior in simulation and on a bench setup.

## Planned layout

```text
include/       Shared types, configuration, and module interfaces
src/drivers/   Peripheral drivers
src/app/       Application state and demonstration flows
tests/         Host-side tests for logic that does not require hardware
docs/          Wiring, memory map, build notes, and test procedure
```

The layout may be adjusted to match the selected Keil µVision project and available LPC2148 toolchain.

## Hardware target

The intended target is LPC2148 ARM7 with an RFID reader, keypad, character LCD, RTC, and I²C EEPROM. The exact module models and pin assignments are **not finalized**. LPC2148 pins are multiplexed, so verify each pin's alternate function and resolve conflicts before wiring or coding against a pin map.

## Build and test

No build configuration or automated tests are present yet. Build instructions will be added after the compiler, board/simulator setup, and exact peripheral modules are confirmed. Logic that can be separated from memory-mapped hardware should get host-side tests; peripheral behavior should be checked in simulation and on hardware where available.

## Contributions

Keep changes focused and document the hardware and test setup for any driver or behavior change. Never include real voter information, card identifiers, or PINs in source code, logs, screenshots, or test fixtures.
