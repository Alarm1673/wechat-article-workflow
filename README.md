# 公众号写作工作流

给 Codex 一个主题，生成一篇带配图、正文引用序号和文末来源的中文公众号 Markdown 稿。适合日常吐槽、科技消息和 AI 探索。

## 安装

在 Codex 聊天里输入以下命令。安装后重新打开 Codex，调用 `$wechat-article-workflow`。

```text
$skill-installer install https://github.com/Alarm1673/wechat-article-workflow/tree/main/skills/wechat-article-workflow
```

也可以下载仓库 ZIP，把完整的 `skills/wechat-article-workflow` 文件夹复制到项目的 `.agents/skills/`，然后开启新的 Codex 会话。保留文件夹内的模板和配置。

## 使用示例

```text
使用 $wechat-article-workflow

主题：为什么现在的软件都想让我开会员？
方向：日常吐槽
字数：1500 字左右
语气：有点犀利，但别刻薄
配图：原创插画
```

只填主题也可以。时效性事实需要联网核查，生成插画需要运行环境提供图片生成能力。文章和图片以文件形式交付，便于编辑和排版。

任何人均可免费下载、安装并使用此 Skill。见[使用许可](skills/wechat-article-workflow/LICENSE.txt)。
