# 构建 Field Notes

练习下载文本文件、关闭应用后恢复草稿，以及要求解锁后才能打开草稿。

## 经验教训

1. [下载文件并验证内容](/zh-hans/guides/field-notes/network-request/index.md)

   通过按钮发起 HTTP 下载，宿主验证文件摘要后再显示内容。

2. [保存并恢复草稿](/zh-hans/guides/field-notes/session-files/index.md)

   把编辑过的笔记写入文件，重新加载后读回。

3. [锁定和解锁工作区](/zh-hans/guides/field-notes/local-access/index.md)

   添加锁屏，只有确认解锁成功后才允许恢复草稿。

## 三个阶段各做什么 {#what-you-will-build}

先在浏览器中下载随本指南提供的简报，验证摘要后显示文本。接着把笔记保存到文件，重新加载后恢复。最后加上锁屏，解锁成功后才能打开草稿。

## 运行示例 {#what-to-bring}

打开课程预览即可运行 `examples/field-notes` 中的场景。自行部署文档时，请使用 HTTPS 或回环地址，以便浏览器访问来源专用文件系统。[File System 规范](https://fs.spec.whatwg.org/)

## 确定哪些数据需要保留 {#what-to-carry-into-your-app}

预览把草稿写入存储，解锁状态只放在内存中，所以重新加载后需要再次解锁。宿主返回命令结果后，界面才更新。
