# MPX — A 32-bit x86 Operating System Kernel

> A multi-programming operating system kernel written from the ground up in C and x86 assembly, built over a semester for **CS 450: Operating Systems** at West Virginia University.

MPX (*MultiProgramming eXecutive*) is a standalone, freestanding kernel that boots directly on 32-bit x86 hardware (i686) inside a QEMU virtual machine. With no underlying OS to rely on, the project implements its own C runtime, hardware drivers, process scheduler, memory manager, and interactive command shell — communicating with the user entirely over a serial port.

> 🔒 **About the source code**
> This is a **showcase** of the project (overview, architecture, and my contributions). The **full source code is kept in a private repository** to respect West Virginia University's academic-integrity policy, since this is graded coursework that future students may be assigned.
> **Recruiters and reviewers:** I'm happy to grant read access to the private code repository on request — please reach out and I'll add you as a collaborator.

---

## Table of Contents
- [Highlights](#highlights)
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Boot Sequence](#boot-sequence)
- [Building & Running](#building--running)
- [Project Structure](#project-structure)
- [My Contributions](#my-contributions)
- [Team](#team)

---

## Highlights

- 🧠 **Freestanding kernel** — no host OS, no standard library; even `strlen`, `memcpy`, and `atoi` are implemented from scratch.
- ⚙️ **Preemptive-style process management** — a Process Control Block (PCB) system with ready/blocked queues, priorities, and suspend/resume.
- 🔀 **Context switching** via a custom system-call interrupt (`int 0x60`) bridging user space and kernel space.
- 💾 **Custom heap allocator** — a first-fit Memory Control Block (MCB) manager backing `allocate_memory` / `free_memory`.
- 🖥️ **Interactive serial shell** — an original command handler with nested menus, ANSI colors, and a custom startup screen.
- 🕒 **Real-time clock driver** reading/writing the hardware RTC for date, time, and alarms.
- 📡 **Interrupt-driven serial I/O** with an I/O scheduler (module R6), replacing earlier polling-based I/O.

## Features

The system presents an interactive shell over COM1. Top-level commands:

| Command | Description |
|---------|-------------|
| `help` | List all available commands |
| `rtc` | Enter the Real-Time Clock submenu |
| `pcb` | Enter the Process Control Block submenu |
| `mcb` | Enter the Memory Control Block submenu |
| `version` | Show the current module and compilation date |
| `clear` | Clear the terminal history |
| `shutdown` | Gracefully tear down all processes and halt |

<details>
<summary><b>RTC submenu</b></summary>

- `settime` (hh:mm:ss), `setdate` (mm/dd/yy)
- `gettime`, `getdate`
- `alarm` — set a time-based alarm with a custom message
</details>

<details>
<summary><b>PCB submenu</b></summary>

- `loadr3`, `loadr3suspended`, `loadr3custom` — load test processes (optionally suspended / with custom priority)
- `deletepcb`, `blockpcb`, `unblockpcb`, `suspendpcb`
- `setpriority` — change a process's scheduling priority
- `showall`, `showpcb`, `showready`, `showblocked`
</details>

<details>
<summary><b>MCB submenu</b></summary>

- `showallocated` — list allocated memory blocks
- `showfree` — list free memory blocks
</details>

The kernel greets you with a custom startup screen on boot:

```
         _______
        | . . . |
        |  ---  |   Hello, Human.
        |_______|   Initializing system...
       /         \
      |  O     O  |
     /|    ___    |\
    (_|   (___)   |_)
      |___________|
   || Welcome to Group 437 MPX Systems ||
```

## Architecture

MPX is organized into three execution domains, mirroring how a real OS separates privilege:

```
┌──────────────────────────────────────────────────────────┐
│  USER SPACE                                                │
│  Command handler · RTC/PCB/MCB menus · test processes      │
└───────────────────────────┬──────────────────────────────┘
                            │  sys_req()  →  int 0x60
┌───────────────────────────▼──────────────────────────────┐
│  KERNEL SPACE                                              │
│  System-call ISR · PCB scheduler · context switching ·     │
│  serial & RTC drivers · GDT/IDT/PIC setup                  │
└───────────────────────────┬──────────────────────────────┘
                            │
┌───────────────────────────▼──────────────────────────────┐
│  SHARED RUNTIME                                            │
│  Freestanding libc subset · MCB heap allocator             │
└──────────────────────────────────────────────────────────┘
```

Modules were developed incrementally across the semester (**R1–R6**):

| Module | Focus |
|:------:|-------|
| **R1** | Command handler, serial I/O, RTC date/time, `version`/`help`/`shutdown` |
| **R2** | Process Control Blocks — allocation, queues, priorities, suspend/resume |
| **R3** | System calls & ISR (`int 0x60`), `IDLE`/`EXIT`, loadable R3 processes |
| **R4** | Process dispatching from `kmain`, the idle process, and alarms |
| **R5** | Custom heap: `initialize_heap`, `allocate_memory`, `free_memory`, MCB views |
| **R6** | Interrupt-driven serial I/O with an I/O scheduler |

## Tech Stack

- **Languages:** C (freestanding/`-ffreestanding`) and x86 (NASM) assembly
- **Target:** 32-bit x86 (i686), bare metal
- **Toolchain:** `clang`, `nasm`, an `i686` cross-linker (`ld`), `make`
- **Runtime/Emulator:** QEMU (`qemu-system-x86`)
- **Debugging:** GDB over QEMU's serial/GDB stub

## Boot Sequence

On startup, `kmain()` brings the machine up in a deliberate order before handing control to the shell:

1. Initialize **serial I/O** (so the system can print anything at all)
2. Load the **Global Descriptor Table** (memory segments)
3. Load the **Interrupt Descriptor Table**, then disable interrupts
4. Install **IRQ** routines and initialize the **PIC**
5. Re-enable interrupts and initialize **virtual memory**
6. Initialize the **heap** and register the allocator
7. Create the **command handler** (highest priority) and **idle** (lowest priority) processes
8. Dispatch to the scheduler — the shell takes over

## Building & Running

> MPX targets a Linux toolchain. On Windows, use **WSL** or a Linux VM.

```bash
# Install dependencies (Debian/Ubuntu)
sudo apt update
sudo apt install -y clang make nasm git binutils-i686-linux-gnu qemu-system-x86 gdb

# Build the kernel
make            # produces kernel.bin

# Run it in QEMU
./mpx.sh

# Regenerate object/dependency lists after adding source files
make deps

# Clean build artifacts
make clean
```

## Project Structure

```
.
├── kernel/        # Kernel-space: scheduler, drivers, ISRs, context switching
│   ├── kmain.c            # Boot sequence & process dispatch
│   ├── pcb.c             # Process Control Block management
│   ├── context.c         # Context switching
│   ├── serial.c          # Interrupt-driven serial driver
│   ├── rtc.c             # Real-time clock driver
│   └── *.s               # Assembly: core boot, system-call & serial ISRs
├── user/          # User-space: shell, menus, test processes
│   ├── comhand.c         # Command handler (the shell)
│   ├── pcb_handler.c / pcb_menu.c
│   ├── mcb_handler.c
│   ├── rtc_handler.c / alarm.c
│   └── help.c / version.c
├── lib/           # Shared freestanding runtime + heap allocator
│   ├── string.c / ctype.c / stdlib.c / core.c
│   └── mcb.c             # Memory Control Block heap manager
├── include/       # Headers (standard subset + mpx/* kernel headers)
├── make/          # Build configuration (CFLAGS, LDFLAGS, linker script, deps)
├── doc/           # User's & Programmer's manuals, setup & reference docs
└── Makefile
```

## My Contributions

*Ahmad Bilal Haidaree* — selected work across the six modules:

- **Command shell (R1):** designed and implemented the core `comhand()` command handler, the `shutdown` flow, and the `help` system.
- **Process management (R2/R3):** `pcb_find`, create/delete PCB, "show all," the R3 process loaders (`loadr3`, `loadr3suspended`), and `pcb_handler` logic.
- **Memory manager (R5):** `initialize_heap`, plus the "show allocated" and "show free" memory views; implemented bonus features.
- **Serial driver (R6):** `serial_open` and `serial_close` for the interrupt-driven I/O system.
- Maintained the `version`/`help` output and contributed to the User's and Programmer's manuals throughout.

> This was a four-person team project; the work above reflects my primary areas. See [Team](#team) for everyone's roles.

## Team

**Group 437 — WVU CS 450**

- Kumail Abbas
- **Ahmad Bilal Haidaree**
- Luke Graham
- Arjun Vijay

---

<sub>Built for educational purposes as part of WVU's CS 450 course. Full source code available privately on request.</sub>
