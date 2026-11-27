# bella-vibe-video

面向口播创作者与自媒体团队的 **4K 风格化视频素材（B-roll & 透明叠加包装）全自动生成 Skill**。

本仓库将开源代码电影风格库 `lemo-opuscar` 完整深度内嵌至 `skills/bella-vibe-video/assets/lemo-opuscar/` 下，用户只需输入**口播文案**与**画幅要求**，Skill 即可全自动分析语义结构、智能选定最契合的视觉风格（附画面演绎构想与现有 Demo 参考），直接渲染出 **4K 分辨率**的视频素材。

---

## 核心特性

- **免拍板全自动智能导演**：自动解析口播文案的信息结构（工具横评、排行榜、数据对比、原理拆解、流程演进等），从内置 99 种程序化风格中选定最佳视觉方案并一气呵成完成 4K 渲染；当用户主动要求先挑风格时，亦支持展示备选 Demo 与画面演绎供人工拍板。
- **原生真 4K 多画幅自适应**：支持 `9:16`（`2160x3840`）、`16:9`（`3840x2160`）、`3:4`（`2160x2880`）、`4:3`（`2880x2160`）与 `1:1`（`2160x2160`），基于短边比例尺 `S = min(W, H) / 1080` 动态缩放排版与预留字幕/章节条安全区。
- **多段落系列片均衡母版**：支持将长篇口播按最小自然段落拆分为 `<= 8s` 的独立高光片段依次生成，通过共享色彩与动效令牌（Design Tokens）保证全片风格和谐统一。
- **真人出镜 4K 透明底（Alpha 通道）直出**：凡涉及真人出镜叠加（如头顶弹名牌、对比卡、上半屏动效演示 + 下半屏真人出镜），直接渲染输出 **Apple ProRes 4444（`yuva444p10le`）透明底 `.mov` 素材**，真人区域 `100% Alpha = 0` 纯透明，无任何假人或线框占位元素，拖入剪映专业版 / Final Cut Pro / Premiere 即可无损叠加。
- **一键同步开源上游更新**：内置 `sync_upstream.py`，随时拉取 `lemomo-ai/lemo-opuscar` 最新风格与引擎改进并自动完成静态校验净化与运行时缓存刷新。

---

## 目录结构

```text
bella-vibe-video/
├── README.md
├── LICENSE
└── skills/
    └── bella-vibe-video/
        ├── SKILL.md                           # Skill 核心工作流指令
        ├── agents/openai.yaml                 # Agent UI 元数据
        ├── references/                        # 4K 规格、风格映射与透明底编写规范
        ├── scripts/
        │   ├── bella_vibe.py                  # 环境准备、风格匹配、4K 静帧抽检与 MP4/MOV 渲染引擎
        │   ├── render_4k.mjs                  # 无头 Chromium 多进程并发 4K H.264 / ProRes 4444 Alpha 渲染器
        │   └── sync_upstream.py               # 上游 lemo-opuscar 仓库一键同步与净化工具
        ├── assets/
        │   ├── templates/broll-4k-starter/    # 4K 响应式起始模板
        │   └── lemo-opuscar/                  # 完整内嵌的 lemo-opuscar 风格与渲染工具库
        └── evals/evals.json                   # 行为验证样本集
```

---

## 快速使用

### 1. 一键安装（推荐）

```bash
npx -y skills add SucRunBug/bella-vibe-video -g --all
```

若使用本地克隆 + `dbs-install-skill` 挂载：

```bash
~/.agents/skills/dbs-install-skill/scripts/install-skill.sh link "/path/to/bella-vibe-video/skills/bella-vibe-video"
```

或在支持 Agent Skills 的客户端中直接调用 `$bella-vibe-video`：

> 使用 `$bella-vibe-video` 按最小段落拆分我的竖屏口播文案，单段控制在 8 秒以内，涉及真人出镜环节生成透明底素材，渲染全套 4K 视频片段。

### 2. 常用脚本命令

```bash
# 环境自检与运行时引擎初始化
python3 skills/bella-vibe-video/scripts/bella_vibe.py doctor

# 按口播文案匹配推荐风格与现有 Demo
python3 skills/bella-vibe-video/scripts/bella_vibe.py match --script "6款 AI Agent 工具从夯到拉横评" --aspect 9:16

# 同步更新内嵌的 lemo-opuscar 开源仓库到最新版本
python3 skills/bella-vibe-video/scripts/sync_upstream.py --sync
```

---

## 参考与致谢（Acknowledgements）

本 Skill 的底层程序化视觉风格库、核心浏览器帧捕获底座与导演技法文档完整基于并致谢开源项目 **Lemo-Opuscar**：

- **上游开源仓库**：[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)（Created by Lemomo / SecondFirst Pty Ltd, trading as LemoLab）
- **风格在线画廊**：[https://lemomo-ai.github.io/lemo-opuscar/](https://lemomo-ai.github.io/lemo-opuscar/)
- **协议说明**：本仓库新增的 `bella-vibe-video` 编排脚本、4K ProRes 4444 Alpha 透明渲染扩展与模板遵循 [MIT License](LICENSE)；`skills/bella-vibe-video/assets/lemo-opuscar/` 内嵌内容遵循上游仓库原始许可条款（代码部分为 MIT License，风格文档与示例海报/资产详见其目录内 `LICENSE` 与 `LICENSES/`）。感谢 LemoLab 团队及社区贡献者打造如此出色的代码视觉艺术库！
