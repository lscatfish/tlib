# DigitalTwin 分支：ARM-M 短块执行

对照 antmicro/tlib `c04522a`。本仓翻译客体指令，不知道电机或串口工况。修改只减少宿主开销，不以替换固件函数、跳过指令或取消权限检查换速度。

## 两次改动分别解决什么

- [b1d33b6](https://github.com/lscatfish/tlib/commit/b1d33b6084e9575830a65bd7235cd5cf384202b5)：短循环反复进入块头。无入口钩子时合并检查和登记；有钩子时先执行钩子。正常退出在当前栈帧清理，异常、断点保留跳转。x86-64 生成代码缩短地址转换命中路径，直接写回 32 位常量。ARM-M 写后仅在无待处理异常时省去一次调用。
- [085547b](https://github.com/lscatfish/tlib/commit/085547b6ec7939257a146a1af8b162f858ca29f2)：时间片尾部反复拒绝执行下一块。由 `cpu-exec.c` 返回外层重试，`helper.c` 仅对通过检查的块登记指令，ARM-M 扩大跳转缓存。检查脏块、退出请求和剩余指令预算，拒绝执行的块不得计入消耗。

## 升级和下一轮

移植先对照 `arch/translate-all.c`、`helper.c` 和 `tcg/i386/tcg-target.c`，复查异常编号语义、返回地址恢复、寄存器约定和跨页访问。不得把外设读写当作普通 RAM。保留 softfloat 子模块和各文件许可。

台账 4.2 已否定单独拆慢路径并关闭块头向量化：36.692 秒对 36.612 秒。下一步先分开测量 RAM、Flash、外设访问的次数和耗时，再判断是否值得缩短命中路径；计数版不能用作测速版。发布后由 Infrastructure 更新 `src/Emulator/Cores/tlib`。

## 如何判断能否保留

[整机台账](https://github.com/lscatfish/DigitalTwin/blob/f5434905063b5472f4c50c981ccb0324d8770e7a/docs/research/2027-01-02-整机超实时实验台账.md)第 1 轮的 43.2 秒仿真用时从官方 92.944 秒降至 40.025 秒。两端同时改过时钟、翻译和整机交接，不能把总收益归给本仓或单个提交。第 4 轮的 1.1685× 还包含主机分核。

在 [Renode 开发树](https://github.com/lscatfish/renode/blob/dt/1.17.1/DIGITALTWIN.md) 内改动。先保存未改版，固定原版 ELF、100 MIPS、100 µs 分段和 1 ms 交接，按 A/B 会话交错复测。核对每拍 PWM、霍尔、串口分片、帧时刻与原始字节；异常或首差异未解释时停止升级。提交只进入 `dt/1.17.1`，从子仓到父仓逐层推送，不能只更新分支名。
