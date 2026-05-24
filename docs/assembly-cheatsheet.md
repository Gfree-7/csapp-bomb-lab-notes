# Assembly Cheatsheet for Bomb Lab

| Instruction | Meaning |
|---|---|
| `mov A,B` | copy A to B |
| `lea A,B` | compute address/expression |
| `cmp A,B` | compare B-A |
| `test A,A` | test whether A is zero |
| `je`/`jne` | jump if equal / not equal |
| `jg`/`jl` | signed greater / less |
| `ja`/`jbe` | unsigned above / below-or-equal |
| `call`/`ret` | call / return |
| `and $0xf,%edx` | keep low 4 bits |

Function arguments on x86-64 Linux: `rdi, rsi, rdx, rcx, r8, r9`.
