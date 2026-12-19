# CSAPP-Lab

自己做 CS:APP 3e 配套实验的记录，材料来自 [CMU 的自学版](http://csapp.cs.cmu.edu/3e/labs.html)。

目前做完了 Bomb Lab。`2-BombLab/bomb.asm` 是 `objdump` 出来的反汇编，`info.md` 记了用 gdb 一关关往回推的过程，包括 PLT 和 `sscanf` 调用的分析。

```bash
cd 2-BombLab
./bomb answer    # 需要 x86-64 Linux
```

这个仓库也作为子模块挂在 [CS](https://github.com/lffzdd/CS) 下面。
