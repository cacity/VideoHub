# 视频转录工具 (Video Hub)

**当前版本: v0.8.1（源码版）**

简体中文  | [English](./README_en.md)

## 推广信息

**[【腾讯云国际站】热门产品特价售卖中](https://curl.qcloud.com/omyqRoyi)**

[活动直达链接](https://www.tencentcloud.com/act/pro/cps?intl_cps_key=e1a0822cb5be9ecfbd85a08328435cb6)

## v0.8.1：整组图集下载与 PeanutDL 备用来源

更新日期：2026-11-27。完整说明见 [v0.8.1 更新说明](./docs/release-v0.8.1.md)。

- **新增备用来源**：视频和图集按 F2 → DLPanda → HelloTik → PeanutDL 有限回退，第三方请求不携带抖音 Cookie。
- **保存整组图片**：自动识别图文分享链接，按顺序和真实格式保存全部图片，显示已保存/总张数；不再将合成视频当成图集完成。
- **完整性与续跑**：逐张校验可解码，失败尝试备用地址或后续来源，缺图不报完成，重复下载复用有效文件。图片保存在 `<标题_作品ID>_images/<来源>/`，完成后生成数量清单。

已用用户提供的10张图集验证 PeanutDL 与 HelloTik 整组下载成功；本次样本中 PeanutDL 图片长边为3240像素。更新源码后重启 VideoHub；现有 EXE 需另行打包。

## v0.8.0：字幕阅读、视频截取与下载完善

更新日期：2026-11-25。完整说明见 [v0.8.0 更新说明](./docs/release-v0.8.0.md)。

- **字幕阅读更灵活**：字幕文稿可放右侧或下方，支持拖动调整宽度、一键收起工具栏、当前句置顶跟随，以及画面字号、位置、中英字号差和文稿间距调节。
- **学习资料更好管理**：资料库按目录分组并记忆折叠状态，支持移出与重新导入恢复；可在播放器设定起止点，导出独立 MP4 片段。
- **启动与转录修复**：模型按需加载，减少开窗等待；修复首次转录导入异常及片尾少量字幕越界导致的导入失败，在线视频选项统一为“转录并生成字幕”。
- **抖音备用下载**：按 F2 → DLPanda → HelloTik 自动回退，DLPanda 媒体地址失效时也可切换，第三方请求不携带抖音 Cookie。

**升级方式：更新源码并重启 VideoHub，再 Ctrl+F5 刷新学习页。现有 EXE 需另行重新打包。**

VideoHub 是一个基于 PyQt6 的本地视频处理与智能剪辑工作台，支持 **YouTube、Twitter/X、抖音/TikTok、Instagram、Bilibili** 等平台及本地媒体。除了视频下载、音频提取、Whisper 转录、双语字幕、字幕翻译、**AI 配音**和内容摘要，它还通过供智能助手调用的项目级 Skills，提供基于字幕与画面证据的故事剪辑、影视解说、连续剧批量自动剪辑、音乐卡点、多画幅封面和完整发布包。桌面端同时支持批量处理、闲时队列和剧集目录项目化管理，让多集视频可以按统一配置分阶段处理、复用中间资源并持续调整。

源码版新增 **[视频学习](docs/video_learning.md)**：把下载或本地视频变成可阅读字幕、随时提问、积累笔记的学习工程。新增能力与本次修复见下方更新记录。

## v0.7.0：会议录屏与学习流程完善

更新日期：2026-11-06。完整说明见 [v0.7.0 更新说明](./docs/release-v0.7.0.md)。

- **会议翻译与录屏**：新增Windows整屏/固定区域录制、系统声音、可选实时英中字幕；结束后保存视频、独立字幕和学习工程，并可从完整录音补转写与翻译。见[使用指南](./docs/meeting_recorder.md)。
- **多视频目录学习**：同一目录可复选导入多个视频，自动关联各自同名字幕，分别保存进度、笔记、AI记录与字幕版本。
- **AI失败恢复**：对话与脑图显示失败原因，支持重试并复用已完成章节；结构化输出截断时有限重试，重生成失败保留已有脑图。
- **右侧面板调宽**：AI对话、笔记、大纲与脑图面板可扩大到窗口宽度的80%，同时为视频区保留至少320像素，并恢复已保存宽度。
- **抖音下载修复**：媒体地址被拒绝时尝试备用地址及一次重新解析，校验下载完整性并整理错误日志；不代表F2接口403已恢复。

**升级方式：重启源码版VideoHub，再Ctrl+F5刷新学习页。** 会议模块需可选独立环境；首版不含麦克风采集或暂停续录。本次源码更新包含学习、抖音与本地文件入口改进；GitHub Release、EXE安装包和官网发布单独进行。

## 2026-11-06 更新：本地文件合并与抖音系列下载（源码版）

- **本地文件**：本地视频、音频和文本合并为一个标签，自动识别类型，共用处理按钮和日志；保留视频目录批处理、字幕烧录和音频提取。
- **抖音系列与学习归档**：文件名始终保留作品ID，避免同名或长标题误判重复；启用转写、字幕或摘要后，原片和产物统一保存在 `workspace/learning/projects/douyin_<作品ID>/`。纯下载沿用所选抖音目录，旧文件保留。
- F2返回403后会回退到DLPanda，并在本次运行中暂停尝试F2共15分钟；新建下载器同样生效，更换Cookie/代理配置后可立即再试。日志标明作品ID、实际解析来源、保存路径和本地文件复用状态，区分“解析完成”与“文件已就绪”。此调整不代表已修复F2接口本身。
- 媒体地址返回401/403/404/410或HTML时，视频先尝试已有备用地址，仍不可用则重新解析并重试一次；重复失败会明确报错，不会无限重试。新旧解析须是同一作品，失败后清理残片；有明确长度的未压缩响应会校验下载大小。
- F2调用中的错误日志及下载错误不再打印完整签名地址，移除正常操作时重复的模块状态提示，保留状态码与回退信息。Cookie不会转发到DLPanda或无关CDN。
- 抖音与本地文件检查使用替身网络/媒体及隔离Qt验证；未确认平台F2接口已恢复，也未实际重下日志中的失败作品。完整验证记录见[开发日志](./docs/development_log.md)。重启源码桌面程序加载修复，已有EXE需重新打包。

## 新增：会议翻译与录屏（Windows源码版）

- 在“会议翻译与录屏”选择屏幕或固定区域，三秒倒计时后录制系统声音和画面；支持停止、时长显示、保存目录与意外中断后的恢复封装。
- 可同时显示英文/中文字幕，选择本地离线翻译或DeepSeek官方API。字幕识别/翻译失败不影响原始录制；首版不采集麦克风。
- 停止后生成视频、独立中英文字幕和学习工程。可从完整原始录音重转写、翻译，再进入已有学习页问答、笔记、大纲与脑图；旧字幕保留。
- 模块使用独立可选环境，可以复用已有MeetingCaption环境与模型，原工具保持可用；无需向VideoHub主环境安装PySide6。安装、操作和验证边界见[会议录屏指南](docs/meeting_recorder.md)。已有EXE需重新打包。

## v0.6.0：视频学习、脑图与字幕版本管理

更新日期：2026-11-02。此版本汇总近期视频学习功能及修复；完整操作、升级方式和验证范围见 [v0.6.0 更新说明](./docs/release-v0.6.0.md) 和 [视频学习指南](./docs/video_learning.md)。

| 功能 | 本版更新 |
| --- | --- |
| 视频学习工程 | 新增网页学习工作台和桌面入口。支持一个视频与多份字幕组成目录工程；YouTube视频下载自动按工程保存，旧下载可复用。 |
| 播放与布局 | 全屏保留字幕，播放器按视频比例缩放；左右栏可折叠、拖动调宽，视频高度可拖动；资料标题单行省略。 |
| 多语言与字幕样式 | 原文、中文分别保存，可选择英文/中文/双语/隐藏；支持滚动文稿、搜索、逐句定位和循环，调整字体、字号、颜色及背景等样式。 |
| 已有字幕补翻译 | 在学习页选择已有英文版本，确认DeepSeek/Kimi后生成独立中文SRT，无需重新下载或转写。 |
| 字幕版本管理 | 查找工程、旧公共目录及学习副本中的SRT/VTT/ASS/SSA；双语文件按语言复用，重新导入/翻译保留历史，切换原文与译文版本。 |
| 视频AI助教 | DeepSeek/Kimi依据全片字幕、当前进度或选句回答，引用可跳转；联网检索词可留空使用问题，失败保留草稿并显示原因。 |
| 笔记、章节与脑图 | 保存时间戳笔记、字幕摘录和AI回答，生成章节与全片脑图；脑图支持折叠、缩放、时间跳转和Markdown/JSON导出。 |
| Markdown与快捷键 | AI回复、流式内容和笔记正确渲染Markdown；支持F全屏、C/X每步±0.1×、S字幕显隐等快捷键，增加连续操作处理与页面自检。 |

同时修复重复字幕叠加、片尾小幅时间越界误拒绝、字幕选择恢复旧值等问题。字幕、笔记、进度和偏好保存在本机；AI操作使用已配置的服务。

**升级：重启源码版VideoHub，再Ctrl+F5刷新学习页。现有EXE不会自动更新，本次尚未重新打包或创建GitHub Release。** 推送前重新验证：前端38项、学习相关后端69项测试通过；TypeScript/Vite构建通过。模型测试使用替身，真实AI译文/脑图质量和本轮新增界面的视觉体验仍待确认。快捷键最近一次用户确认C恢复，其他键及再次重启后的稳定性尚待本轮现场确认。

以下保留各轮修改及当时的验证记录。

## 2026-11-02 更新：学习页补翻译与字幕版本（源码版）

- 在“字幕文稿”旁点击**翻译已有字幕**，确认当前原文版本和 DeepSeek/Kimi 后开始翻译，不用重新下载或转写。生成独立中文字幕，沿用任务进度、停止和错误提示。
- 展开**字幕版本**，分别切换原文/译文；查找工程目录、公共字幕目录及学习字幕副本中的 SRT/VTT/ASS/SSA。展示文件名、格式、时间和路径，双语文件可分别提取原文或中文复用；“重新查找字幕”可发现后来新增的文件。
- 导入替换、重新翻译保留旧版本；重新打开工程保留已选版本、播放进度与笔记。修复字幕下拉框在保存进度期间恢复旧值、导致选择不生效的问题。
- 38项前端测试、66项学习相关后端测试通过；补充翻译失败/取消/原文变更回归后4项专项复测通过。已重新构建前端；真实AI翻译与浏览器视觉待体验。**重启源码版VideoHub，再Ctrl+F5刷新学习页**；已有EXE需重新打包。

## 2026-11-02 更新：快捷键松开事件补偿（源码版）

用户自检确认页面只收到C松开事件，未收到按下事件。播放器现在支持在已点击/聚焦的视频区域补执行一次松开事件；正常按下/松开只执行一次，输入框/组合键/弹窗保护保留，窗口失焦时清理。若按下事件全被阻止，每次松开只补一步，不模拟长按连续触发。35项前端测试及构建通过，Ctrl+F5刷新后点击视频即可体验，无需为本轮重启服务；用户已确认C恢复调速，其他键和再次重启待确认。

## 2026-11-02 更新：视频脑图与 Markdown 阅读（源码版）

- **脑图标签**：在AI对话、笔记、大纲之后新增脑图，使用当前DeepSeek/Kimi配置处理全部原文字幕，先复用分段分析，再按语义组织主题和分支。结构明确时显示逻辑脑图；多话题内容显示主题图，不要求强行套用因果关系。
- **交互与导出**：分支折叠/展开、50%–180%缩放、可滚动大图、按节点时间回看，支持Markdown/JSON导出。覆盖范围及结构说明可见；字幕变更后需重新生成，重复打开复用缓存，重新生成失败保留上一份有效图。
- **Markdown修复**：历史与流式AI回复、笔记均支持标题、嵌套列表、强调、引用、表格和代码块；视频引用仍可跳转。页面不执行模型返回的HTML或危险链接，也不自动加载外部图片。原消息/笔记正文不改写。
- 已通过34项前端、57项学习/下载/资源后端测试，TypeScript/Vite及静态检查通过。AI生成使用替身验证，未发起付费模型请求；脑图视觉与实际模型生成待用户使用确认。**请重启源码版VideoHub，再Ctrl+F5刷新学习页，以加载新增脑图后端。** 只刷新即可先看到Markdown修正；旧服务脑图页会提示重启。现有EXE未更新。

## 2026-11-02 更新：学习页重新打开与页面自检（源码版）

- 桌面入口每次使用新的打开标记；学习页HTML禁止缓存，减少重启服务后复用旧页面的情况。这两项Python变更需重启源码桌面程序加载，未重启正在运行的GUI。
- 页面右下角新增独立的“页面自检”，无需依赖学习主界面即可显示前端构建编号、应用/播放器/监听状态、按下与松开事件、脚本错误类型，并复制诊断。诊断仅本页临时显示，不记录输入文本或错误原文，不上传。
- 后续用户自检确认新版已加载、KeyC按下/松开均收到且无脚本错误，但视频未响应。现将自检与快捷键统一到HTML启动阶段的同一监听入口，避开后注册的处理器被中途事件分发截断的问题；自检增加处理判断与执行结果，防止“已绑定”被误认为“已执行”。
- 前端28项、学习后端34项、生产构建及静态检查通过；模拟三次重开并更新会话，以及一个中途stopImmediatePropagation的失效路径。后者旧版失败、新版通过；用户随后确认C可调速，X/S/F及再次重启尚待确认，不归咎某个扩展。

## 2026-10-31 更新：快捷键长按与连续调节（源码版）

- `C` / `X` 支持长按连续加减速，每步0.1×；`←` / `→` 支持长按连续跳转，每步5秒。长按重复事件最多约每180毫秒处理一次，快速分次按下仍逐次响应。
- `F` / `S` / `M` / 空格在按住期间只切换一次，松开后再按可再次切换。输入区、导入窗口与控件自身的方向键操作继续保留。
- 倍速立即作用于视频，一轮连续调节在停止250毫秒后保存最终值；暂停、切换资料或页面离开时提前保存。前端24项测试及生产构建通过；本轮长按行为尚待用户Edge现场确认。已构建，刷新学习页加载，无需重启服务。

## 2026-10-28 更新：独立语言字幕与学习页样式（源码版）

- **联网提问反馈修复**：勾选“联网补充”后可直接发送问题，检索词留空时使用问题前128字，也可另填具体概念覆盖。发送前显示实际检索词，只向搜索服务发送检索词；输入框旁显示提交中或失败原因，失败保留问题供重试。
- **学习快捷键**：`F` 全屏，`C` 加速0.1×，`X` 减速0.1×，`S` 显示/隐藏画面字幕；空格播放/暂停，`←` / `→` 跳转5秒，`M` 静音。中文输入法下的非文本区域也支持字母键，调整倍速/字幕下拉框或字号滑块后仍可使用；文本输入和导入窗口不拦截，控件保留空格/方向键。播放器下方有说明及“点击这里启用快捷键”按钮；倍速限制0.25–3×并保存，字幕恢复本页中该视频上次显示的语言。快捷键仅改前端，构建后刷新页面生效。
- **中英文分文件**：新转写、双语翻译流程额外保存纯原文和纯译文 SRT，文件名含 `.source.en.` / `.target.zh-CN.`（按实际语言变化）。原有混排 SRT/VTT/ASS 继续供烧录等流程使用。
- **兼容已有学习资料**：打开视频时，为已登记字幕生成独立语言副本；工程内保存在 `subtitles/learning_tracks/`，无工程或目录不可写时保存在本机学习库。保留原字幕、引用、笔记和播放进度；不同内容生成不同文件，不覆盖旧版本。
- **语言选择与下载**：原文、译文轨道分别筛选，画面可选英文、中文、双语或关闭；展开播放器下方“字幕文件与样式”即可分别下载 SRT。
- **页面设置样式**：可调整字号、字体、原文/译文颜色、背景深度、行距、粗体、描边阴影和顶部/底部位置；按视频保存，普通与全屏画面共用，不改写字幕文件。

本轮后端与前端验证结果见[开发日志](./docs/development_log.md)。自动浏览器访问受到策略限制，新增设置面板的实际视觉效果尚未验收。已打开的源码桌面程序需要重启后加载新后端；现有 EXE 未更新。

快捷键后续验收：用户已在 Edge 确认 `C / X / S / F` 的加速、减速、字幕显隐和全屏均可用。前端共19项测试通过，新增整页DOM事件绑定回归；“快捷键”内保留按需开启的按键检测，文字输入内容不记录，也不上传。字幕样式面板的视觉验收状态不因此改变。

## 2026-10-27 更新：视频学习与下载工程（源码版）

本次完成视频学习六阶段首版，并修正播放器两侧留黑、下载视频与字幕分散的问题。**本次功能尚未打包到现有 EXE；已打开的源码桌面程序需要重启，才能使用新的下载流程。**

### 新增视频学习功能

| 功能 | 本次更新内容 |
| --- | --- |
| 本地学习页面 | 新增“视频学习”桌面标签页，在线视频和下载历史也可直接进入；支持长视频拖动、倍速、字号和播放进度恢复。 |
| 多语言字幕 | 支持原文、中文、双语或关闭；画面字幕与滚动文稿可分别设置，支持搜索、时间戳跳转、选句和逐句循环。读取 SRT、VTT、ASS、SSA，并保留多个语言/版本供选择。 |
| 视频 AI 问答 | 接入 DeepSeek/Kimi，可围绕当前播放位置、选中字幕或全片提问；长字幕先完整分块分析，再结合章节与相关原文回答，时间引用可点击回看。 |
| 时间戳笔记 | 支持手写笔记、字幕摘录、收藏 AI 回答、标签、编辑和 Markdown 导出；笔记保留视频时间与引用来源。 |
| 联网补充 | 默认关闭；开启后使用明确检索词查询外部来源，显示网页出处。聊天模型和搜索服务可分别选择。 |
| 学习资料准备 | 支持章节大纲、资料库搜索、无字幕时使用 Whisper 转写，以及为不兼容编码生成浏览器预览。 |

### 学习助手宽度与失败重试（2026-11-04）

- 右侧AI对话、笔记、大纲、脑图共用可拖动面板；移除560像素/页面36%的旧上限，最多可占窗口80%，同时给视频区保留320像素。折叠左侧资料库可继续扩大，刷新后保留宽度；双击分隔条恢复默认。
- 修复长字幕结构分析因输出长度限制而中断的问题：结构化输出截断时，在同一模型上增加输出额度重试一次，最多8192 tokens；已完成分段复用缓存。仍失败时显示具体分段与原因，刷新后可查看最近任务；对话可“重试回答”，脑图可“重试脑图”，保留已有正文和有效脑图。重试回答沿用原问题的时间、选句、范围和联网设置，使用上方当前模型，不重复新增原问题。
- 需重启源码VideoHub并Ctrl+F5刷新。自动测试通过，真实模型重试与本轮浏览器视觉尚待验收。

### 视频工程与多视频课程目录

- **下载自动建工程**：YouTube 单视频、批量和播放列表处理勾选“下载视频”后，默认保存到 `workspace/learning/projects/<视频ID>/`；视频、字幕、音频、转写、摘要和带字幕成片放在同一工程内，重复处理复用已有工程。
- **目录批量导入（2026-11-04）**：同目录可放多个视频和配套字幕；选择“导入视频 → 视频工程（目录）”，扫描后默认全选，也可只勾选部分，点击“导入所选视频及字幕”。导入后在左侧资料库切换，每个视频分别保存进度、字幕版本、笔记和AI记录。单个失败会显示原因，其他视频仍可学习。
- **字幕对应规则**：单视频目录自动识别全部字幕；多视频目录只匹配各自同名字幕，如 `lesson1.mp4`、`lesson1.en.srt`、`lesson1.zh-CN.srt`，字幕也可放在 `subtitles/`。学习生成的版本按视频独立保存，避免串到另一视频。视频名称无法区分时提示重命名。
- **复用旧下载**：从下载历史进入学习页时，自动复制整理匹配的字幕，保留旧文件；迁移已有学习记录时保留身份、笔记和进度，同名但内容不同的文件不会被静默覆盖。
- **工程可移动**：`videohub_learning.json` 使用相对路径；多视频目录自动保存集合清单，为每个视频保留独立编号，兼容已有单视频工程。整个目录移动后，在同一本机学习库重新导入可恢复各自记录。详情见[学习指南](./docs/video_learning.md)。本次更新需重启源码程序并刷新学习页。

```text
workspace/learning/projects/<视频ID>/
  视频.mp4
  subtitles/               # 原文、翻译及润色字幕
  audio/                   # 按处理选项生成
  transcripts/
  summaries/
  videos_with_subtitles/
  videohub_learning.json
```

### 本次修复与稳定性改进

- **单行资料与可拖动布局**：左侧每个视频只占一行，长标题省略，悬停查看全名与进度；左右侧栏边界可拖动调整宽度，播放器下方拖动条可按原片比例放大/缩小。尺寸刷新后保留，双击拖动条恢复默认，窄屏自动适配。
- **全屏字幕与紧凑布局**：播放器右上角“全屏”、双击画面或聚焦播放器后按 `F`，会将视频和字幕一起全屏；`Esc` / `F` 可退出。标题缩小为16px（窄屏15px），顶部“资料库”“学习助手”可独立折叠左右侧栏并记住状态，保留面板中的未发送内容。
- 播放器宽高按原片实际比例一起缩放，消除容器额外造成的左右黑边，不裁切或拉伸画面；长文件名自动换行，避免撑宽页面。
- 双语 SRT/VTT 的独立中英文行自动拆轨，避免双语模式重复显示英文；译文优先使用润色版，其他版本仍可切换。
- 下载的仅视频、原生字幕、Whisper、旧文件复用和失败返回分支都会刷新工程清单；修复原生字幕生成摘要时调用不存在函数的问题。
- Whisper 增加跨进程执行锁，避免学习服务与桌面同时堆叠转写任务；自动转写会裁剪或剔除超出原片时长的时间码并提示，手动导入明显越界的字幕会报错。
- 学习页面启动时延迟加载机器学习模块，减少无关模型加载。

### 启动与验证

安装仓库现有 Python 依赖并配置 FFmpeg 后，在仓库根目录执行（前端构建还需 Node.js/npm）：

```powershell
cd frontend
npm ci
npm run build
cd ..
python -m src.learning_server
```

打开 `http://127.0.0.1:8767/learn`；也可构建前端后运行 `python main.py`，从“视频学习”标签页进入。AI 问答需在本机 `.env` 配置 `DEEPSEEK_API_KEY` 或 `MOONSHOT_API_KEY`（也接受 `KIMI_API_KEY`），配置后重启学习服务；本地播放和已有字幕阅读不需要模型密钥。

字幕片尾兼容修复：平台字幕比视频晚结束不超过5秒，且每句从视频内开始时，自动对齐片尾并显示提示，保留原始文件；明显超时字幕仍拒绝加载。已用真实59分钟视频验证10个字幕轨道正常导入。

画面字幕去重修复：中英文分别按所选轨道的时间轴显示当前句，重叠自动字幕不再把同一段译文叠加多次，也不会提前显示后一句；完整文稿和其他备选字幕保留。普通模式的四种字幕显示及全屏中文已用真实视频验证，刷新即可生效。

本次累计验收：**131 项后端测试、3 项前端测试通过**；TypeScript/Vite 构建、Python 编译及静态检查通过。此前桌面 13 个标签页、真实 4K 视频宽窄屏比例与布局已验证。DeepSeek 问答、大纲、翻译和搜索已实际联调；**Kimi 适配与错误路径已测试，尚未使用真实密钥联调**。下载分支使用模拟下载进行回归，本轮未重新下载整条 YouTube 视频。

聊天、笔记和进度保存在本机 `workspace/learning/learning.sqlite3`，素材工程目录本身不包含这些记录，跨电脑需迁移学习库或导出笔记；尚无云端自动同步或视觉理解。自动工程输出目前针对上述 YouTube 流程，其他平台专用下载和仅音频流程仍使用各自路径。完整说明见 [视频学习使用指南](./docs/video_learning.md)，实现与验证记录见 [开发日志](./docs/development_log.md)。

## v0.5.0：资源控制与选项记忆

本次版本重点改善长时间转录时的电脑可用性，并减少重复配置。完整变更、升级说明和验证结果见 [v0.5.0 更新说明](./docs/release-v0.5.0.md)。

### Whisper 转录资源保护

音频转文字不再默认占满全部 CPU 和 GPU 显存。桌面端可在 `设置 -> 转录资源设置` 选择：

- **节能**：约使用 30% CPU，GPU 显存上限默认 40%，适合边转录边办公。
- **均衡（默认）**：约使用 50% CPU，GPU 显存上限默认 60%，并降低任务进程优先级。
- **高性能**：约使用 80% CPU，GPU 显存上限默认 85%，适合空闲时批量处理。
- **仅 CPU**：完全释放显卡给剪辑、3D 或其他 AI 软件；CPU 仍受所选模式限制。

CPU 线程数和 GPU 显存比例都可以手动覆盖。同一进程最多执行一个 Whisper 转录任务，避免多个任务同时加载模型造成资源叠加。GPU 显存可以限制，但 CUDA 计算占用仍可能短时升高；需要完全避免占用显卡时应选择“仅 CPU”。

命令行也支持相同配置：

```powershell
python src/youtube_transcriber.py --audio example.mp3 --transcribe-only `
  --resource-profile balanced --whisper-device auto `
  --whisper-cpu-threads 6 --whisper-gpu-memory-percent 55
```

### 在线视频处理选项记忆

“在线视频”标签页的 8 个勾选项会在每次变化时自动保存，包括下载视频、优先原生字幕、执行转录、生成/翻译/嵌入字幕、生成文章摘要和显示翻译日志。关闭并重新打开 VideoHub 后会恢复上次选择，无需再次逐项勾选。

## 近期修复：YouTube 与 TikTok 下载稳定性

本次更新集中解决平台页面或媒体服务器策略变化导致的下载失败：

- **TikTok 页面解析回退**：当 `yt-dlp` 无法提取 TikTok 页面数据时，自动读取 TikTok 官方嵌入页元数据并下载公开视频；优先使用 `curl_cffi` 模拟浏览器请求，缺少该依赖时回退到 `requests`。
- **YouTube 403 自动恢复**：遇到媒体服务器 `HTTP 403` 或默认格式不可用时，自动切换到 `web_embedded` 客户端重新提取下载地址并继续下载。
- **更可靠的重试与报错**：升级最低 `yt-dlp` 版本，增加文件访问重试和指数等待，关闭会吞掉真实失败的 `ignoreerrors`，并针对 Cookie、代理、登录验证和 PO Token 给出更明确的处理建议。
- **回归测试覆盖**：补充 YouTube 客户端切换、TikTok 官方嵌入页、无 `curl_cffi` 兼容路径和可恢复下载参数测试。

## 作品展示 🎬

以下短样片均由 VideoHub 现有工作流实际生成，并从已完成成片中截取约 11–17 秒。**点击预览图即可播放**，可直观看到音乐卡点、影视解说、TTS 旁白、字幕和连续剧批量制作效果。

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://cacity.github.io/VideoHub/showcase/?video=beat-edit-japan.mp4"><img src="./docs/assets/showcase/beat-edit-japan.jpg" width="300" alt="日本风景音乐卡点视频样片"></a><br>
      <strong>日本风景音乐卡点</strong><br>
      卡点剪辑 · 17 秒
    </td>
    <td align="center" width="33%">
      <a href="https://cacity.github.io/VideoHub/showcase/?video=wife-elementary-school.mp4"><img src="./docs/assets/showcase/wife-elementary-school.jpg" width="300" alt="妻子变成小学生影视解说样片"></a><br>
      <strong>妻子变成小学生</strong><br>
      影视解说 · 12 秒
    </td>
    <td align="center" width="33%">
      <a href="https://cacity.github.io/VideoHub/showcase/?video=banshaku-no-ryugi.mp4"><img src="./docs/assets/showcase/banshaku-no-ryugi.jpg" width="300" alt="晚酌的流派连续剧解说样片"></a><br>
      <strong>晚酌的流派</strong><br>
      连续剧解说 · 15 秒
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://cacity.github.io/VideoHub/showcase/?video=day-of-the-jackal.mp4"><img src="./docs/assets/showcase/day-of-the-jackal.jpg" width="300" alt="豺狼的日子外语剧解说样片"></a><br>
      <strong>豺狼的日子</strong><br>
      外语剧解说 · 12 秒
    </td>
    <td align="center" width="33%">
      <a href="https://cacity.github.io/VideoHub/showcase/?video=kim-agent.mp4"><img src="./docs/assets/showcase/kim-agent.jpg" width="300" alt="金特务本色回归动作剧解说样片"></a><br>
      <strong>金特务：本色回归</strong><br>
      动作剧解说 · 11 秒
    </td>
    <td width="33%"></td>
  </tr>
</table>

> 样片仅用于展示 VideoHub 的处理结果，不代表对原始影视、音乐或画面素材拥有版权。原素材权利归各自权利人所有，请只处理和发布你有权使用的内容。

## 通过智能助手安装和使用

项目地址：[https://github.com/cacity/VideoHub](https://github.com/cacity/VideoHub)

最简单的使用方式，是把项目地址直接发给运行在本机、能够读取文件和执行命令的智能助手，让它完成克隆、依赖检查和本机配置。例如：

```text
请安装并配置这个项目：https://github.com/cacity/VideoHub
把它放到独立项目目录，检查 Python、FFmpeg 和 requirements.txt，安装缺少的依赖，
验证桌面程序和 .agents/skills 下的 VideoHub Skills 是否可用。
需要 API Key 的可选功能先告诉我如何配置，不要把密钥写入代码或提交到 Git。
```

安装完成后，在 VideoHub 项目目录中继续对话，直接提供视频链接、本地文件或剧集目录，再说明成片时长、语言、声音、字幕、画幅和发布平台即可。项目级 Skills 会根据任务自动选择下载、字幕、故事剪辑、影视解说、卡点剪辑或封面流程；如果当前客户端没有自动发现 Skills，可明确要求助手先读取 `.agents/skills/videohub/SKILL.md`。

```text
# YouTube 故事剪辑
使用 VideoHub 处理 https://www.youtube.com/watch?v=VIDEO_ID，先获取原文字幕并理解内容，
剪成 5 分钟的视频，保留原声，生成中英双语字幕，同时给出标题、文案和封面。

# YouTube TTS 解说
把 https://www.youtube.com/watch?v=VIDEO_ID 剪成 8 分钟中文解说版，使用 MiniMax 1.2x，
原声降低到 0.2，关键对话保留原声，输出 1080p 成片和完整发布包。

# 抖音视频
下载并处理 https://v.douyin.com/xxxx/，使用原视频音乐剪成 30 秒卡点视频，
从我提供的素材目录选择镜头，不烧录字幕，生成 3:4、4:3 封面和发布文案。

# 本地电影或连续剧
使用 VideoHub 处理 D:/videos/example.mp4，剪成 10 分钟影视解说；先根据字幕和画面理解剧情，
旁白主导并保留少量关键原声。或者处理 D:/series/example/ 目录下全部剧集，
每集剪成 6 分钟，沿用统一音色、封面和发布包规格，支持断点继续。
```

基础下载、转录、字幕和本地编辑无需额外的大模型服务。MiniMax、豆包 TTS、DeepSeek 润色等可选能力需要在本地环境变量或未提交的 `.env` 中配置相应凭据。请只处理自己拥有下载、剪辑和发布权利的素材。

## 智能剪辑与系列生产

最近新增的能力已经从“单次剪一条视频”扩展到可复用的系列生产：

- **连续剧配置驱动批量制作**：`videohub-film-commentary` 新增统一系列执行器。系列级 TTS、音量、画幅、封面和输出路径写入 `series_spec.json`，每集剧情、旁白、选段和发布文案写入 `episode_specs.json`，不再为每个项目复制一份 `build_episode_series.py`。
- **分阶段执行与断点复用**：支持 `preflight`、`prepare`、`render`、`package`、`audit` 和 `all`。修改单集文案后可复用未变化的证据包、视频片段、TTS 分块缓存和发布资产；预检与计划阶段不会调用外部 TTS API。
- **剧集目录项目模式**：批量处理本地剧集时，字幕、翻译、转录稿和摘要保存在原视频目录，并生成可移动的 `videohub_project.json`。后续只需给出剧集目录，Skill 会自动定位视频和最佳字幕。
- **五轨时间线精修**：本地网页工作台支持调整视频切点、原声、TTS 旁白、原声窗口和字幕；预览自适应窗口，预览区与时间线可上下拖动调整，解说字幕位置也可手动移动。

连续剧项目可先执行不会调用外部 API 的预检：

```powershell
python .agents/skills/videohub-film-commentary/scripts/run_series_commentary.py `
  "workspace/projectNNN_series" --episodes 1-12 --stage preflight
```

配置结构和完整命令见
[series-job-schema.md](./.agents/skills/videohub-film-commentary/references/series-job-schema.md)。

### 工作原理和主要 Skills

VideoHub 的智能剪辑不是简单地按固定时间截取视频，而是让大模型先阅读原文字幕和画面证据，理解人物、主题、事件与因果，再生成可验证的剪辑计划，最后由确定性脚本完成剪辑、翻译、配音、字幕和发布物料。

```mermaid
flowchart LR
    A["视频和字幕"] --> B["证据提取层"]
    B --> C["故事理解层"]
    C --> D["剪辑规划层"]
    D --> E["剪辑后翻译与可选 TTS"]
    E --> F["确定性渲染层"]
    F --> G["短视频、同步字幕和发布包"]
```

| Skill | 主要用途 | 可交付版本 |
| --- | --- | --- |
| `videohub-story-editor` | 把长视频、播客、访谈、课程或知识内容组织成几分钟、叙事完整的短片 | 保留原声的原文/双语字幕版；原声降至约 30% 的 MiniMax 或豆包 TTS 解说版；带 50-100 字文案的抖音发布包 |
| `videohub-film-commentary` | 为电影、电视剧和短剧制作第三者旁白主导的剧情解说 | 旁白与关键影视原声混合版；同步字幕；1080x1920 抖音封面、标题候选、文案、话题和完整发布包 |
| `videohub-beat-editor` | 检测音乐强拍，从长视频或素材目录选择镜头并批量制作卡点视频 | 多画幅成片、歌词字幕、封面、标题、文案和话题 |
| `videohub-cover-designer` | 为单条视频或连续剧建立统一封面体系 | 9:16、3:4、4:3、16:9 封面和小缩略图可读性预览 |

这些剪辑工作流遵循“先理解和剪辑，后重新翻译”的顺序。外文视频不会直接拿剪辑前的逐句机翻决定剧情；最终字幕根据成片时间轴重新生成，并可选用 DeepSeek 做轻度整体润色。影视解说还会保留冲突、揭露、告白、反问、笑点和告别等关键原声，让演员表演和环境声不被旁白完全覆盖。

> 智能剪辑能力通过 `.agents/skills/` 供支持项目级 Skills 的智能助手调用，并复用仓库内的 Python/FFmpeg 脚本；它们不是桌面 GUI 中的一键自动剪辑按钮。

### 可视化时间线精修

AI 完成初剪后，可以在本地网页工作台中继续精修。编辑器会直接打开已有的 `workspace/projectNNN_*` 解说项目，提供视频预览，以及视频、原声、TTS 旁白、原声锚点和字幕五条轨道。可以拖动切点和原声窗口、拆分、删除、重排片段、调整字幕、撤销或重做，并把每次保存写入独立的 `revisions/rev-*`，不会覆盖原始计划和素材。

第二阶段能力也已接入：未变化的视频片段会复用 `.story_editor_cache/segments` 缓存；修改旁白后可以只重新生成对应的 MiniMax 语音块。音量关键帧、片段淡入淡出、交叉转场、多个本地视频源和 DeepSeek 局部改写也可以在同一工作台中设置。最终输出仍由本地 FFmpeg 按保存的时间线确定性渲染。

```powershell
cd frontend
npm install
npm run build

cd ..
python src/story_timeline_server.py
```

然后访问 `http://127.0.0.1:8766/story-editor`。MiniMax 单段重生成和 DeepSeek 改写是可选功能，只有本地配置了对应 API Key 才会调用；没有密钥不影响时间线编辑、保存和渲染。

## 🔊 近期更新：MiniMax 多音色配音

VideoHub 的 AI 配音现在新增 **MiniMax TTS API** 后端。除了原来的本地 Kokoro 和 CosyVoice，用户也可以在设置中切换到 MiniMax，并从多个系统音色中选择更合适的声音。

- **多音色选择**: 支持中文男声、中文女声、新闻播音、电台主持、青年声线、成熟声线和粤语男声等预置音色
- **可试听再生成**: AI 配音页可直接试听当前音色，确认效果后再开始正式配音
- **可自定义 Voice ID**: 除预置音色外，也可以手动填写 MiniMax 控制台中的自定义 `voice_id`
- **不影响默认流程**: 未切换时仍默认使用本地 Kokoro；CosyVoice 和 MiniMax 都是手动选择的可选后端
- **适合视频解说**: 男声播音、主持类音色更适合课程、技术分享、访谈、说明类视频的中文配音
- MiniMax配音的演示视频 youtube https://youtu.be/ns-X5yUb4gE

## ✨ 加入讨论群

![](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20260713124857253.png)

## ✨ 核心功能

### 🎬 多平台视频处理

- **🎥 平台支持**: YouTube、Twitter/X、抖音、Bilibili 等主流视频平台
- **智能处理**: 支持视频/音频导入与本地处理，可选择完整视频或仅音频模式
- **精准转录**: 基于 OpenAI Whisper 的高质量语音转录技术
- **多格式字幕**: 生成 .srt、.vtt、.ass 等多种格式的双语字幕文件
- **字幕嵌入**: 支持将字幕直接嵌入到视频文件中
- **AI 配音**: 默认使用 Kokoro TTS，也可手动切换到 CosyVoice SFT / Instruct 或 MiniMax API，生成更自然的中文配音版本视频
- **故事剪辑**: 基于原文字幕和画面证据理解长视频，完成选段、重排、剪辑后翻译和同步字幕
- **影视解说**: 第三者 TTS 旁白结合关键影视原声，输出剧情解说成片和抖音封面、标题、文案、话题
- **可视化精修**: 在五轨网页时间线上调整切点、旁白、原声窗口、字幕、音量、淡入淡出和交叉转场，并按修订版本渲染
- **内容摘要**: 利用 LLM（支持 OpenAI、DeepSeek 等）智能生成文章摘要
- **视频学习（源码版）**: 视频与多份字幕组成工程，支持双语滚动阅读、DeepSeek/Kimi 问答、联网补充、时间戳笔记、章节大纲和进度恢复，详见 [视频学习指南](./docs/video_learning.md)

### 🌐 Chrome浏览器扩展

- **页面集成**: 在 YouTube、Twitter/X、Bilibili 视频页面自动添加处理按钮
- **一键加入队列**: 点击按钮即可将任务添加到闲时处理队列
- **队列管理**: 通过扩展弹窗查看、导出、清空处理队列
- **实时同步**: 通过 HTTP API 与桌面应用实时通信
- **智能识别**: 自动提取视频标题、作者、链接等信息
- **视觉反馈**: 添加成功后按钮状态变化，避免重复添加

正确安装插件后，在X/YouTube等视频网站，视频下方会出现处理按钮，后台运行主程序后，点击按钮即可把当前任务加入处理队列。

### 📱 手机本地网页下载

- **局域网访问**: 在电脑上启动轻量网页端后，iPhone/手机可通过同一 Wi-Fi 下的局域网地址访问
- **手机粘贴链接**: 手机浏览器中长按输入框粘贴视频链接，点击按钮即可触发本地下载
- **下载到手机相册**: 下载完成后页面会提供视频预览、打开视频和下载入口，iPhone 可通过 Safari 分享菜单保存到相册
- **本地保存**: 下载文件统一保存在电脑的 `workspace/mobile/` 目录，便于后续管理和清理

![](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20260616092447802.png)

启动方式：

```bash
python src/mobile_web_server.py
```

启动后终端会显示类似 `http://局域网IP:8787` 的手机访问地址。手机和电脑需要连接到同一个局域网；如果无法访问，请检查 Windows 防火墙是否允许 `8787` 端口。

## 免责声明

本项目仅供合法、合规且经授权的用途使用。使用涉及第三方平台内容、Cookie、Token、录制、导入或处理功能前，请先阅读 [DISCLAIMER.md](./DISCLAIMER.md)。

## 使用方法

### 1.处理 YouTube 视频列表

比如斯坦福CS231N这个视频列表：

```
https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16
```

![](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20251215161701139.png)

复制好视频列表连接，在软件`视频URL`中右键，会直接粘贴视频的连接。

![](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20251215161801204.png)

勾选下面的选项，可以保存视频、获取原生英文字幕；如果没有原生字幕，也可以用 whisper 做语音转字幕，勾选生成字幕并翻译，这样就有了视频和双语字幕，方便学习研究。翻译字幕使用的是谷歌翻译，翻译时间会比较久；如果列表中文件较多，可以先完成媒体处理，再选中视频目录单独进行字幕提取和翻译。下图就是显示出来的双语字幕。

![](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20251215162320373.png)

### 2.批量翻译字幕

在“本地文件”标签页点击“选择视频目录...”，程序会自动识别为目录批处理。如果目录是一部连续剧或一组相关视频，
保留“剧集项目模式”开关，生成的原文字幕、Google 初译和 DeepSeek 润色版都会写入视频目录
下的 `subtitles/`，转录稿和摘要分别写入 `transcripts/`、`summaries/`。目录中还会生成
`videohub_project.json`，使用故事剪辑或影视解说 Skills 时只需提供这个剧集目录，不必再单独
查找和填写字幕路径。普通单文件处理仍使用全局 `workspace/` 目录，不受影响。

也可以从命令行直接处理一个剧集目录：

```bash
python src/youtube_transcriber.py --video "D:/videos/my_series" --generate-subtitles
```

![](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20251215162505994.png)

### 3.抖音内容处理

在抖音PC版上点分享，复制连接，直接在`视频URL`中右键直接粘贴连接，勾选你要处理的项，可以进行媒体处理和摘要提取等。

![](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20251215162943458.png)

![](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20251215171532304.png)

### 4.处理 X 视频链接

类似这种连接，页面有一个视频。

```
https://x.com/tanchibu37099/status/2000362448982102119
```

复制好连接，在`视频URL`中右键直接粘贴连接，即可加入处理流程。

### 5.插件使用

把项目中的`chrome_extension`整个文件夹拖到Edge或者Chrome浏览器中的扩展中，就完成了插件安装。安装成功后，扩展栏会有一个图标。在支持的视频正下方会有处理按钮，点击后会把当前任务加入到处理队列中。

![](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20251215172127386.png)



### 🔄 批量处理

- **多平台批处理**: 支持混合处理不同平台的视频链接
- **文件导入**: 可从文本文件批量导入 URL 列表
- **进度跟踪**: 实时显示批量任务的处理进度和结果

### ⏰ 闲时调度系统

- **智能调度**: 设置闲时时间段（如晚上23:00-早晨07:00），自动执行处理任务
- **任务队列**: 白天将任务添加到队列，闲时自动依次执行
- **灵活控制**: 支持暂停/恢复、立即执行、任务重排等操作
- **可视化管理**: 专门的"闲时队列"标签页，实时查看和管理任务状态

### 🎙️ AI 配音

- **样片演示**: [CosyVoice 中文配音合成样片](https://www.youtube.com/watch?v=zigNxozcGEQ)

[![VideoHub 样片演示](https://img.youtube.com/vi/zigNxozcGEQ/hqdefault.jpg)](https://www.youtube.com/watch?v=zigNxozcGEQ)

- **默认后端**: 默认使用原来的 Kokoro TTS，支持晓贝、晓晓、晓艺、云健、云扬等中文音色
- **CosyVoice 后端**: 可在设置中手动切换到 CosyVoice SFT 或 CosyVoice Instruct，支持中文女、中文男、粤语女、英文女等音色
- **MiniMax 后端**: 可在设置中手动切换到 MiniMax API，支持中文男声、中文女声、新闻播音、电台主持、青年声线、成熟声线和粤语男声等系统音色
- **音色试听**: 配音页可直接试听当前音色，试听文件会缓存到 `workspace/dubbing_temp/voice_previews/`，再次试听同一配置时直接播放旧文件
- **智能转录**: 自动将视频语音转录为字幕
- **流畅合成**: 保持原始视频节奏，自动填充静音
- **灵活输出**: 可选择保留原声背景音，调节背景音音量

**输出目录**: 配音文件保存在 `workspace/dubbing_temp/` 目录，完成后生成 `{原文件名}_中文配音.mp4`

#### 使用 CosyVoice 配音

CosyVoice 作为可选本地 TTS 后端，需要先启动独立服务：

```bash
python tts_service.py --host 127.0.0.1 --port 8877
```

服务启动后，在 VideoHub 中进入 `设置 -> TTS 配音设置`：

1. `TTS 引擎版本` 选择 `CosyVoice SFT` 或 `CosyVoice Instruct`
2. 确认 `CosyVoice 服务地址` 为 `http://127.0.0.1:8877`
3. 选择 CosyVoice 音色，例如 `中文女` 或 `中文男`
4. 如果使用 `CosyVoice Instruct`，填写朗读指令，例如“用自然、清晰、适合视频讲解的语气朗读”
5. 保存设置后，到 `AI配音` 页面点击音色旁边的 `试听`
6. 确认音色效果后，选择 YouTube 链接、本地视频或已有字幕，点击 `开始配音`

切换到 CosyVoice 后，AI 配音页的音色列表会自动从 Kokoro 的“晓贝/晓晓/云健”等切换为 CosyVoice 的“中文女/中文男/粤语女”等。未手动切换时，VideoHub 仍保持原来的 Kokoro 配音流程。

#### 使用 MiniMax API 配音

MiniMax 是外部 TTS API，适合想快速获得更多中文音色选择、又不想在本地加载大模型的场景。

在 VideoHub 中进入 `设置 -> TTS 配音设置`：

1. `TTS 类型和引擎` 选择 `MiniMax API`
2. 填写 `MiniMax API Key`
3. 选择模型，例如 `speech-2.8-turbo` 或 `speech-2.8-hd`
4. 在 `MiniMax 音色` 中选择男声、女声、播音、主持等预置音色
5. 如需使用自定义声音，可直接在音色框中填写自己的 `voice_id`
6. 保存设置后，到 `AI配音` 页面点击音色旁边的 `试听`
7. 确认音色效果后，选择 YouTube 链接、本地视频或已有字幕，点击 `开始配音`

切换到 MiniMax 后，AI 配音页的音色列表会自动显示 MiniMax 的系统音色。试听和正式配音都会使用当前选中的音色；如果没有配置 MiniMax API Key，不会影响 Kokoro 和 CosyVoice 的本地配音流程。

### 🤖 项目级 Skills

本项目在 `.agents/skills/` 下维护了一组项目级 skills，供智能编码助手读取。它们不是业务运行时依赖，也不会替代 GUI 或 CLI；它们的作用是让智能助手在处理 VideoHub 相关任务时，优先复用当前项目已有入口、脚本和约定，减少重复造轮子或误用过期路径。

| Skill | 适用场景 | 主要复用入口 |
| --- | --- | --- |
| `videohub` | 总入口与任务路由，判断应使用哪个子 skill | `main.py`、`src/youtube_transcriber.py` |
| `videohub-youtube` | YouTube、Twitter/X、Bilibili、本地音视频/文本的转写、字幕、翻译和总结 | `python src/youtube_transcriber.py --help` |
| `videohub-douyin` | 抖音单视频和用户主页作品下载 | `python src/douyin_cli.py <url>` |
| `videohub-queue` | 闲时队列、Chrome/Edge 扩展、本地 API 排查 | `src/api_server.py`、`http://127.0.0.1:8765` |
| `videohub-ffmpeg` | FFmpeg 状态检查、路径配置、模式切换、下载和测试 | `python src/ffmpeg_config_cli.py help` |
| `videohub-subtitles` | 字幕生成后的烧录、视频合成、独立字幕合成工具说明 | `embed_subtitles_to_video()`、`python src/subtitle_merger.py` |
| `videohub-story-editor` | 根据原文字幕和画面证据理解、选段、重排长视频，生成原声双语版、TTS 解说版和抖音发布包 | `.agents/skills/videohub-story-editor/scripts/` |
| `videohub-film-commentary` | 电影、电视剧、短剧的第三者旁白解说、关键原声、同步字幕和抖音封面/标题/文案 | `.agents/skills/videohub-film-commentary/scripts/` |
| `videohub-beat-editor` | 音乐强拍检测、镜头候选选择、歌词字幕和多画幅卡点视频 | `.agents/skills/videohub-beat-editor/scripts/` |
| `videohub-cover-designer` | 影视、连续剧和卡点视频的统一封面及缩略图可读性检查 | `.agents/skills/videohub-cover-designer/scripts/` |
| `videohub-live` | 直播录制依赖、配置和运行状态诊断 | `src/live_recorder_adapter.py` |

#### 使用故事剪辑与影视解说 Skills

安装提示和 YouTube、抖音、本地电影、连续剧批量剪辑示例见本文顶部的
[通过智能助手安装和使用](#通过智能助手安装和使用)。在支持项目级 Skills 的智能助手中，直接描述素材、目标时长、版本、字幕、音色、画幅和发布平台即可。

按照当前项目目录规范，智能助手会为每个任务创建独立的 `workspace/projectNNN_<project_name>/`，并在其中统一保存素材、证据、故事分析、来源映射、剪辑计划、字幕、TTS 缓存、成片、发布物料和 QA 报告。底层脚本仍兼容 `workspace/review_packs/story_editor/`、`workspace/videos_with_subtitles/` 和 `workspace/publish_packages/douyin/` 等默认目录。故事方案和剪辑计划在进入渲染前必须通过数据校验，最终视频还会检查时长、字幕边界和完整解码。

常见同步点：

- 字幕翻译默认使用 Google；如果 Google 失败，会尝试 DeepSeek/OpenAI 作为备用翻译。
- 字幕目标语言支持 `zh-CN`、`zh-TW`、`en`、`ja`、`ko`、`ru`、`fr`、`de`、`es`、`it`、`pt`、`ar`，默认 `zh-CN`。
- 字幕烧录主流程复用 `src/youtube_transcriber.py` 中的 `embed_subtitles_to_video()`；独立 GUI 工具为 `src/subtitle_merger.py`。
- 抖音用户主页下载已有入口，但通常需要有效 Cookie 和相关依赖，实际可用性以运行结果为准。



## 🖼️ 应用界面

### 主界面标签页

- **在线视频**: 单个视频处理，支持 YouTube、Twitter、X、抖音等多平台
- **本地文件**: 合并视频、音频和文本入口，自动识别类型，共用处理选项和日志；支持视频目录批处理、字幕烧录及音频提取
- **批量处理**: 批量处理多个不同平台的视频链接
- **闲时队列**: 可视化任务队列管理和闲时调度控制
- **直播录制**: 多平台直播监控与录制相关功能
- **处理历史**: 查看所有处理过的任务记录
- **设置**: API 配置、模板管理、闲时设置

![image-20250922152348383](https://raw.githubusercontent.com/cacityfauh-ui/MyPic/master/pic/20250923101839756.png)



## 🛠️ 安装配置

### 系统要求

- Python 3.8+
- Windows/macOS/Linux
- 8GB+ RAM（推荐用于 Whisper 模型）
- FFmpeg（直播录制必需）
- Chrome浏览器（使用浏览器扩展时）

### 1. 环境准备

```bash
# 克隆仓库
git clone git@github.com:cacity/VideoHub.git
cd VideoHub

# 创建虚拟环境（推荐）
conda create -n VideoHub python=3.12
conda activate VideoHub

# 安装依赖
pip install -r requirements.txt
```

### 核心依赖

```txt
PyQt6                    # 现代化GUI框架
yt-dlp                   # 多平台媒体获取与处理支持
openai-whisper           # 语音转录
openai                   # OpenAI API
requests                 # HTTP请求
python-dotenv            # 环境变量管理
flask                    # API服务器
flask-cors               # 跨域支持
asyncio                  # 异步IO（直播录制）
```

### 2. 配置设置

#### API 密钥配置

在应用的"设置"标签页中配置以下 API 密钥：

```env
# OpenAI API (用于GPT模型)
OPENAI_API_KEY=sk-your-openai-api-key

# DeepSeek API (国内替代方案)
DEEPSEEK_API_KEY=your-deepseek-api-key

# 代理设置（如需要）
PROXY=http://proxy.example.com:8080
```

#### 闲时设置

- 默认闲时：23:00 - 07:00
- 可在"设置"或"闲时队列"页面自定义时间段

### 3. 安装 FFmpeg（直播录制必需）

FFmpeg 是直播录制功能的必需组件。应用会自动检测并尝试安装：

```bash
# 运行自动安装脚本
python ffmpeg_install.py
```

手动安装方式：

- **Windows**: 下载 FFmpeg 并添加到系统 PATH
- **macOS**: `brew install ffmpeg`
- **Linux**: `sudo apt-get install ffmpeg` 或 `sudo yum install ffmpeg`

### 4. 安装 Chrome 浏览器扩展（可选）

如果需要使用浏览器扩展功能：

1. 打开 Chrome 浏览器，访问 `chrome://extensions/`
2. 开启右上角的"开发者模式"
3. 点击"加载已解压的扩展程序"
4. 选择项目中的 `chrome_extension` 文件夹
5. 扩展将出现在扩展程序列表中

### 5. 运行应用

```bash
# 启动桌面应用（包含 HTTP API 服务器）
python main.py

# 启动手机本地网页下载服务（局域网访问，默认端口 8787）
python src/mobile_web_server.py

# 启动 CosyVoice TTS 服务（使用 CosyVoice 配音前启动）
python tts_service.py --host 127.0.0.1 --port 8877

# 或使用抖音处理命令行工具
python douyin_cli.py <抖音视频URL>
```

## 📂 项目结构

```
VideoHub/
├── 📁 核心文件
│   ├── main.py                        # PyQt6 GUI 主程序（整合所有功能）
│   ├── api_server.py                  # HTTP API 服务器（供Chrome扩展调用）
│   ├── tts_service.py                 # CosyVoice 本地 TTS 服务
│   ├── douyin_cli.py                  # 抖音命令行处理工具
│   ├── live_recorder_adapter.py       # 直播录制适配器
│   ├── mobile_web_server.py           # 手机局域网网页下载服务
│   ├── ffmpeg_install.py              # FFmpeg 自动安装脚本
│   ├── msg_push.py                    # 消息推送模块
│   └── requirements.txt               # Python 依赖
├── 📁 Chrome扩展
│   ├── chrome_extension/
│   │   ├── manifest.json              # 扩展配置文件
│   │   ├── background.js              # 后台服务脚本
│   │   ├── content-scripts/           # 页面内容脚本
│   │   │   ├── youtube.js
│   │   │   ├── twitter.js
│   │   │   ├── bilibili.js
│   │   │   └── styles.css
│   │   ├── popup/                     # 扩展弹窗界面
│   │   │   ├── popup.html
│   │   │   ├── popup.js
│   │   │   └── popup.css
│   │   └── icons/                     # 扩展图标
├── 📁 项目级 AI Skills
│   └── .agents/skills/
│       ├── videohub-story-editor/      # 长视频故事理解、剪辑、翻译、TTS 和发布包
│       └── videohub-film-commentary/   # 影视解说、关键原声、封面和发布物料
├── 📁 抖音下载模块
│   ├── douyin/                        # 抖音视频解析和下载
│   │   ├── parser.py                  # URL解析
│   │   ├── downloader.py              # 视频下载
│   │   ├── video_extractor.py         # 视频提取器
│   │   └── ...
│   └── douyinVd/                      # Deno实现的备用下载方案
├── 📁 直播录制模块
│   ├── live_recorder/
│   │   ├── spider.py                  # 直播平台爬虫
│   │   ├── stream.py                  # 直播流处理
│   │   ├── room.py                    # 直播间管理
│   │   └── ...
│   └── live_config/
│       ├── config.ini                 # 直播录制配置
│       └── URL_config.ini             # 直播间URL列表
├── 📁 输出目录
│   ├── downloads/                     # 多平台音频文件 (.mp3)
│   ├── videos/                        # 多平台视频文件 (.mp4/.webm/.mov等)
│   ├── douyin_downloads/              # 抖音视频输出目录
│   ├── live_downloads/                # 直播录制文件 (.ts/.flv/.mp4)
│   ├── mobile/                        # 手机网页端下载文件
│   ├── transcripts/                   # 转录文本 (.txt)
│   ├── subtitles/                     # 字幕文件 (.srt/.vtt/.ass)
│   ├── summaries/                     # 文章摘要 (.md)
│   ├── review_packs/story_editor/      # 故事证据、分析、剪辑计划和 QA 报告
│   ├── videos_with_subtitles/          # 故事短片和字幕合成视频
│   ├── publish_packages/douyin/        # 抖音视频、封面、标题、文案和话题
│   └── dubbing_temp/                  # AI 配音临时文件
├── 📁 配置目录
│   ├── templates/                     # 自定义文章模板
│   ├── icons/                         # 应用图标资源
│   └── logs/                          # 下载历史记录
└── 📁 配置文件
    ├── .env                           # 环境变量（API密钥等）
    └── idle_queue.json                # 闲时队列数据
```

## 🌐 支持的平台

### 主要支持平台

- **🎬 YouTube**: 完整支持，包括私有视频（需Cookie）
- **🐦 Twitter/X**: 支持视频推文，可能需要登录状态
- **📱 抖音**: 支持抖音链接识别与媒体处理
- **📺 Bilibili**: 支持 B 站视频处理
- **🌍 其他平台**: 基于 yt-dlp 支持的 1000+ 网站

### 平台特性对比

| 平台      | 媒体处理   | 音频提取 | 字幕支持   | Cookie需求   | 特色功能     |
| --------- | ---------- | -------- | ---------- | ------------ | ------------ |
| YouTube   | ✅ 完整支持 | ✅ 高质量 | ✅ 多语言   | 部分视频需要 | 原生字幕提取 |
| Twitter/X | ✅ 支持     | ✅ 支持   | ✅ 转录生成 | 推荐使用     | 短视频优化   |
| 抖音      | ✅ 支持     | ✅ 高质量 | ✅ 转录生成 | 视场景而定   | 智能分享识别 |
| Bilibili  | ✅ 支持     | ✅ 支持   | ✅ 转录生成 | 部分内容需要 | 弹幕处理     |



## 🤝 贡献

欢迎对本项目进行贡献！

### 贡献方式

- 🐛 报告 Bug: [创建 Issue](https://github.com/cacity/VideoHub/issues)
- 💡 功能建议: 提交 Feature Request
- 🔀 代码贡献: 提交 Pull Request
- 📖 文档改进: 完善使用说明



## 📄 许可证

本项目采用 [MIT 许可证](LICENSE)，允许自由使用、修改和分发。使用涉及第三方平台内容、Cookie、Token、录制或批量处理等功能前，请先阅读 [DISCLAIMER.md](./DISCLAIMER.md)。

---

## 🌟 致谢

感谢以下开源项目的支持：

- [PyQt6](https://www.riverbankcomputing.com/software/pyqt/) - 现代化GUI框架
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - 多平台视频下载工具（支持1000+网站）
- [OpenAI Whisper](https://github.com/openai/whisper) - 语音识别模型
- [OpenAI API](https://openai.com/) - 大语言模型服务

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=cacity/VideoHub&type=Date)](https://www.star-history.com/#cacity/VideoHub&Date)

**⭐ 如果这个项目对您有帮助，请给个 Star 支持一下！**
