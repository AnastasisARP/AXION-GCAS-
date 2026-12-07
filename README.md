# AXION

**AXION** is a domain-specific, compiled programming language targeting bare-metal **ARM Cortex-M4**, designed for deterministic fly-by-wire flight control logic aligned with **DO-178C DAL-A** engineering practices.

> **Alignment, not certification:** AXION is an independent engineering project and has not undergone formal certification with any aviation authority.

**Sole Developer:** Anastasios Arapisonoglou

---

## Closed-Loop Flight Demo (DARPA AeroBench F-16)

![AXION F-16 GCAS Dive Recovery](axion_flight.gif)

* **Scenario:** Ground Collision Avoidance System (GCAS) recovery from a $-63^\circ$ nose-down dive at $6,200\text{ ft}$ and $540\text{ ft/sec}$.
* **Execution:** Flight control laws written in AXION, compiled to bare-metal ARM Cortex-M4 machine code (`.elf`/`.bin`), and executed in closed loop via Unicorn CPU emulation against the nonlinear 6-DOF DARPA AeroBench F-16 model.
* **Result:** Clean ~4.88 g pull-up with zero lateral coupling ($\phi, \beta$ locked) and deterministic transition from `Pull` to `Cruise`.

---

## High-Level Architecture

```text
AXION Source (.axn)
        │
        ▼
Frontend & Static Verification
        │
        ▼
LLVM IR Backend  ──►  clang (--target=thumbv7em-none-eabi)
        │
        ▼
ARM GNU Toolchain (arm-none-eabi-gcc / -as / -ld)
        │
        ▼
Bare-Metal Cortex-M4 Binary (.elf / .bin)
        │
        ▼
Closed-Loop Emulation (Unicorn + AeroBench F-16)
