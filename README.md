# CSAPP-Lab

《深入理解计算机系统》（CS:APP 3e）配套实验的自学记录，实验材料来自 [CMU 官方自学版](http://csapp.cs.cmu.edu/3e/labs.html)。

| 实验 | 状态 | 内容 |
|---|---|---|
| [2-BombLab](2-BombLab/) | ✅ | 用 `objdump` 和 gdb 反汇编 `bomb`，逐关推出拆弹输入；`bomb.asm` 是反汇编结果，`info.md` 是分析笔记（PLT、sscanf 调用等） |

## 运行

```bash
cd 2-BombLab
./bomb answer    # 需在 x86-64 Linux 下运行
```

这个仓库同时作为子模块挂在 [CS](https://github.com/lffzdd/CS) 仓库下。
