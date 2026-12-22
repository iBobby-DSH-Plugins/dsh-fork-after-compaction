# Fork After Compaction

[简体中文](README.md) · English

Start a new conversation from a completed compaction and carry its summary forward.

![Copy, fork and usage controls below a checkpoint](https://raw.githubusercontent.com/iBobby-DSH-Plugins/dsh-fork-after-compaction/main/docs/images/checkpoint.webp)

DSH 0.3.0-rc.4 verified by source review, automated checks and isolated Web loading. Desktop testing on this version is pending.

Plugin Node.js range `>=22`

## Install and use

In DSH Desktop, open Plugins → Add plugin → Git repository and paste this URL. Quit and reopen DSH after installation.

```text
https://github.com/iBobby-DSH-Plugins/dsh-fork-after-compaction.git
```

Click Fork below a successful compaction. The same row lets you copy the summary and review the time and token usage.

## What carries over?

Suppose you finish A, compact manually, then work on B. Forking at the compaction keeps the summary of A and excludes B. A normal end-of-turn fork may precede the manual compaction.

The row requires a loaded, successful compaction and `session/fork` permission. [Status bar integration](https://github.com/iBobby-DSH-Plugins/dsh-fork-after-compaction/blob/main/docs/DEVELOPMENT.md)

## Sources and licensing

Original code and documentation by iBobby use [MITNC-1.0](LICENSE). Material adapted from DeepSeek Harness retains its [MIT license](https://github.com/iBobby-DSH-Plugins/dsh-fork-after-compaction/blob/main/THIRD_PARTY_NOTICES.md).
