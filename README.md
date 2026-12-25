# AI 电影 · AI Film

从一句故事出发，把人物为什么改变主意、镜头该留给谁、什么时候才该切，写进剧本、分镜和视频提示词。

[观看有声样片](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/assets/reunion.mp4) · [试用示例](#开始使用) · [查看技能入口](SKILL.md)

## AI 电影和 AI 视频 SOP 怎么选？

| 想解决的问题 | 建议使用 |
| --- | --- |
| 人物为什么在这一刻犹豫？对方看见了什么？镜头该多等多久？ | **AI 电影**。先写剧本、确认风格，再做分镜。用自然语言讲戏，把摄影安排放进动作里，交付前检查跨镜连续性。 |
| 怎样把广告、品牌片或短片交给团队制作？哪些素材要先出，哪些镜头能一起生成？ | **[AI 视频制作 SOP](https://github.com/DirectorKun/ai-video-skills)**。按九段式组织视频提示词，配套资产清单、生成分组、剪辑步骤和上线检查。 |

## 演示 ·《遇见》

一名美军士兵刚从前线撤下来，在医疗帐篷前认出了自己的恋人。他一直以为她还在美国。她知道他怕自己遇险，瞒着他参加了医疗队。

[![《遇见》片段。士兵看向护士，她接应担架，镜头回到他的脸上。](assets/reunion.gif)](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/assets/reunion.mp4)

**[看有声版 · 8.63 秒](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/assets/reunion.mp4)**　｜　[查看视频文件](assets/reunion.mp4)　｜　[试用这场戏的提示词](examples/reunion.md)

留意他伸到一半的手。担架到了，他下意识要帮忙，她已经接稳了。等镜头再回到他脸上，观众才明白，刚才那一点责备为什么会变成心疼。

### 四张参考图

人物图保留平静的表情，把相认时的反应留给视频。两张场景图从帐外和帐内看同一个入口，方便安排正反打。点图可查看大图。

| 01　士兵 · 电影试装照 | 02　护士 · 电影试装照 |
| :---: | :---: |
| [![士兵头肩正面和正、侧、背全身试装照](assets/preview/soldier.jpg)](assets/soldier.jpg) | [![护士头肩正面和正、侧、背全身试装照](assets/preview/nurse.jpg)](assets/nurse.jpg) |
| **03　帐外看入口** | **04　帐内看行军道** |
| [![医疗帐篷门帘、木柱和木板通道](assets/preview/tent.jpg)](assets/tent.jpg) | [![从帐内望向泥路、树篱和军用卡车](assets/preview/road.jpg)](assets/road.jpg) |

## 快速安装

**推荐模型**　[GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · [Gemini 4 Neon](https://antigravity.google/docs/models/#gemini-neon)（Antigravity 中显示为 Gemini Neon）

写人物潜台词、设计多镜头调度或检查长剧本的连续性时，建议优先选用以上模型。安装技能后，在平台的模型菜单中选择账号可用的型号。

### 一句话安装

复制下面这句话，发给 ChatGPT 或 Antigravity。

```text
帮我部署 https://github.com/DirectorKun/ai-film
```

### ChatGPT · 一键发起安装

**[打开 ChatGPT，带入安装请求 ↗](https://chatgpt.com/?q=%E8%AF%B7%E5%B8%AE%E6%88%91%E5%9C%A8%20ChatGPT%20%E4%B8%AD%E5%AE%89%E8%A3%85%20AI%20%E7%94%B5%E5%BD%B1%E6%8A%80%E8%83%BD%20ai-film%E3%80%82%E8%AF%B7%E4%BB%8E%20https%3A%2F%2Fgithub.com%2FDirectorKun%2Fai-film%2Fraw%2Frefs%2Fheads%2Fmain%2Fdownloads%2Fai-film.zip%20%E8%AF%BB%E5%8F%96%E5%AE%89%E8%A3%85%E5%8C%85%EF%BC%8C%E4%BF%9D%E7%95%99%20SKILL.md%E3%80%81references%20%E5%92%8C%20agents%20%E7%9A%84%E5%86%85%E5%AE%B9%E3%80%82%E5%85%88%E8%AE%A9%E6%88%91%E7%A1%AE%E8%AE%A4%E5%AE%89%E8%A3%85%E3%80%82%E8%8B%A5%E6%97%A0%E6%B3%95%E8%AF%BB%E5%8F%96%E9%93%BE%E6%8E%A5%EF%BC%8C%E8%AF%B7%E6%8F%90%E7%A4%BA%E6%88%91%E4%B8%8A%E4%BC%A0%20ZIP%E3%80%82)**　·　[下载技能包](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/downloads/ai-film.zip)

发送预填的请求，按 ChatGPT 提示确认安装。如果请求没有自动带入或无法读取链接，下载 ZIP 后，在 [ChatGPT 的技能页](https://chatgpt.com/skills) 选择「添加 → 从电脑上传」，直接选择 ZIP。此功能需账号和工作区开放 [Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)。

### Antigravity · 一条命令安装

准备好 Node.js 22.20 或更高版本，点击代码块右侧的复制按钮，在终端粘贴运行。命令会将 `ai-film` 安装到 [Antigravity 全局技能目录](https://antigravity.google/docs/skills/)。如有同名技能的本地修改，请先备份。

```bash
npx --yes skills@1.12.2 add DirectorKun/ai-film -a antigravity -g -y --copy
```

新开对话，输入 `/ai-film` 调用。也可以[下载 ZIP](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/downloads/ai-film.zip)，把解压出的 `ai-film` 文件夹放进 `~/.gemini/config/skills/`。

## 开始使用

在 ChatGPT 中选用 AI 电影，或在 Antigravity 中输入 `/ai-film`，然后试试这段话。

```text
写一场 15 秒的重逢戏。一个刚从前线撤下的士兵，在医疗帐篷前认出了瞒着他参加医疗队的恋人。不要对白，开场直接进入辨认的瞬间。先给我剧本和风格建议。
```

**Codex 用户**也可以下载 [ai-film.zip](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/downloads/ai-film.zip) 并解压。将 `ai-film` 文件夹放入 `~/.codex/skills/`，确认入口是 `~/.codex/skills/ai-film/SKILL.md`。开启新会话后，用 `$ai-film` 调用。

默认从写实出发。未指定风格时，技能会给出两三个方向，等你选定后再做分镜。已有剧本、人物或定稿分镜，也可以直接从需要修改的部分开始。写剧本和提示词无需生成工具，实际出图或拍片需要可用的生成服务及单独授权。

[编剧与表演](references/story-performance.md) · [视觉风格](references/visual-style.md) · [导演分镜](references/storyboard.md) · [人物试装](references/character.md) · [场景与道具](references/scene-props.md) · [视频提示词](references/production.md) · [成片审查](references/review.md)

## 许可证

本项目中 DirectorKun 有权授权的内容采用 [CC BY-NC-SA 4.0](LICENSE)。非商业分享须署名，注明所作修改，分享改编版须按相同或兼容许可发布。

**个人及合计不超过 5 人的企业可免费商用**，须遵守[小团队商用授权](COMMERCIAL.md)的署名和相同方式共享条件。企业与关联公司合计超过 5 人，商用前须另获书面许可。第三方材料、依赖和商标不在授权范围内。
