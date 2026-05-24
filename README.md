# 🧨 CS:APP Bomb Lab Notes

A beginner-friendly learning note for CS:APP Bomb Lab, focusing on GDB debugging, x86-64 assembly reading, and C-level reasoning.

> 中文完整版本请阅读：[README.zh-CN.md](README.zh-CN.md)

---

## About This Repository

This repository documents my learning process while completing the CS:APP Bomb Lab for the first time.

The goal of this note is not to provide copy-paste answers, but to explain how to:

- understand the files generated after extracting `bombk.tar`;
- distinguish between `bomb.c` and the binary executable `bomb`;
- use GDB to debug a binary program safely;
- set breakpoints before `explode_bomb`;
- read common x86-64 assembly patterns;
- translate assembly code back into C-like logic;
- understand common Bomb Lab patterns such as string comparison, loops, switch jump tables, recursion, linked lists, and binary trees.

The full tutorial is written from the perspective of a beginner who is doing the lab for the first time. It explains not only what commands to use, but also why those commands are useful.

---

## Repository Structure

```text
.
├── README.md
├── README.zh-CN.md
├── images/
│   ├── bomb_execution_flow.png
│   ├── gdb_safe_workflow.png
│   ├── phase_pattern_map.png
│   ├── phase4_binary_path.png
│   ├── phase6_linked_list.png
│   └── secret_phase_tree.png
├── docs/
│   ├── assembly-cheatsheet.md
│   └── gdb-cheatsheet.md
└── .gitignore
```

---

## Visual Overview

### Bomb Execution Flow

Each phase reads one line of input. If the input is correct, the program enters the next phase. If the input is wrong, it reaches `explode_bomb`.

![Bomb execution flow](images/bomb_execution_flow.png)

### Safe GDB Workflow

A safer workflow is to analyze the assembly first, set a breakpoint at `explode_bomb`, and avoid blindly guessing inputs on the school server.

![Safe GDB workflow](images/gdb_safe_workflow.png)

### Phase Pattern Map

The six public phases cover several classic assembly-reading patterns.

![Phase pattern map](images/phase_pattern_map.png)

---

## What You Can Learn

This note focuses on how common C-level constructs are represented in x86-64 assembly.

| C-level Concept | Assembly-level Pattern |
|---|---|
| `if / else` | `cmp` + conditional jumps |
| `for / while` loop | backward jumps |
| `switch` | jump table |
| function call | `call` + argument registers |
| local variables | stack offsets |
| struct fields | pointer offsets |
| recursion | repeated `call` + return-value encoding |
| linked list | node addresses + `next` pointers |
| binary tree | left/right child pointers + path encoding |

---

## Key Topics Covered in the Chinese Tutorial

The full Chinese tutorial explains:

- what `README`, `bomb.c`, and `bomb` are after extracting `bombk.tar`;
- why local Ubuntu testing and school server verification should be separated;
- how to create and maintain an answer file such as `psol.txt`;
- how to use GDB to disassemble functions and inspect memory;
- how to set a breakpoint at `explode_bomb` for safer debugging;
- how to read common x86-64 registers and instructions;
- how to translate assembly code into C-like pseudocode;
- how to recognize common Bomb Lab patterns phase by phase;
- how the secret phase is usually triggered through `phase_defused`;
- how binary tree path encoding works in `secret_phase`.

---

## Phase-by-Phase Pattern Summary

| Phase | Typical Pattern | Main Skill |
|---|---|---|
| Phase 1 | String comparison | Locate and inspect target strings |
| Phase 2 | Six-number recurrence | Read loops and numeric relations |
| Phase 3 | `sscanf` + jump table | Recover `switch` logic |
| Phase 4 | Recursive binary search | Understand midpoint calculation and path encoding |
| Phase 5 | Low 4-bit character mapping | Reverse array indexing with `input[i] & 0xf` |
| Phase 6 | Linked-list reordering | Inspect structs, pointers, and ordering constraints |
| Secret Phase | Binary tree search | Recover tree paths and return-value encoding |

---

## More Diagrams

### Phase 4: Binary Search Path Encoding

![Phase 4 binary path](images/phase4_binary_path.png)

### Phase 6: Linked List Reordering

![Phase 6 linked list](images/phase6_linked_list.png)

### Secret Phase: Binary Tree Path Encoding

![Secret phase tree](images/secret_phase_tree.png)

---

## Quick Reference

Two short reference notes are also included:

- [GDB Cheatsheet](docs/gdb-cheatsheet.md)
- [Assembly Cheatsheet](docs/assembly-cheatsheet.md)

They summarize frequently used GDB commands, x86-64 argument registers, and common instructions.

---

## Academic Integrity Notice

This repository is intended for learning and review.

Please do not upload or share:

- your course-provided `bomb` binary;
- `bombk.tar`;
- personal answer files such as `psol.txt` or `input.txt`;
- screenshots containing student ID, server IP, or private course information;
- full copy-paste solutions for a specific assigned bomb.

Different students usually receive different bombs, so the most valuable part of this lab is learning how to reason from assembly, not memorizing answers.

---

## Chinese Full Version

The full tutorial is written in Chinese:

👉 [README.zh-CN.md](README.zh-CN.md)

---

## License

This repository is for educational purposes only.
'@ | Set-Content -Path README.md -Encoding UTF8