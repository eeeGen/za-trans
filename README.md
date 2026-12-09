# za-trans

`za-trans` 是一个 Codex 技能，可将现有商品图中的广告文案改写为南非英语（`en-ZA`），使用内置 ImageGen 在原版式中替换文字，逐张验收后另存。支持中文、墨西哥西班牙语、美式英语等来源文案。

## 安装

在 Codex 中发送这条消息：

```text
使用 $skill-installer，从 GitHub 仓库 eeeGen/za-trans 的 main 分支安装 skills/za-trans。
```

也可以下载仓库的 ZIP，将解压后的 `skills/za-trans` 整个目录复制到个人技能目录。默认安装位置为 `~/.codex/skills/za-trans`，Windows 上对应 `%USERPROFILE%\.codex\skills\za-trans`。如果设置了 `CODEX_HOME`，请使用其下的 `skills/za-trans`。确认 `SKILL.md` 直接位于安装后的 `za-trans` 目录内。

## 使用

安装后，在新的 Codex 对话中输入 `$za-trans`，并提供商品图文件或文件夹。例如：

```text
使用 $za-trans，将 E:\商品图\原图 中的广告文案改写成南非英语，逐张验收后另存。
```

出图需要 Codex 能读取源文件、写入输出目录，并且当前会话提供内置 ImageGen。默认输出目录名为 `za-en`。依赖当地价格或促销条款的图片会标为「待确认」。

[技能说明](skills/za-trans/SKILL.md) · [南非英语文案指南](skills/za-trans/references/za-ad-copy.md)
