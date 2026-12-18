# 短视频工作室

日常只看三个目录。**[projects/](projects/) 放正式作品，[experiments/](experiments/) 放试片，[assets/](assets/README.md) 放多部片共用的素材。** 进片名目录后，找视频就打开 `07_成片/`，查进度就打开 `STATUS.md`。

[工作室进度](STATE.md) · [选题池](knowledge/topics.md) · [看制作流程](WORKFLOW.md) · [项目记录模板](templates/STATUS.md) · [绘图提示词模板](templates/prompts.md)

## 按片名找文件

| 正式作品 | 本机看片 | 相关资料 |
| --- | --- | --- |
| [001 挂谷猜想](projects/001_挂谷猜想/STATUS.md) | [完整样片 v2](projects/001_挂谷猜想/07_成片/v2.mp4) · [字幕](projects/001_挂谷猜想/07_成片/v2.srt) | [内容稿](projects/001_挂谷猜想/02_剧本/content-v1.md) · [编排稿](projects/001_挂谷猜想/02_剧本/arrangement-v2.md) · [分镜](projects/001_挂谷猜想/03_分镜/storyboard-v5.md) |

| 技术试片 | 本机看片 | 这次试了什么 |
| --- | --- | --- |
| [04 跟你跳](experiments/04_跟你跳/STATUS.md) | [有声版](experiments/04_跟你跳/07_成片/F.mp4) · [静音版](experiments/04_跟你跳/07_成片/F-silent.mp4) | 无对白小故事。[剧本](experiments/04_跟你跳/02_剧本/content-v1.md) · [分镜](experiments/04_跟你跳/03_分镜/storyboard-v1.md) · [提示词](experiments/04_跟你跳/04_原画/prompts.md) |
| [03 叶上弹珠](experiments/03_叶上弹珠/STATUS.md) | [短片](experiments/03_叶上弹珠/07_成片/E.mp4) · [逐帧播放器](experiments/03_叶上弹珠/07_成片/E-review.html) | 露珠回弹。[提示词](experiments/03_叶上弹珠/04_原画/prompts.md) · [制作说明](experiments/03_叶上弹珠/06_制作/README.md) |
| [02 荷叶水滴](experiments/02_荷叶水滴/STATUS.md) | [四屏对比](experiments/02_荷叶水滴/07_成片/comparison.mp4) | 早期微距方案 A–D |
| [01 地球日出](experiments/01_地球日出/STATUS.md) | [六屏对比](experiments/01_地球日出/07_成片/comparison.mp4) | 六种工具的同场景对比 |

旧版文件名保留试验编号。荷叶系列的 E 是《叶上弹珠》，F 是《跟你跳》。两部片共用[露珠动作表](assets/露珠/cels.png)。

## 一部片的文件放在哪

按需建目录，编号跳过表示该片没用到这一环节，或旧项目没有独立的对应文件。

| 目录 | 打开它能找到什么 |
| --- | --- |
| `01_策划/` | 简报、资料、依据和反馈 |
| `02_剧本/` | 讲什么、按什么顺序讲 |
| `03_分镜/` | 每一镜的构图、动作与时间 |
| `04_原画/` | [角色](experiments/04_跟你跳/04_原画/frog.png)、[表情](experiments/04_跟你跳/04_原画/looks.png)、[跳跃姿态](experiments/04_跟你跳/04_原画/jump.png)、[场景](experiments/04_跟你跳/04_原画/pond.png)和提示词 |
| `05_音频/` | [原声](experiments/04_跟你跳/05_音频/garden.wav)、音效、配乐或对白 |
| `06_制作/` | 合成程序、时间表、检查帧和预览。按片查看[制作说明示例](experiments/04_跟你跳/06_制作/README.md) |
| `07_成片/` | 导出的视频，以及需要交付的字幕、封面等 |

## 哪些可以先跳过

- `knowledge/` 和 `templates/` 用于选题和立项。[AGENTS.md](AGENTS.md)、`.agents/`、`.codex/` 管理制片人、编剧和导演的协作。
- [tools/](tools/ENVIRONMENT.md) 保存安装与自检脚本。根目录的 `package.json`、`package-lock.json`、`requirements.txt` 管理依赖。`.tools/`、`.venv/`、`node_modules/` 是本机工具环境，日常审片可跳过。
- `06_制作/` 中的 `work/` 只放可重建的中间文件。不要把唯一的原画、声音、稿件或成片放进缓存。

**备份提示**　本页按制作电脑上的文件导航。视频、原画、声音和部分程序目前只在本机。切换电脑前，请另行备份三个作品与素材目录及工具配置，不能只依赖 Git。
