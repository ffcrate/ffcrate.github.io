# 释放和OTA

选择桌面分发包，签名后测试从上一版本升级。

## 记录构建参数 {#release-inputs}

记录 Cargo 包、可执行文件、目标、版本和启用的特性。用同一配置检查常规和构建依赖。本地测试之后，使用分发时采用的平台身份为产物签名。[桌面发布课程](/zh-hans/guides/ship/desktop-release/) · [Apple 公证](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)

## 选择安装器 {#formats}

| 格式 | 目录 | 第一次检查 |
| --- | --- | --- |
| 携带 | 应用及其资源 | 在新目录中启动 |
| 在线 | 下载已签名包的安装程序 | 一个镜像不可用时安装 |
| 离线 | 内置已签名包的安装程序 | 断网安装 |

运行打包工具的帮助命令，查看当前检出版本支持的参数。

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

## 测试从上一版本升级 {#ota}

在每个 HTTPS 来源放上签名包和对应的发布索引，静态 HTTPS 托管即可。让镜像提供不同版本，确认更新器选择最新的可用兼容包并拒绝无效签名。从已安装的旧版开始，检查升级成功或安装失败后设置均得以保留。[OTA 配置](/zh-hans/libraries/ota/) · [包装](/zh-hans/libraries/pack/)

## 检查选中的操作系统 {#platform}

在每个受支持的桌面系统上测试已安装的包。移动端使用选定的分发渠道，检查所需的平台能力。Web 端在实际部署来源测试，确认 Service Worker 更新了缓存资源。[网络导出](/zh-hans/guides/web/#offline) · [移动主机](/zh-hans/guides/ship/mobile-host/)
