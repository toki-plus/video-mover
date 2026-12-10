# Video Mover · 多平台视频发布工作流

[English](./README_en.md)

把一个视频从本地素材送到多个发布队列。Video Mover 将素材监听、格式处理、标题与标签草稿、定时发布和任务日志串起来，方便一个人管理多平台内容，或让团队复用同一套分发流程。

公开 Python 源码与示例配置。仓库提供 Windows 启动脚本；接入平台前先核对各平台当前的登录、上传和发布要求。

请仅连接你有权控制的账号，并发布你有权使用的素材。

[项目背景](#项目背景) · [界面截图](#界面与操作演示) · [操作说明](#按界面和流程使用) · [快速开始](#快速开始) · [联系作者](#联系作者)

## 项目背景

跨平台内容运营通常包含多个相互割裂的步骤：素材进入、格式处理、文案整理、发布时间安排和逐平台上传。重复的人工操作不仅耗时，也容易造成命名、参数和发布记录不一致。

Video Mover 将这些步骤抽象为可组合的任务模块，以便对流程进行自动化、监控和扩展。项目的目标不是替代创作环节，而是把"处理—文案—调度—发布"这类确定性的重复劳动交给流水线，让人保留在素材选择与内容终审环节。

## 适用人群

要把自有视频发到多个平台的个人创作者，以及负责统一处理素材和排期的内容团队。

## 实际使用示例

把一段有权发布的成片放进监听目录。处理流程准备发布素材，填好各平台需要的文案，再按配置执行上传。跑完后查看任务日志，知道哪一步完成、哪一步需要回头处理。

## 界面与操作演示

<p align="center">
  <img src="./images/cover_script.png" alt="脚本运行展示" width="800"/>
  <br>
  <em>脚本运行过程展示</em>
</p>

<p align="center">
  <a href="https://www.bilibili.com/video/BV1txQeYyEEz" target="_blank">
    <img src="./images/cover_demo.png" alt="软件界面演示" width="800"/>
  </a>
  <br>
  <em>软件界面（点击封面跳转 B 站观看演示视频）</em>
</p>

## 主要能力

- <strong>目录监听与任务触发</strong>：基于 Watchdog 持续监听指定素材目录，日志记录文件变化，实际处理由调度任务触发。
- <strong>内容差异化处理工具箱</strong>：基于 FFmpeg / OpenCV 的可配置处理链，覆盖自动字幕、自定义标题、背景音乐（BGM）、画中画（PIP）、静音剪辑、镜像、旋转、裁剪、淡入淡出、画质调整，以及背景模糊、帧交换、颜色偏移、纹理噪声等数十种视觉处理项。所有功能独立可配、自由组合，服务于二次创作与素材规范化场景。
- <strong>GPU 加速</strong>：在兼容环境下调用 NVIDIA 显卡进行硬件编码加速，显著缩短批量处理时间。
- <strong>AI 文案草稿生成</strong>：接入阿里云百炼大模型，分析视频内容后生成标题与标签草稿，发布前由人工终审确认后使用。
- <strong>任务队列与定时调度</strong>：通过 APScheduler 配置任务队列与发布时间表，统一维护执行状态。
- <strong>多平台发布适配</strong>：基于 Playwright 的浏览器自动化，适配 TikTok、抖音、快手、哔哩哔哩、视频号和小红书等平台的上传流程，自动完成登录态复用与表单填写。
- <strong>可扩展架构</strong>：通过插件与 Handler 结构扩展处理步骤及上传适配器，新增平台或处理项无需改动主流程。
- <strong>日志与状态记录</strong>：完整记录任务日志与执行状态，便于失败定位与流程复盘。

## 按界面和流程使用

### 素材目录与排期

先设置素材目录、处理后的文件目录、时区和排期。目录监听能在日志里记录发生变化的文件。到时后，调度任务才按配置的时间范围寻找并处理素材。

### 素材处理与文案

先用一段自己有权发布的短视频跑一次。确认成片的尺寸、字幕和配乐，再检查标题与标签草稿。有字幕或文案需要调整时，先修改素材或配置，确认后再安排上传。

### 上传与日志

上传由独立脚本运行。日志能区分处理阶段、脚本开始和退出状态。脚本退出成功后，仍可到平台后台核对稿件是否提交、发布或待审核。

## 快速开始

### 环境要求

- Windows
- Python 3.12+
- Node.js 22.x
- FFmpeg（需加入 `PATH`）
- Chrome

### 安装

1. 克隆仓库：

   ```bash
   git clone https://github.com/toki-plus/video-mover.git
   cd video-mover
   ```

2. 运行 `setup.bat`，自动安装 Python、Node.js、Playwright 与相关依赖。建议在独立虚拟环境中运行。

3. **依赖补丁（关键步骤）**：为兼容目标平台接口，需对虚拟环境中的两处第三方库做小改动：
   - `f2/apps/tiktok/handler.py`（约 389 行）：`params={"cursor": cursor, ...}` 改为 `params={"cursor": int(cursor), ...}`；
   - `f2/utils/utils.py`（约 200 / 690 行）：扩展日期字符串解析逻辑，同时兼容 `YYYY-MM-DD` 与带时间的格式；
   - `tencent_uploader/main.py`（约 191 行）：将页面跳转等待超时由 1500ms 提升至 10000ms，避免慢网络下误判失败。

### 配置

1. 在 `my_apps.yaml` 中配置输入目录、目标平台、账号文件、代理和调度参数。
2. 如启用 AI 文案功能，通过安全的本地配置方式提供 API Key，切勿提交到仓库。
3. 首次运行平台适配器时，根据提示完成账号登录与 Cookie 初始化。

### 运行

双击 `start.bat`，或执行：

```bash
python main.py
```

程序会自动打开浏览器并执行任务，按提示完成首次登录即可进入自动化流程。

## 工作流

```text
Content input
    -> File watcher
    -> Video processing
    -> Metadata generation
    -> Scheduling
    -> Platform adapters
    -> Execution logs
```

## 技术设计

- `main.py`：任务编排、文件管理、调度与插件入口
- `Dedup/`：基于 FFmpeg、OpenCV 的视频处理模块（对应上方工具箱的各项处理）
- `Upload/`：各平台上传适配器与账号配置
- `my_apps.yaml`：应用与网络参数配置（输入目录、目标平台、代理、调度等）

主要技术：Python、FFmpeg、OpenCV、Playwright、Watchdog、APScheduler、LLM API。

## 当前限制

- 平台页面和接口发生变化时，上传适配器可能需要同步更新。
- 部分上游依赖存在版本兼容要求，建议固定依赖版本并使用隔离环境。
- 项目尚未建立完整的自动化测试与 CI，生产使用前应进行小规模验证。
- API Key、Cookie 和账号配置不应提交到 Git 仓库。

## 特别鸣谢

<p align="center">
  <a href="https://www.ipwo.net/?ref=githubvideomover" target="_blank">
    <img src="images/IPWO.png" alt="IPWO" width="800">
  </a>
</p>

<p align="center">
  <b><a href="https://www.ipwo.net/?ref=githubvideomover" target="_blank">IPWO</a></b>
  住宅代理提供 195+ 地区动静态住宅代理，适用于 TikTok、社交媒体运营、多平台内容分发、浏览器自动化及数据获取等场景，为开发者和运营团队提供不同地区的网络环境选择。
  <br>
  包含 HTTP(S) / SOCKS5 多协议，充裕住宅流量供免费测试，优惠码：<code>0205</code>，
  <a href="https://www.ipwo.net/?ref=githubvideomover">访问入口</a>
</p>

## 📂 更多项目

- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — 长视频智能初筛：Whisper 转写 + LLM 评分 + 人工终审，分钟级定位高光片段
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — 文案到短视频的桌面工作流，关键节点保留人工确认
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — 多模型 AIGC 视频生成流水线：文生图、图生视频、文生音乐的异步编排
- [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) — 素材库结构化与脚本重组的视频再创作工作流
- [ai-trader-for-mt4](https://github.com/toki-plus/ai-trader-for-mt4) — LLM×MT4 受控执行框架：工具约束、风控规则、状态管理与异步桥接
- [ai-trader-for-mt5](https://github.com/toki-plus/ai-trader-for-mt5) — 面向 MT5 的 AI 交易助手与 EA 工程化框架
- [auto-usps-tracker](https://github.com/toki-plus/auto-usps-tracker) — 跨境电商批量物流追踪与 Excel 报告自动化
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — 基于高帧率抽帧混合的视频再创作实验工具
- [netease-downloader](https://github.com/toki-plus/netease-downloader) — 网易云音乐下载桌面应用：扫码登录、下载队列、ID3 元数据写入

## 联系作者

如果你也对这个项目感兴趣，欢迎为它点亮一颗 Star。你的支持是我继续更新的动力。

如果你想进一步了解项目、有使用反馈，或希望探讨合作，欢迎通过[我的 GitHub 主页](https://github.com/toki-plus)联系我。

## 许可证

详见仓库中的 [LICENSE](./LICENSE)。
