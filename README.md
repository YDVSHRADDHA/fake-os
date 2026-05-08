# fake-os
A JavaScript-based operating system simulation built to explore shells, filesystems, processes, and system architecture before moving into low-level kernel development.
-------------------------------------------------------------------------------------------------------------------------------------
A high-level operating system simulation built in JavaScript.

This project is the starting point of a long-term journey into operating systems, system architecture, process management, filesystems, shells, and eventually low-level kernel development in C.

The goal is not to immediately build a real kernel.  
The goal is to understand how operating systems work by recreating their core concepts step by step.

---

# Vision

Most operating systems feel magical until you start rebuilding the pieces yourself.

Fake OS is an experimental JavaScript-based operating system simulation that explores:

- terminal systems
- command parsing
- virtual filesystems
- process scheduling
- package management
- system architecture
- window management
- shell environments
- app lifecycle management

This project starts at a high level and gradually moves closer to real operating system engineering.

Eventually, parts of the project may transition into lower-level implementations using C and custom kernel components.

---

# Current Stage

Early experimental phase.

The initial objective is to build a terminal-based environment that behaves like a simplified operating system.

---

# Planned Features

## Terminal / Shell
- command parser
- shell environment
- aliases
- command history
- piping
- scripting support

## Virtual Filesystem
- folders and files
- path resolution
- permissions
- virtual storage
- mount system simulation

## Process System
- process manager
- PID system
- process states
- scheduler simulation
- task switching

## Package Management
- install/remove packages
- dependency graph
- app registry
- update system

## Desktop Environment (Future)
- window manager
- GUI applications
- event system
- notifications
- multitasking UI

## Networking (Future)
- simulated networking stack
- sockets
- local services
- HTTP layer experimentation

## Kernel Transition (Long-Term)
Future versions may include:
- low-level modules in C
- memory management experiments
- boot process exploration
- real kernel prototypes

---

# Tech Stack

## Current
- JavaScript
- Node.js

## Planned
- TypeScript
- Electron
- C
- WebAssembly
- Rust (possibly)

---

# Why This Exists

Operating systems are one of the most important layers in computing, but they are often treated as inaccessible.

This project exists to:
- learn systems engineering publicly
- experiment with OS concepts
- document the learning process
- gradually move from high-level architecture to low-level systems programming

---

# Philosophy

Start simple.

Understand concepts first.  
Understand complexity later.

A simulated operating system still teaches real architecture.

---

# Roadmap

## Phase 1
- basic terminal
- command parser
- filesystem simulation

## Phase 2
- process management
- scheduler simulation
- shell improvements

## Phase 3
- package system
- app runtime
- permissions system

## Phase 4
- GUI experiments
- desktop environment
- window manager

## Phase 5
- low-level systems programming
- C modules
- kernel experiments

---

# Example Goals

```bash
help
ls
cd /home
mkdir projects
touch notes.txt
cat notes.txt
ps
kill 2
install editor
run editor
```

---

# Long-Term Goal

To evolve from a JavaScript operating system simulation into deeper systems programming and eventually real low-level OS development.

This is only the beginning.

---

# Status

Work in progress.

Everything will probably break.

---

# License

MIT
