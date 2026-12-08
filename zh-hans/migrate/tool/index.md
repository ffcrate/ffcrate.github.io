# 传输工具

制定原工作空间的计划,并从支持的JSX组件组装一个飞行员.

## 库存库存

从 SDK 的根运行一个命令。 它输出 JSON 的包、 生态系统, 以及已识别的依赖的迁移链接。 对于单主目录, 请通过根文件夹。 您可以以相对的方式选择想要的软件包 。

```sh
tools/agent/ffcrate-agent migrate ../orders
tools/agent/ffcrate-agent migrate ../orders --package apps/mobile
```

## 试点生成

要读取 JSX , 您需要 TypeScript 和 Node.js 。 工具从工作空间中提取已安装的 TypeScript , 或者通过 `--typescript` 选择路径 。 团队在原始文件夹外创建一个新的 Cargo 工作空间, 每个软件包都有被传输组件的单独应用程序 。

```sh
tools/agent/ffcrate-agent migrate ../orders --out ../orders-ffcrate
cd ../orders-ffcrate
cargo check --offline --workspace
```

## 自动传输什么

React, React Induct, Next.js 和 Expo 的简单导出组件被转移。 解结构参数的scalar 道具变为 Rust - 结构字段, 飞行员显示它们有测试值。 文本、 头、 容器、 简单的数字缩进和大小、 按钮和可控文本字段都得到支持 。 `useState` 被结转用于字符串、 逻辑值和整数, 动作必须改变一个本地状态, 水龙头和输入保留了相应的操作, 可用字段名成为其签名 。

## 报告的内容

在 `migration-report.json` 中,对于传输的组件,要注明源和生成的文件. `manual` 继续使用相应的路由、CSS、服务器代码、效果和用户组件的指南。在切换路由之前,要比较源应用程序和飞行员中同一个输入数据的一个场景。
