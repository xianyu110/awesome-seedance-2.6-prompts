# Awesome Seedance 2.6 Prompts

> 非官方精选合集：收录字节跳动 **Seedance 2.6 / 2.6 Flash** 的提示词、可复现案例与开源索引。
> 提示词与示例图均整理自公开上游仓库，版权归原作者 / 相应仓库所有，仅作学习索引。

<!-- NAV:VERSIONS:START -->
> 📚 **Seedance 提示词系列**：[2.6（本仓库）](https://github.com/xianyu110/awesome-seedance-2.6-prompts) · [2.5](https://github.com/xianyu110/awesome-seedance-2.5-prompts) · [2.0](https://github.com/xianyu110/awesome-seedance-2.0-prompts)
<!-- NAV:VERSIONS:END -->

<!-- SEO:NORCANVAS:START -->
> 🎬 **在线试用**：本仓库的 Seedance 2.6 提示词可在 [Nor Canvas 提示词库](https://norcanvas.com/prompts) 按模型浏览，或[直接打开视频工作台](https://norcanvas.com/video?utm_source=github&utm_medium=awesome-seedance-2-6-prompts)。
<!-- SEO:NORCANVAS:END -->

<!-- SYNC:START -->
## 自动同步案例库（Seedance 2.6 / 2.6 Flash）

> 由 GitHub Actions 每日从多个公开仓库合并、去重、署名后自动生成。完整索引见 [SYNCED_CASES.md](SYNCED_CASES.md)，结构化数据见 `data/cases.json`。

**当前合计 68 条案例**（2026-12-20 更新）

同步逻辑见 `scripts/sync.py`，上游清单见 `sources.yml`，可在 Actions 页面手动触发。
<!-- SYNC:END -->

## 简介

Seedance 2.6 于 2026-12-16 在火山引擎 FORCE 原动力大会发布，12-18 首发上线即梦（Dreamina），12-19 标准版开放火山方舟（国内）与 BytePlus（国际）API。相对 2.5 重点升级三点：

- **高动态表现**：动作干脆有力，运镜与表演更具张力，发力前的准备 / 击中停顿 / 碰撞反馈更完整。
- **画面美感**：场景布局更合理，光影质感更电影感，暗部细节与材质区分更细腻。
- **指令遵循**：更精准把握复杂叙事、场面调度、摄影运镜与节奏控制。

官方规格：单次 **4–30 秒、24fps**，最多 **50 个参考素材**（30 图 / 10 视频 / 10 音频），支持首帧 / 首尾帧、全模态参考、视频编辑、视频延长、原生音画同步。旗舰版支持 720p / 1080p / **原生 4K**，Flash 版支持 720p / 1080p；**2.6 全系取消 480p 与样片模式**。

> 口径说明：45 秒 / 70 个参考素材为发布前传闻，未经官方确认；本仓库按火山方舟 / BytePlus 官方文档的 4–30 秒、50 个参考为准。

## 模型标识

| 版本 | 模型 ID | 分辨率 |
|---|---|---|
| Seedance 2.6 标准版 | `dreamina-seedance-2-6-261215` | 720p / 1080p / 4K |
| Seedance 2.6 Flash | `dreamina-seedance-2-6-flash-261215` | 720p / 1080p |

接入入口：即梦（jimeng.jianying.com）· 剪映 Hub · LibTV · 火山方舟 · BytePlus。

## 提示词写法要点

1. **动作按发生顺序写**：每一步独立成句，模型会逐条执行。
2. **时间码分段**：多镜头用 `0–5s / 5–10s / 10–15s`，每段一个镜头 + 一个主动作 + 一行声音。
3. **单一主要运镜**：写清机位与移动方式；设定非常规机位时，补一句「主体全程保持在画面内」。
4. **参考素材一号一职**：`@Image1` / `@Video1` / `@Audio1`，一个素材只负责身份 / 环境 / 运镜 / 声音中的一件事。
5. **对白加引号并标说话人**：给人物写动机而非细到每秒的表情。
6. **写限制词**：`No subtitles.` / `No music.` / 不要旁白画外音、不要浮夸音乐与剧情反转。
7. **编辑 / 延长关键词**：编辑需含「编辑视频 / 增加 / 删除 / 修改 / 替换」，延长需含「向前 / 向后延长 / 延续 / 续写」。
8. **先用 720p 短时长试拍**，确认构图与动作后再出 1080p / 4K（2.6 已无 480p 草稿档）。

## 精选案例

- [寻找李连杰](https://weibo.com/2/detail/5376737896564800)：以真实武打片段为基底，迁移至全新场景的高动态演绎。
- [此刻](https://weibo.com/2/detail/5376731441792844)：真人实拍与 AI 特效融入中式科幻世界，巨龙与人物同框。
- [Pencak Silat 30s 10 镜头](https://github.com/BeatAPI/awesome-seedance-2-6-prompts)：自由格式与 Seedance 语法对比。
- [Diamond Saloon 西部对峙](https://github.com/BeatAPI/awesome-seedance-2-6-prompts)：23 节点多参考压力测试。
- [2002 年高考后怀旧 MiniDV](https://x.com/BubbleBrain/status/2133644338244813129)：5 段时间码叙事，中文对白口型。
- [1987 讽刺科幻电视广告](https://github.com/BeatAPI/awesome-seedance-2-6-prompts)：Seedance 2.6 Flash 9:16 广告。

更多案例见 [SYNCED_CASES.md](SYNCED_CASES.md) 与 `data/cases.json`。

## 数据来源

本仓库通过 [sources.yml](sources.yml) 配置上游，由 [sync.py](scripts/sync.py) 自动合并去重。上游包括 BeatAPI、Hugging Face `apimodels/seedance-2-6-prompts`、Evolink、LearnPrompt、ZeroLu、YouMind 等公开仓库。各条案例保留作者、原帖链接与来源署名。

## 友链

- [LINUX DO](https://linux.do/) —— 感谢社区佬友对开源分享的支持与讨论氛围。
- [awesome-seedance-2.5-prompts](https://github.com/xianyu110/awesome-seedance-2.5-prompts) —— 2.5 案例库（含通用提示词）。
- [awesome-seedance-2.0-prompts](https://github.com/xianyu110/awesome-seedance-2.0-prompts) —— 2.0 案例库。

## 免责声明

- 本仓库为**非官方**学习索引，与字节跳动 / 火山引擎无隶属关系。
- 提示词、示例图与视频版权归原作者 / 上游仓库；镜像仅供教育索引，请勿商用盗用。
- 模型能力、价格、限额以官方最新文档为准，本 README 可能滞后。
- 生成内容须遵守当地法律与平台使用政策。

## License

教程与仓库编排代码采用 [MIT](LICENSE)。第三方提示词与素材保留原权利。
