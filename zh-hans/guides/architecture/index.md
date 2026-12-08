# 场景建筑

查看按钮按下后场景如何变化，并为每个值选择合适的保存期限。

## 执行动作 {#action-flow}

在 Night Signal 中选择 `Focus` 时，宿主把 `Action` 发送给 `Scene::update`。处理函数读取操作 ID 和选中项，并将氛围写入窗口模型。`Scene::view` 根据这个值筛选曲库。

```text
input → host → Action → Scene::update → Model
                           ↓             ↓
                     WindowCommand   Scene::view → Node → renderer
```

在 `Scene::view` 中根据当前输入构建树。网络请求、聚焦输入框等操作交给宿主或服务。异步响应应带上请求和页面的标识符，以便忽略已关闭页面的响应。[行动经验](/zh-hans/guides/start/actions/)

## 按生命周期存放状态 {#state}

| 终身 | 示例 | 存放位置 |
| --- | --- | --- |
| 一次渲染 | 匹配的混音数量 | 通过界面输入计算 |
| 一次页面访问 | 搜索文本 | 具名 Hook 状态槽或栈条目状态 |
| 窗口存续期间 | 在 Night Signal 中保存的混音 | 包含混音 ID 的窗口模型键 |
| 应用关闭后 | 用户设置 | 文件、数据库或服务器 |

如果缓存筛选列表，请把搜索词和数据版本都加入依赖。否则记录更新后，界面可能还显示旧结果。[B. 国家与影响](/zh-hans/guides/hooks/)

## 为行、页面和 Portal 选择键 {#identity}

行键使用记录 ID。每个导航栈条目应有自己的键，因为同一条记录的两次访问可能各有一份草稿。在同一窗口内把节点移入 Portal 时，用 `GlobalId` 保留节点状态。操作 ID 决定哪个处理函数接收按下或编辑事件。多行可以共用操作 ID，各自保留不同的节点键。[导航](/zh-hans/libraries/routing/) · [层和门户](/zh-hans/libraries/layers/)

## 将场景和主机分开 {#host}

同一个场景可以无窗口测试、在原生窗口渲染，或投射到浏览器 DOM。宿主提供视口并执行可用的平台命令。服务端渲染时，每个请求有自己的模型，浏览器水合使用那份初始快照。通过 `Services` 注册适配器，让场景可以接入测试服务或宿主实现。[项目结构](/zh-hans/guides/project-structure/) · [Web 宿主](/zh-hans/guides/web/)
