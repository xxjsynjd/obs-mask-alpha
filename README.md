# obs-mask-alpha —— OBS 掩膜 alpha 抠像滤镜

> 作者：**沈诗淳**（GitHub [`xxjsynjd`](https://github.com/xxjsynjd)）· 全网 ID「信息技术疑难解答」

复用 background-filter 的分割结果做 alpha 抠像，配合 freeze-filter 只锁主体。

- **性质**：新增（复用 background-filter 的分割输出，上游 GPL-2.0 生态）
- **作者署名**：源文件头注释 `作者 / Author：沈诗淳（xxjsynjd） <https://github.com/xxjsynjd>`（不改动上游 license 声明）
- **OBS 本体（Termux 移植）**：https://github.com/xxjsynjd/OBS-Studio-For-Termux
- **配套**：CamStream https://github.com/xxjsynjd/CamStream · LanCast https://github.com/xxjsynjd/LanCast

## 文件

- `mask-alpha.c`

## 编译前需要

依赖上游 `background-filter.h`、`consts.h`、`security-utils.h`。

Termux/aarch64 上必须用 Termux 的 clang 编（bionic ABI），glibc 交叉编出来的 .so 加载不了。
