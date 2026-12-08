# 构建桌面发布版

构建包含封面和音频的 Night Signal，再检查发布目标的依赖。

[核查和船舶概览](/zh-hans/guides/ship/index.md)

## 建造和发射 {#build}

```sh
cargo build --locked --offline --release -p ffcrate-night-signal --no-default-features --features desktop --bin night-signal
```

在 macOS 上运行 `target/release/night-signal`，在 Windows 上运行 `target\release\night-signal.exe`。不带参数会打开完整应用。可执行文件内含封面和音频，启动时解压到临时目录供系统媒体 API 使用，正常退出时删除目录。

## 检查发布版依赖 {#graph}

```sh
cargo tree --locked --offline -p ffcrate-night-signal --no-default-features --features desktop -e normal,build
```

常规依赖和构建依赖都应指向工作区内的包。Testkit 属于开发依赖。用 `--target` 指定要安装发布版的目标。[Cargo 依赖图](https://doc.rust-lang.org/cargo/commands/cargo-tree.html)

## 准备分发包 {#package}

先测试本机可执行文件。再为应用指定稳定的包标识符、选择安装程序或便携包，并签署待分发的文件。在干净的机器上验证安装、播放、退出和更新。[释放和OTA](/zh-hans/guides/delivery/) · [包装](/zh-hans/libraries/pack/)
