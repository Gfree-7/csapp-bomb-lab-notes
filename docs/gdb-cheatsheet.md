# GDB Cheatsheet for Bomb Lab

```gdb
set pagination off
break phase_1
break explode_bomb
run psol.txt
disas phase_1
x/s 0x403150
x/24dw 0x405330
kill
quit
```

`run psol.txt` passes a filename as an argument. `run < input.txt` redirects standard input.
