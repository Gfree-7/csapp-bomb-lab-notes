# 🧨 CS:APP Bomb Lab 从零复盘：从 GDB 到汇编阅读

> 这是一篇面向第一次做 Bomb Lab 的学习笔记。重点不是公开某个炸弹的答案，而是记录如何理解二进制程序、如何用 GDB 安全调试、如何把汇编代码翻译回 C 语言逻辑。

![Bomb execution flow](images/bomb_execution_flow.png)

## ⚠️ 学术诚信说明

不同学校、不同同学的 Bomb 通常并不相同。本文建议作为**实验方法、调试流程和汇编阅读模式**参考，不建议直接公开或复制某个课程分配的完整答案。

如果你要把本文发布到 GitHub，建议不要上传：

- 学校分配的 `bomb` 二进制文件；
- `bombk.tar`；
- 完整答案文件；
- 包含学号、姓名、服务器 IP 的截图；
- 能直接对应到课程评分系统的敏感信息。

---

## 1. 这个实验到底要我们学什么？

Bomb Lab 表面上是在“拆炸弹”，实际上是在训练我们阅读机器级程序的能力。

我们要做的是：

```text
C 代码  --编译-->  二进制程序  --反汇编/调试-->  汇编代码  --人工理解-->  C 语言逻辑
```

以前写 C 语言时，我们从高级语法出发看程序。Bomb Lab 反过来要求我们从这些东西出发：寄存器、栈、内存地址、条件跳转、函数调用、指针偏移、链表和树的内存结构。

最终目标不是背答案，而是能够把下面这类汇编：

```asm
cmp    %edi,%ecx
jg     left
mov    $0x0,%eax
jl     right
ret
```

看成接近 C 语言的逻辑：

```c
if (mid > x) {
    // left branch
} else if (mid < x) {
    // right branch
} else {
    return 0;
}
```

---

## 2. 解压 `bombk.tar` 后的三个文件是什么？

通常老师会让我们执行：

```bash
tar -xvf bombk.tar
```

解压后可能得到：

```text
bombk/
├── bomb
├── bomb.c
└── README
```

有些版本可能文件名前面带点：`.bomb`、`.bomb.c`、`.README`，本质一样。

### 2.1 `README`

`README` 一般记录炸弹身份、实验说明或所属用户信息：

```bash
cat README
```

### 2.2 `bomb.c`

`bomb.c` 通常不是完整源码，而是主控流程。它一般会告诉你程序如何依次调用六个关卡：

```c
input = read_line();
phase_1(input);
phase_defused();

input = read_line();
phase_2(input);
phase_defused();
```

这说明：每一关读取一行输入；每一行输入交给对应的 `phase_x` 函数检查；正确则进入下一关；错误通常会调用 `explode_bomb()`。

但是 `bomb.c` 一般**不包含** `phase_1` 到 `phase_6` 的真正实现。真正逻辑在二进制文件 `bomb` 里。

### 2.3 `bomb`

`bomb` 是真正的可执行二进制程序：

```bash
./bomb
./bomb psol.txt
gdb ./bomb
```

| 文件 | 作用 |
|---|---|
| `README` | 实验说明或炸弹身份信息 |
| `bomb.c` | 主函数框架，说明 6 个 phase 如何被调用 |
| `bomb` | 真正的二进制炸弹程序，核心逻辑在里面 |

---

## 3. 本地 Ubuntu 与学校服务器为什么要分开？

很多课程要求 Bomb 必须在学校服务器运行。这通常意味着：炸弹可能和账号或学号绑定；服务器可能记录通关情况；`phase_defused()` 或 `send_msg()` 可能通知课程系统；`explode_bomb()` 可能记录爆炸次数。

### 本地 Ubuntu：适合学习和练习

如果你本地拿到的是同一个 `bomb` 文件，可以先在本地练习：

```bash
gdb ./bomb
```

本地适合熟悉 GDB、学习汇编、整理笔记、截图和复盘、尝试翻译 C 语言伪代码。

### 学校服务器：用于最终验证

最终建议在服务器上运行：

```bash
./bomb psol.txt
```

如果出现：

```text
Congratulations! You've defused the bomb!
Your instructor has been notified and will verify your solution.
```

一般说明服务器已经记录了通过情况。

---

## 4. 答案文件怎么设置？

答案文件的作用是：避免每次调试后面的关卡都重新输入前面的答案。

```bash
printf '%s
' '第一关答案' > psol.txt
printf '%s
' '第二关答案' >> psol.txt
nl -ba psol.txt
```

注意：`>` 是覆盖写入，`>>` 是追加写入。

文件格式应该是：

```text
第1关答案
第2关答案
第3关答案
第4关答案
第5关答案
第6关答案
```

删除某一行：

```bash
sed -i '6d' psol.txt
sed -i '$d' psol.txt
```

---

## 5. GDB 基础调试流程

![Safe GDB workflow](images/gdb_safe_workflow.png)

进入 GDB：

```bash
gdb ./bomb
```

关闭分页：

```gdb
set pagination off
```

设置断点：

```gdb
break phase_1
break explode_bomb
```

用答案文件运行：

```gdb
run psol.txt
```

或者用标准输入重定向运行：

```gdb
run < input.txt
```

| 命令 | 含义 |
|---|---|
| `run psol.txt` | 把 `psol.txt` 当作程序参数，程序自己打开文件 |
| `run < input.txt` | 把 `input.txt` 作为标准输入喂给程序 |

查看汇编：

```gdb
disas phase_1
```

查看字符串：

```gdb
x/s 0x403150
```

查看整数数组或结构体：

```gdb
x/24dw 0x405330
```

---

## 6. 如何及时止损：在爆炸前停住

建议在调试时先设置：

```gdb
break explode_bomb
```

如果程序即将进入爆炸函数，会先停在这里。此时不要继续执行：

```gdb
continue
```

可以终止当前运行：

```gdb
kill
```

需要注意：不同学校服务器实现不同，断在 `explode_bomb` 入口不一定保证完全不记录。因此最稳妥的方式是：先读汇编、推逻辑，再运行验证，不要盲猜。

---

## 7. 常用寄存器和汇编指令速查

### 7.1 x86-64 Linux 函数参数寄存器

| 参数顺序 | 寄存器 |
|---:|---|
| 第 1 个参数 | `rdi` / `edi` |
| 第 2 个参数 | `rsi` / `esi` |
| 第 3 个参数 | `rdx` / `edx` |
| 第 4 个参数 | `rcx` / `ecx` |
| 第 5 个参数 | `r8` / `r8d` |
| 第 6 个参数 | `r9` / `r9d` |

例如：

```asm
mov    (%rsp),%edi
mov    $0x0,%esi
mov    $0xe,%edx
call   func4
```

可以理解为：

```c
func4(x, 0, 14);
```

### 7.2 常用指令

| 指令 | 含义 |
|---|---|
| `mov A,B` | 把 A 复制到 B |
| `lea A,B` | 计算地址或表达式 |
| `add A,B` | `B = B + A` |
| `sub A,B` | `B = B - A` |
| `cmp A,B` | 比较 `B - A`，只设置标志位 |
| `test A,A` | 测试 A 是否为 0 |
| `je` / `jne` | 等于 / 不等于跳转 |
| `jg` / `jl` | 有符号大于 / 小于跳转 |
| `ja` / `jbe` | 无符号大于 / 小于等于跳转 |
| `call` / `ret` | 调用函数 / 函数返回 |
| `and $0xf,%edx` | 只保留低 4 位 |
| `shr` / `sar` | 逻辑右移 / 算术右移 |

GDB 默认是 AT&T 格式，操作数顺序是：`指令 源操作数, 目标操作数`。所以 `cmp %edi,%ecx` 比较的是 `ecx - edi`。

---

## 8. 六个 phase 的典型题型

![Phase pattern map](images/phase_pattern_map.png)

### Phase 1：字符串比较

典型结构：

```asm
lea    target(%rip),%rsi
call   strings_not_equal
test   %eax,%eax
jne    explode_bomb
```

伪代码：

```c
if (strings_not_equal(input, target_string))
    explode_bomb();
```

### Phase 2：六个数与循环递推

典型结构：

```asm
call read_six_numbers
...
cmp
jne explode_bomb
```

阅读方法：找 `read_six_numbers`，确认输入 6 个整数；找第一个数的限制；找循环中的 `cmp`；把相邻两项的关系翻译成递推式。

### Phase 3：`sscanf` + switch 跳转表

典型结构：

```asm
call __isoc99_sscanf
cmpl   $0x7, index
ja     explode_bomb
lea    jump_table(%rip),%rdx
jmp    *%rax
```

查看跳转表：

```gdb
x/8dw jump_table_addr
```

这通常对应 C 语言的 `switch`。

### Phase 4：递归二分与路径编码

![Phase 4 binary path](images/phase4_binary_path.png)

典型调用：

```asm
mov    $0xe,%edx
mov    $0x0,%esi
mov    输入1,%edi
call   func4
cmp    $目标值,%eax
jne    explode_bomb
```

`func4` 中这段代码本质上是在算中点：

```asm
mov    %edx,%eax
sub    %esi,%eax
mov    %eax,%ecx
shr    $0x1f,%ecx
add    %eax,%ecx
sar    $1,%ecx
add    %esi,%ecx
```

等价于：

```c
mid = low + (high - low) / 2;
```

递归逻辑一般是：

```c
int func4(int x, int low, int high)
{
    int mid = low + (high - low) / 2;

    if (mid > x)
        return 2 * func4(x, low, mid - 1);
    else if (mid < x)
        return 2 * func4(x, mid + 1, high) + 1;
    else
        return 0;
}
```

容易误解的片段：

```asm
cmp    %edi,%ecx
jg     left
mov    $0x0,%eax
jl     right
ret
```

`cmp` 设置标志位，`jg` 和 `jl` 都读取这个标志位，而 `mov` 不会修改标志位。

### Phase 5：低 4 位映射

典型结构：

```asm
call string_length
cmp    $0x6,%eax
jne    explode_bomb
movzbl (input,i),%edx
and    $0xf,%edx
movzbl (array,%rdx,1),%edx
```

核心逻辑：

```c
index = input[i] & 0xf;
result[i] = array[index];
```

注意输入字符不是十六进制数字本身，而是 ASCII 字符。例如 `'g' = 0x67`，`0x67 & 0x0f = 7`。

### Phase 6：链表重排

![Phase 6 linked list](images/phase6_linked_list.png)

这一关通常先检查 6 个输入数字是否是 `1..6` 的一个排列，然后根据输入顺序选择节点并重排链表，最后要求：

```c
current->value >= current->next->value
```

节点结构通常是：

```c
struct node {
    int value;
    int index;
    struct node *next;
};
```

查看节点：

```gdb
x/24dw node1_addr
```

如果节点不连续，要顺着 `next` 指针继续查。

---

## 9. 隐藏关 `secret_phase`

![Secret phase tree](images/secret_phase_tree.png)

很多 Bomb 有隐藏关。可以先查：

```gdb
info functions secret
disas phase_defused
disas secret_phase
```

隐藏关通常不是在 `main` 中直接调用，而是在 `phase_defused()` 中触发。

典型逻辑：

```c
if (num_input_strings == 6) {
    if (sscanf(某一行历史输入, "%d %d %s", &a, &b, word) == 3) {
        if (strcmp(word, "DrEvil") == 0) {
            secret_phase();
        }
    }
}
```

所以 `DrEvil` 往往不是单独作为第 7 行输入，而是要附加在某一关答案后面，例如：

```text
10 5 DrEvil
```

隐藏关通常会调用 `fun7`，在二叉搜索树中查找输入值：

```c
int fun7(TreeNode *node, int x)
{
    if (node == NULL)
        return -1;

    if (node->value > x)
        return 2 * fun7(node->left, x);
    else if (node->value < x)
        return 2 * fun7(node->right, x) + 1;
    else
        return 0;
}
```

这和 Phase 4 的路径编码非常像。

---

## 10. 推荐 GitHub 仓库结构

```text
bomb-lab-notes/
├── README.md
├── images/
│   ├── bomb_execution_flow.png
│   ├── gdb_safe_workflow.png
│   ├── phase_pattern_map.png
│   ├── phase4_binary_path.png
│   ├── phase6_linked_list.png
│   └── secret_phase_tree.png
├── docs/
│   ├── gdb-cheatsheet.md
│   └── assembly-cheatsheet.md
└── .gitignore
```

---

## 11. 总结

Bomb Lab 看起来是在拆炸弹，其实是在拆开“程序如何被机器执行”的黑箱。

做完这个实验后，我们应该能把：

```text
条件跳转 -> if/else
循环跳转 -> for/while
跳转表 -> switch
call + ret -> 函数调用
栈地址 -> 局部变量
指针偏移 -> 结构体字段
递归返回值 -> 路径编码
```

这些关系真正对应起来。

如果只是找答案，收获很有限；如果认真把每一关汇编还原成 C 语言逻辑，这个实验会非常有价值。
