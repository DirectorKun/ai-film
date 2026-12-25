# AI 电影 · AI Film

从一句故事出发，把人物为什么改变主意、镜头该留给谁、什么时候才该切，写进剧本、分镜和视频提示词。

[下载 AI 电影技能包](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/downloads/ai-film.zip) · [观看有声样片](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/assets/reunion.mp4) · [查看技能入口](SKILL.md)

## AI 电影和 AI 视频 SOP 怎么选？

| 想解决的问题 | 建议使用 |
| --- | --- |
| 人物为什么在这一刻犹豫？对方看见了什么？镜头该多等多久？ | **AI 电影**。先写剧本、确认风格，再做分镜。用自然语言讲戏，把摄影安排放进动作里，交付前检查跨镜连续性。 |
| 怎样把广告、品牌片或短片交给团队制作？哪些素材要先出，哪些镜头能一起生成？ | **[AI 视频制作 SOP](https://github.com/DirectorKun/ai-video-skills)**。按九段式组织视频提示词，配套资产清单、生成分组、剪辑步骤和上线检查。 |

## 演示 ·《让我看看你》

一名美军士兵刚从前线撤下来，在医疗帐篷前认出了自己的恋人。他一直以为她还在美国。她知道他怕自己遇险，瞒着他参加了医疗队。

[![《让我看看你》片段。士兵看向护士，她接应担架，镜头回到他的脸上。](assets/reunion.gif)](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/assets/reunion.mp4)

**[看有声版 · 8.63 秒](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/assets/reunion.mp4)**　｜　[查看视频文件](assets/reunion.mp4)　｜　[试用这场戏的提示词](examples/reunion.md)

留意他伸到一半的手。担架到了，他下意识要帮忙，她已经接稳了。等镜头再回到他脸上，观众才明白，刚才那一点责备为什么会变成心疼。

### 四张参考图

人物图保留平静的表情，把相认时的反应留给视频。两张场景图从帐外和帐内看同一个入口，方便安排正反打。点图可查看大图。

| 01　士兵 · 电影试装照 | 02　护士 · 电影试装照 |
| :---: | :---: |
| [![士兵头肩正面和正、侧、背全身试装照](assets/preview/soldier.jpg)](assets/soldier.jpg) | [![护士头肩正面和正、侧、背全身试装照](assets/preview/nurse.jpg)](assets/nurse.jpg) |
| **03　帐外看入口** | **04　帐内看行军道** |
| [![医疗帐篷门帘、木柱和木板通道](assets/preview/tent.jpg)](assets/tent.jpg) | [![从帐内望向泥路、树篱和军用卡车](assets/preview/road.jpg)](assets/road.jpg) |

## 开始使用

下载 [ai-film.zip](https://github.com/DirectorKun/ai-film/raw/refs/heads/main/downloads/ai-film.zip) 并解压。使用 Codex 时，将解压后的 `ai-film` 文件夹放入 `~/.codex/skills/`，确认入口是 `~/.codex/skills/ai-film/SKILL.md`。开启新会话后，用 `$ai-film` 调用。

```text
$ai-film 写一场 15 秒的重逢戏。一个刚从前线撤下的士兵，在医疗帐篷前认出了瞒着他参加医疗队的恋人。不要对白，开场直接进入辨认的瞬间。先给我剧本和风格建议。
```

默认从写实出发。未指定风格时，技能会给出两三个方向，等你选定后再做分镜。已有剧本、人物或定稿分镜，也可以直接从需要修改的部分开始。写剧本和提示词无需生成工具，实际出图或拍片需要可用的生成服务及单独授权。

[编剧与表演](references/story-performance.md) · [视觉风格](references/visual-style.md) · [导演分镜](references/storyboard.md) · [人物试装](references/character.md) · [场景与道具](references/scene-props.md) · [视频提示词](references/production.md) · [成片审查](references/review.md)

## 许可证

本项目中 DirectorKun 有权授权的内容采用 [CC BY-NC-SA 4.0](LICENSE)。非商业分享须署名，注明所作修改，分享改编版须按相同或兼容许可发布。

**个人及合计不超过 5 人的企业可免费商用**，须遵守[小团队商用授权](COMMERCIAL.md)的署名和相同方式共享条件。企业与关联公司合计超过 5 人，商用前须另获书面许可。第三方材料、依赖和商标不在授权范围内。
