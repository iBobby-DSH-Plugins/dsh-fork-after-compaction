# 压缩后分叉

简体中文 · [English](https://github.com/iBobby-DSH-Plugins/dsh-fork-after-compaction/blob/main/README.en.md)

从压缩完成的位置另开会话，直接沿用压缩摘要。

![压缩记录下的复制、分叉与用量按钮](https://raw.githubusercontent.com/iBobby-DSH-Plugins/dsh-fork-after-compaction/main/docs/images/checkpoint.webp)

已验证 DSH 0.3.0-rc.4 的源码、自动化检查及隔离 Web 加载，尚未在该版 Desktop 实测。

插件声明的 Node.js 版本范围 `>=22`

## 安装与使用

在 DSH Desktop 的「插件 → 添加插件 → Git 仓库」中粘贴以下地址，安装后完全退出并重新打开 DSH。

```text
https://github.com/iBobby-DSH-Plugins/dsh-fork-after-compaction.git
```

在成功的压缩记录下点击分叉按钮，也可以复制摘要、查看压缩时间和 Token 用量。

## 新会话保留什么？

例如，完成 A → 手动压缩 → 继续做 B。此时从压缩点分叉，新会话包含 A 的压缩结果，不包含 B。普通回合末尾的分叉点可能早于手动压缩。

压缩失败、记录尚未加载或缺少 `session/fork` 权限时不显示操作行。[与状态栏增强联用](https://github.com/iBobby-DSH-Plugins/dsh-fork-after-compaction/blob/main/docs/DEVELOPMENT.md)

## 来源与许可

iBobby 的原创代码和文档采用 [MITNC-1.0](LICENSE)。改编自 DeepSeek Harness 的部分保留 [MIT 许可](https://github.com/iBobby-DSH-Plugins/dsh-fork-after-compaction/blob/main/THIRD_PARTY_NOTICES.md)。
