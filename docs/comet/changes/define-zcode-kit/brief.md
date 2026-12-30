# 目标

为独立 ZCode 插件 `zcode-kit` 确定功能和架构。当前仅做需求与设计调研，不开始开发、安装或改动客户端及远程设备。按用户授权只读调研移动端远控与官方更新来源，并使用 GitHub CLI 创建项目仓库、推送项目文件。远控登录态仅保留在本机专用浏览器资料目录。用户已选定产品范围，未批准实现方式、版本拆分或实施。

# Scope

Q1、Q2 已确定：以桌面常驻状态栏为主入口，统计分析中心是它的详情层，输入框工具栏是精简布局，不是额外模块。状态栏、回答行、详情和查询共享数据，但允许分别控制显示。保留 A01–07、A09–12、A16–29、B、C01–06、C08–18、D、F03–12、H01–06、H08–10、L01–05、L07、M 的对外查询与只读诊断、M09。编号来自本轮对话的功能清单，不等于要复制参考插件全部源代码、名称、附带功能或实现机制。

## Source coverage

参考仓库 `zcode-token-usage-statusbar`，核对提交 `1d487a9d`，包 1.5.44。R = README.zh-CN.md，G = docs/user-guide.md，P = plugins/zcode-token-usage-statusbar/。边界为用户按编号选中的可观察行为及必要约束。目标规格统一为 `specs/zcode-kit/spec.md`，下表用章节标识定位；K 为讨论稿追踪号，不是 Runtime 验收 ID。未提交验收前保留待映射状态，未决定的架构不能替代用户选择。

| 来源条目与位置 | 读取状态 | 需要保留的内容 | Spec 位置 | 验收 ID | 覆盖状态 | 理由或替代关系 |
|---|---|---|---|---|---|---|
| A01–02、B02–06 R86、92 G1122–23 | complete | 实时估算、完成实测、阶段计时、首字、字数、峰值和加权均速 | K1–2 | 待分配 | needs-clarification | 宿主能力待核实 |
| A03–07 R88–89 G1120–29 | complete | 本轮、会话、今日、项目汇总与缓存，区分主子会话 | K1 | 待分配 | needs-clarification | 保留用量，不计算金额 |
| A08、C07 R90、101 G846–860 | complete | 状态栏费用估算、详情费用分析、金额列及对应显示与币种设置 | — | — | superseded | 用户后续明确取消状态栏费用；统计中心属状态栏 |
| F01–02 R98 | complete | 模型倍率徽标、峰谷时段倍率说明 | — | — | superseded | 用户后续明确取消模型倍率 |
| A09–11 R91、118 G1125–27 | complete | 工具错误和耗时、Agent 与工作流分项及去重 | K1–2 | 待分配 | needs-clarification | 保留本地统计 |
| A12 R93 G1132–33 | complete | 只读 Git、多仓、worktree、分支、差异与失败标记 | K1 | 待分配 | needs-clarification | 不做系统监控 |
| A16–22、25–29 R87、122 G338–365 | complete | 三种布局、排序、显隐、对齐、窄窗、合并与分界、单位、语言、分栏 | K1、K8 | 待分配 | needs-clarification | Q4，原生短文本不等于完整实现 |
| A23–24 G630–640 | complete | 悬停延迟、点击详情、键盘操作 | K1、K8 | 待分配 | needs-clarification | 设置交互待定 |
| B01、07–09 R92、113、118 G1123–27 | complete | 回答末尾、Agent 行、工作流卡、生成轮播与日程 | K2 | 待分配 | needs-clarification | 与状态栏分开控制；B01 不含估价（Q11） |
| C01–06、08、12–13 R90 G842–852 | complete | 四卡打开六页详情、时间筛选、搜索、分页、跨项目对比 | K3 | 待分配 | needs-clarification | 属于状态栏；参考版不支持远端详情 |
| C09–11、14–15 R86、90 G854–864 | complete | 热力与柱状图、P50/P95、CSV/JSON、本机导出限制与卡片密度 | K3 | 待分配 | needs-clarification | 同上 |
| C16–18 P/.zcode-plugin/plugin.json extension.contributes.views、specs/raxbox-performance.md §0 | complete | 性能追踪、概览和模型实验室 | K3 | 待分配 | needs-clarification | 指模型和任务表现，不是系统资源 |
| D01–07 R102–104 G642–656、1124 | complete | 占比和预警、组成与估算、洞察、历史及解释 | K4 | 待分配 | needs-clarification | 非累计量；不扩展到原始请求抓取 |
| D08–10 R105 G284 | complete | 确认压缩、不碰草稿、前后水位与耗时 | K4 | 待分配 | needs-clarification | 手动动作 |
| D11–13 R106 G314–336 | complete | 阈值与独立压缩模型、思考强度、兼容性与失败回退 | K4 | 待分配 | needs-clarification | 用户取消独立压缩模型的跨供应商提醒与确认 |
| F03–06 R99 G9–17 | complete | 拉取模型、手动检测和能力补齐 | K5 | 待分配 | needs-clarification | 不查套餐剩余量 |
| F07–12 R100 G516–550 | complete | 草稿润色、自选模型、可选上下文、历史对比与消耗 | K5 | 待分配 | needs-clarification | 外发边界需明确呈现 |
| H01–04 R109 | complete | 后台标识、项目与会话运行图标、平滑光标 | K6 | 待分配 | needs-clarification | 不含额外输入工具 |
| H05–06、H08 R110、112 | complete | 项目打开、完整路径、搜索窗口加宽 | K6 | 待分配 | needs-clarification | 不需要工作区级偏好 |
| H07 R111 | complete | 项目自定义图标 | — | — | superseded | 用户取消，不影响项目与会话运行指示 |
| H09–10 R109、P/.zcode-plugin/plugin.json | complete | 本机附件浏览、定位、打开、另存与复制路径 | K6 | 待分配 | needs-clarification | 资源中心不是资源监控 |
| L01–03 R116 G946–962 | complete | 远程设备：多 SSH、多 WSL 并存，按设备、工作区和会话隔离；查询模块与引擎补丁状态、装卸及查询模块自动同步 | K7–8 | 待分配 | needs-clarification | 复用宿主身份，参考版的远端脚本并非产品要求 |
| L04–05 R117、179 G906–924 | complete | 用户明确「移动端远程控制」就是手机操作电脑上的 ZCode。参考版由桌面控制数据推送，手机管理浏览器显示偏好 | K7–8 | 待分配 | needs-clarification | 沿用官方远控控制权，不另授权；遵守来源查询能力 |
| L07 G1290–1292 | complete | 跟随非默认 ZCode 数据目录 | K7 | 待分配 | needs-clarification | 只涉及已选数据 |
| M01–02、04–08 R119–120 G1086–1116、1130–31 P/commands/zusage-doctor.md | complete | 用量、上下文、只读诊断、MCP、Skill、CLI、JSON | K7 | 待分配 | needs-clarification | 不带更新、修复或安装动作 |
| M09 R122 G246–275、365、630–640、920 specs/settings-center-v2.md §1–3 | complete | 设置入口、分区、响应式交互、多窗口与移动端偏好 | K8 | 待分配 | needs-clarification | Q4–6；参考的居中窗口是候选，不是定案 |
| A13–15、E、I、M03 R94–97、146–155 P/commands/resource-monitor.md | complete | 系统状态、额度、重置卡、账号、资源监控及专用命令 | — | — | non-goal | 明确排除业务，关联的监控命令也不保留 |
| G、J、K、L06 R107–108、114–115、163–172 | complete | 自动续跑等、主题宠物、行情、WorkBuddy | — | — | non-goal | 用户排除 |
| M10–17 R119 G166–245、667–669 | complete | 更新、发行渠道、更新日志、热更新、升级修复、重启、安装卸载管理、社区 | — | — | non-goal | 自身管理只要设置中心 |
| R157–161、174–181、P/.zcode-plugin/plugin.json:179–191、docs/issue-903-audit.md:68–82 | complete | 原生入口与深度增强的差异；本地 SQLite 在请求完成后刷新 | — | — | background | 参考项目的验证不是本机验证 |

## ZCode 开源版核对

依据 `ZCode` 仓库提交 `82a618d4`，以下路径相对此仓库。仅静态核对，不代表已安装客户端或远程设备实测通过。

- **宿主身份**：`packages/shared/src/source-server/contracts.ts:147–220`、`packages/desktop/src/host/sourceServerDirectory.ts:433–475`、`sourceServerManagementService.ts:150–163`。设备、线路、工作区历史、连接状态分开管理，握手识别后多条线路可以指向同一 `sourceServerId`。使用宿主工作区标识，不拼接身份字符串。`packages/ui/src/v4/paneLayoutTree.ts:37–76`、`packages/desktop/src/host/windowRemoteConnectionRegistry.ts:885–925` 区分分栏、对话与重连后可能变化的连接绑定。
- **公开扩展**：`docs/plugins/extension-host.md:32–42,420–422,916–926,1007–1018,1485`、`packages/shared/src/extension-host/slots.ts:44–80`。本机桌面扩展能提供 App 级视图、插件用户配置和每插件一个短状态入口（文字 40、提示 200 字符）；不能新增原生设置分区，也不能通过插槽自绘。扩展文档对窗口支持有限制，跨窗口仍是待验证目标。
- **配置存储**：`packages/shared/src/extension-host/settings.ts:16–38`、`packages/services/src/extensions/settingsBackend.ts:109–126` 限制 `ctx.settings` 的值类型和清单声明键，不能直接表示动态设备表或指标数组。`packages/desktop/src/extension-host/registry.ts:86–98`、`extensionContext.ts:144–148` 显示宿主在激活前创建并通过 `ctx.extension.dataPath` 暴露插件数据目录。以上仅是官方提供的选项。Kit 可自管配置目录，不要求使用 `ctx.settings` 或 `ctx.extension.dataPath`。SSH / WSL 不再单独配置，桌面也不维护设备配置表。查询模块可用即按需取数；已加载兼容引擎补丁的执行端自动跟随桌面压缩设置。组件与备份不是用户偏好，详见 K8；ZCode 自身用量等数据仍按 L07 定位。
- **可见范围**：`packages/session-control/src/contract/common.ts:31–50`、`packages/ui/src/v4/SessionPane.tsx:3597–3618`、`packages/services/src/extensions/sessionReads.ts:537–552`。授权 `sessions.read` 后可从会话列表获取来源线索，不等于完整设备管理快照。工作台报告排除远程分栏，`context.get` 只覆盖已报告会话，读取行也只支持本机。不能用最近活跃会话补齐绑定。
- **宿主内部取数**：`packages/shared/src/zcode-protocol-v4/transport.ts:384–391`、`packages/desktop/src/renderer/src/remoteWorkspaceSessionServices.ts:34–110`。CLI 持有用量，已有 `v4/usage/stats`、`v4/conversation/usage` 和上下文查询。已识别设备与旧式混合服务挂载方式不同；必须验证数据归属和范围。这些协议不是第三方扩展可直接调用的公开接口，运行时全局统计也不是项目明细。
- **移动端远程控制**：`packages/desktop/src/main/webRemoteControlSharedHostAttachments.ts:113–136`、`packages/web/src/web-remote-control/CONTRACT.md:5–17`、`app/webRemoteControlTaskRead.ts:44–68`。手机复用已有 Host，按自身工作区与任务导航，重连不能缓存旧 `remoteSessionId`。桌面插件插槽及扩展视图在手机端不可用，现有远控协议不代表支持 Kit 自定义消息。

- **跨端数据复用**：`packages/desktop/src/host/windowHostAttachmentRpcPolicy.ts:21–55` 允许远控页面访问 Git、ZCodeAgent、ZCodeSession、UsageStats 等宿主通道。`packages/shared/src/zcode-protocol-v4/snapshot.ts:200–218` 有会话累计用量及可空的上下文窗口和自动压缩阈值，`packages/shared/src/usage-stats.ts:277–287` 是应用级聚合。宿主通道可用不等于插件能直接调用，也不能把应用级统计冒充指定远程设备的今日或项目用量。建议优先读取页面已有状态，缺项才通过获准的只读查询补齐。

- **压缩策略**：`packages/shared/src/zcode-protocol-v4/command.ts:221–223` 的 `compact` 允许本次命令带 `modelSelection`，`snapshot.ts:206` 的 `autoCompactThresholdTokens` 是可空的当前阈值，不是用户配置。`apps/zcode-cli/packages/core/src/compact/policy.ts:89–92` 在引擎内计算阈值。均不能替代对 Kit 持久化压缩策略的受控读写。

- **手机配置写入边界**：`packages/shared/src/extension-host/context.ts:39–55`、`packages/desktop/src/host/windowHostAttachmentRpcPolicy.ts:21–89` 未提供第三方扩展面向手机注册任意 RPC 的公开入口。`docs/plugins/extension-host.md:1026–1039` 说明 `configurePlugin` 写官方插件配置并发变更事件，不是 Kit 自管 `settings.json` 的写接口。拟由两端复用一个受控的压缩配置服务，通信可行性另验，不将手机额外写权限与统计读取捆绑。

## 移动端远程控制调研（2026-12-30）

入口与实测见 [K7：移动端远程控制调研与测试](specs/zcode-kit/spec.md#移动端远程控制调研与测试)，长期配置读写候选见 K8。以下为源码依据，不把本地开源版当作线上页面的精确版本。

- **真实页面**：已验证宽屏远控工作区的上下文、主模型和内置使用统计。`packages/ui/src/app-shell/WorkspaceShellLayout.tsx:143,2224–2241` 区分手机窄屏；`packages/web/src/web-remote-control/domain/webRemoteControlScreenCopy.ts:48–56` 明确同一时间只有一个手机控制端。实测遇到其他设备接管，未抢回控制；插件详情与手机窄屏待测。
- **取数范围**：`packages/ui/src/v4/composer/V4ComposerToolbar.tsx:1277–1315` 有输入区模型及用量测试属性，不是扩展 API。`packages/ui/src/hooks/useUsageStats.ts:200–214` → `packages/services/src/usage-stats/usageStatsService.ts:85–92` → `packages/services/src/zcode-agent/zcodeAgentService.ts:5024–5036` 使用当前服务的首个活跃工作区客户端读取全局会话库，只传范围与时区。`packages/shared/src/usage-stats.ts:207–287` 有按日汇总，但没有证明是指定设备、项目或会话的统计。
- **官方设置候选**：`packages/ui/src/settings/PluginsSection.tsx:582–597,768–810,1331–1349` 和 `PluginConfigControls.tsx:37,148–187` 表明原生插件表单可保存清单声明的选项；`packages/ui/src/settings-scope/domain/scope.ts:188–206` 说明 Web 用户级与项目级不能混用。`packages/services/src/extensions/windowHostExtensions.ts:762–769`、`packages/shared/src/extension-host/settings.ts:3–12` 表明仅用户层通知，载荷只有 `values`，不能判别写入端。此路径可评估简单选项，不满足当前控制端核验、修订校验与 Kit 写入回执。
- **参考插件对照**：参考仓库 `src/mobile/20-overlay-loader.js:191–192,243–272,321–330`、G844–864、G918–924 复用桌面展示，本端保存外观，桌面补充目标统计。参考手机端不提供完整统计详情或长期压缩参数编辑，不能据此推断 Kit 所需的双向配置能力已存在。

## 参考补丁与目标差异

以下参考文件相对 `zcode-token-usage-statusbar` 仓库根目录，P 同上。用户明确移动端远程控制与本机显示能力一致，移动端 UI 偏好由各终端独立保存，设置单独区分本机及 SSH / WSL 端需要的 ZCode 补丁。此要求不等于执行授权。

- 客户端（K1、K2、K6–8）：P/patch_install.py:21–30、P/overlay_install.py:1103–1139、P/renderer_bridge.py:19–43。桌面加载、渲染桥和远控统计接入涉及 `app.asar`；不引入参考版账号切换或登录身份修改。
- 引擎（K4、K8）：P/engine-patch.cjs:1–13,733–746、P/inject-main.cjs:1411–1428。参考版在桌面端处理 `glm/zcode.cjs`，阈值和独立摘要模型分别判断；已写入不等于运行中会话已加载。
- 远程设备（K4、K7–8）：G960–978、zusage.py:13373–13438。参考版远端统计依赖单独部署的查询脚本，未发现其为每台 SSH/WSL 应用同等引擎补丁。ZCode 源码 `packages/server/src/remote/zcodeAgentBundleWrapper.ts:1–18`、`packages/services/src/zcode-agent/zcodeAgentProcessManager.ts:395–428`、`apps/zcode-cli/packages/core/src/compact/policy.ts:89–107` 表明远端另有 Agent，压缩决策在执行端。Kit 需独立处理远端引擎能力与补丁，不能把脚本就绪当作引擎已生效。
- 手机（K7–8）：src/mobile/00-meta.js:19–21、src/mobile/20-overlay-loader.js:186–198,321–375、src/overlay/12-instance-mount-and-boot.js:89–92。参考版复用桌面渲染但另存偏好、部分移动能力受限。Kit 以同等显示能力为目标，移动端渲染并在本端独立保存外观偏好。相同设置下应有相同显示效果；不同终端可有不同设置。

### 补丁判定调研（静态核对）

后续桌面版调研默认使用预览通道 `channel=3`，操作见 [K8：查询最新版本与跨架构比对](specs/zcode-kit/spec.md#zcode-桌面版查询最新版本与跨架构比对)。用户此前观察到同版各架构的 `zcode.cjs` 和 `app.asar` 可能分别一致。`apps/zcode-cli/packages/cli/scripts/build.mjs:197–212` 说明 JS 引擎面向共用 Node 目标构建，但 `packages/desktop/electron-builder.config.js:418–467,758–773,962–970` 按目标目录取引擎，并可能在打包后补齐依赖、重写归档。构建意图不等于制品字节一致，分别按原版样本验证。

[K8：SSH 与 WSL 远程包下载与引擎比对](specs/zcode-kit/spec.md#ssh-与-wsl远程包下载与引擎比对) 记录 Source Server 描述符、下载模式和比对方法。SSH 默认由桌面下载后上传，也可选远端直下；WSL 固定由桌面下载后传入。用户已实测同版远程包 `runtime/zcode.cjs` 与桌面资源目录的 `glm/zcode.cjs` 一致，源码也确认两者来自同一构建产物路径。本机、SSH、WSL 维护一份按原版文件完整 SHA-256 索引的引擎规则，不按设备拆表；不将既有样本结论外推到所有新版本。

参考版不是只看标记文件。P/overlay_install.py:1025–1036,1773–1796 对入口行做唯一性判断，缓存命中时复用桥状态；P/renderer_bridge.py:953–1044 校验目标、内容和结构。P/engine-patch.cjs:744–755,803–836,938–945 对原始内容作指纹校验、写后回读，并由 `status()` 返回上次处理的状态及配置。src/overlay/09-instance-settings-and-notes.js:1122–1144 明示已运行会话可能保持旧阈值。这些证据不能证明每个在用 Agent 已加载指定补丁和最新参数；尚未复现具体误判。

参考插件 P/engine-patch.cjs:295–328,744–755,773–785 的 `build` 是桌面版本线索，与 `engineSha256` 分开存储。阈值补丁允许同桌面构建下唯一锚点兜底，独立摘要模型要求精确指纹；这不是可直接套用到 SSH / WSL 的统一引擎版号。

ZCode 远程设备更新流程（开源版 `packages/server/src/remote/`）：`connect.ts:194–205` 新建连接默认先走部署判断，再启动远端 Server；`deploy.ts:274–303` 即使 Server 无需更新也会进入 Agent 检查。生产路径 `zcodeAgentDeploy.ts:69–131`、`remoteAssetLiveIdentity.ts:65–118` 比较部署元数据记录的 SHA 与清单期望值并检查必要文件等，不等于逐次校验实际 `zcode.cjs` 的补丁内容。`packages/desktop/src/host/windowRemoteConnectionRegistry.ts:1229–1245` 复用在线 Host 打开工作区时不再握手。

同一份 ZCode 源码中，桌面应用 `package.json:3` 为 `4.2.0`，`apps/zcode-cli/package.json:3` 为 `0.18.4`（`apps/zcode-cli/packages/cli/scripts/build.mjs:165–185` 默认写入 `__CLI_VERSION__`），远端 `.version` 写入的 `ZCODE_AGENT_RUNTIME.version` 为 `0.13.3`（`packages/shared/src/zcode-agent-runtime.ts:26–30`、`packages/server/src/remote/zcodeAgentDeploy.ts:276–290`）。三者用途不同，不是用户当前安装版本的实测值。

Kit 建议把只读判定从补丁写入流程拆出，不依赖增强补丁已经加载。设置中心与只读诊断共用同一结论和证据。两类补丁分开适配：本机 `app.asar` 在归档内用标记文件（建议 `zcode-kit/patch.json`）列出补丁项和修订号，对照实际模块判定；本机和远程设备 `zcode.cjs` 用内嵌注释标识 Kit 补丁，以原版文件 SHA-256 选择规则，已知补丁结果指纹反查原版和补丁修订号，不按桌面或 CLI 版本号选规则。建议每个实际引擎采用一个固定补丁，提供两个独立的压缩能力，统计另走只读查询；不能从功能开关推断安装状态。K8 区分文件、运行实例与配置。ZCode 每次启动只检查本机一次；SSH / WSL 每次实际连接或重连成功后，只检查对应设备一次，安排在宿主部署流程之后。复用在线连接不重复检查。启动、连接完成事件及运行实例反馈的接入方式待验证。

参考版跨端数据：P/mobile-relay.cjs:590–605、G920–924 由桌面按手机目标发统计快照，启动推送需要页面上报偏好。参考文档提示用量聚合可能包含其他会话贡献，额外载荷对中继可见。若复用 ZCode 官方中继，Kit 保留 WSS/TLS，接受获准传输的统计指标和压缩参数对官方中继可见，不另加端到端加密。具体通道仍待验证；向手机共享哪些统计及允许哪些配置写入分别见 Q8、Q10。

## 六部分架构提案（待评审，不是实施批准）

设计索引：[数据与统计口径](specs/zcode-kit/spec.md#数据来源与计算规则)、[跨端通信](specs/zcode-kit/spec.md#跨端通信与权限)、[配置文件](specs/zcode-kit/spec.md#配置示例与写入约束)、[设置中心](specs/zcode-kit/spec.md#k8-设置中心m09)、[补丁职责](specs/zcode-kit/spec.md#功能与接入依赖)、[工程与交付](specs/zcode-kit/spec.md#工程与交付)。以下简述职责，推荐值和技术验证门槛以目标规格为准。

- 数据：不建第二个统计数据库。生成中看宿主事件，结算后读取执行端会话库 `model_usage`，以 `session`、`session_task_link` 判断归属，用 `turn_usage` / `tool_usage` 补时长和工具，不叠加轮汇总。远端由对应来源查询，不合并各工作区返回的全库总计。参考插件 `turn-stats.js:57–126`、`domain-stats-pump.cjs:751–855`、`zusage.py:8119–8173`、`usage_mcp.py:67–96` 各有数据入口，Kit 统一指标、过滤与时间边界。详细表结构、口径差异、缓存失效及来源见 K9。
- 通信：建议桌面协调层按宿主当前连接路由；缺少官方明细接口时使用分离的来源侧查询组件。手机端用独立用户脚本，优先复用官方配对中继，电脑自动核实当前控制权、校验字段和修订、返回保存结果，不要求有人在电脑旁批准。第三方自定义消息、远端查询组件调用与会话隔离均是必须实证的前提，不是已开放的官方能力。
- 界面：状态栏 → 悬停/点击摘要 → 统计分析中心；回答行、上下文、模型及客户端增强按需接入。设置独立打开，不能依赖先有统计样本。
- 共用计算：同一来源、工作区、会话、时间范围只定义一套指标。按需查详情，不在状态栏刷新时加载全量历史。命令和 MCP 直接用查询层。
- 桌面扩展：用 `nav.primary` 或命令打开 `scope: "app"` 的右侧 Kit 设置视图。公开接口优先，原生短状态仅作入口或降级展示，不等于完整三种布局。行内增强、引擎压缩配置另验。尚未授权修改应用或引擎。
- 设备与数据适配：只读复用来源身份，不另建 SSH/WSL 连接管理。按来源分别判断实时、历史、上下文和 Git 能力；完整设备列表、远程分栏绑定和远端明细需要额外受支持的授权接口。优先验证宿主能否提供只读数据，不预设每台远程设备安装采集器。
- 手机适配：把移动页面接入、当前任务绑定、额外统计共享分别验证。优先使用已有数据，不给手机启动新 Agent 或远程连接。按当前官方控制权、目标绑定和来源查询能力返回 K7 所需字段；无法核实控制权则不发送。桌面扩展可用不等于手机接入已解决。
- 配置与展示：各功能共用字段定义、校验和默认值。桌面 `~/.zcode-kit/config/ui.json`、手机浏览器 `localStorage` 分别读写外观，桌面 `~/.zcode-kit/config/settings.json` 管理执行参数，SSH / WSL 按组件能力自动使用，不读写单独的设备配置。共用展示组件只依赖本端显示偏好和当前任务的结构化数据，不直接读文件、数据库或另一端的 DOM。预览不等于已保存或已获联网授权。建议分区见 K8。
- 远程组件管理：[K8 远程组件管理与查询模块自动同步](specs/zcode-kit/spec.md#远程组件管理与查询模块自动同步)。「远程设备」每台 SSH / WSL 只列查询模块与引擎补丁两行状态及对应操作，支持分别安装与卸载。压缩参数及策略状态留在「上下文」，不在设备页重复展示。推荐首次手动安装模块，实际连接或重连就绪后、桌面随包模块变更时先核实文件 SHA-256，再直接运行模块内置的 `--version` 查询版本、修订和协议，不另传探测脚本，仅自动升级已识别的兼容旧版，卸载后不自动重装。借鉴模型配置同步的按环境去重与冲突处理，传文件优先复用远程附件底层的 Host `getFileTransfer`，不走模型配置 RPC。只同步查询模块，不同步数据库、不更新 Kit 自身、不自动打补丁。Host 接入及 SSH / WSL 实机装卸仍需验证，见 K9。
- ZCode 补丁管理：按本机客户端、本机 Agent 和逐台远程设备 Agent 分开管理；依赖检查、应用、恢复和生效验证与功能偏好分离。应用或恢复前固定目标并确认，操作后验证结果。确认目标组件被替换时仅将该组件标为待验证，不因 ZCode 检查更新而扫描补丁。不将额外组件部署、手机接入或 Kit 自身管理混作引擎补丁。

## 目录结构

当前只更新 `brief.md` 与 `specs/zcode-kit/spec.md`。以下是拟议工程，不是已创建的目录。一个桌面插件、一个可选移动用户脚本，同一套源代码按运行位置分别构建，不要求安装六个插件。

```text
.zcode-plugin/plugin.json        # 扩展、权限、视图和入口声明
commands/  skills/               # 命令和 Skill 的声明及使用说明
src/
  shared/{config,data,ui,protocol}/  # 校验、指标、展示、协议；不访问系统资源
  desktop/{extension,host,renderer,settings}/  # 官方入口、协调、挂载、设置页
  mobile/{userscript,renderer,settings}/      # 远控页面适配及本端偏好
  agent/{statistics,threshold,summary-model}/ # 执行端数据适配与两项压缩策略
  patches/{core,asar,engine}/                 # 公共执行流程、两类定位与变换；不内嵌指纹表
  query/{service,cli,mcp}/                   # 查询语义与只读入口
rules/                            # 与补丁执行脚本独立发布的适配数据
  index.json  index.sig           # 指纹索引及签名
  asar/  engine/                  # 客户端模块和引擎的声明式规则
scripts/                         # 构建、校验、打包；不改真实客户端
tests/{fixtures,unit,integration,e2e}/  # 合成样本、契约、故障和多端场景
```

扩展和补丁分开构建。[K8 补丁规则、执行与恢复](specs/zcode-kit/spec.md#补丁规则执行与恢复建议) 明确指纹适配规则和脚本分离：桌面插件按需从仓库 `rules/` 获取适配数据，经验证后缓存到 `~/.zcode-kit/cache/rules/`。本地 `dist/patches/patch.cjs` 只执行插件内置的定位和变换，不下载执行代码。新增受支持的指纹无需重发插件；更新规则不自动应用补丁。SSH / WSL 只在用户确认操作后临时接收所需内容，原件及恢复记录留在目标端 `~/.zcode-kit/backups/`，不依赖 `query.cjs`。设置、检查和恢复入口不能依赖被检查的补丁。客户端接入层只负责宿主事件和界面挂载，Agent 只接收当前执行端的压缩策略。公开扩展无法直接覆盖的远程连接事件、分栏、手机接入和进程间传递仍须验证。优先复用宿主通道，不预设额外常驻服务。`docs/plugins/extension-host.md:686–689` 中 `onAvailable` 包含扩展重载等情形，不等于每次都是新一轮 ZCode 启动。

# 非目标

按表中 non-goal 和 superseded 行排除业务、相关菜单与后台任务。所有入口均不计费计价，包括回答末行、状态栏、统计中心、移动端、查询和导出；不引入价格表、币种、模型倍率或峰谷提示。不因 Agent 性能分析恢复系统资源采样。不直接复用旧插件的账号、配置和安装维护功能。

# Open questions

Q5 已明确：取消 SSH / WSL 的三项专项配置。查询模块可用即按需获取该设备的数据，远端引擎加载兼容补丁即跟随发起电脑的压缩阈值及独立摘要模型设置（含启用状态）。两项能力互不依赖。查询模块的安装、卸载与自动同步见 K8，不自动应用或恢复引擎补丁。多电脑连接同一远端时按会话隔离，不再有开关共享问题。

Q7 已明确：「远程设备」覆盖多 SSH、多 WSL 并存；「移动端远程控制」是手机操作电脑上的 ZCode。两者可以同时使用。

Q8 已明确：当前 ZCode 官方远控控制端直接查看当前会话及其工作流统计、当前来源的今日和项目等汇总，无需 Kit 额外授权。SSH / WSL 端查询模块可用即自动取数。移动端外观只存本端，电脑 `settings.json` 不设 `mobile` 节点。

Q10 已明确：当前 ZCode 官方远控控制端可直接读写共享压缩阈值、独立摘要模型与思考强度。Kit 不要求在电脑端预先授权或现场批准，切换压缩模型供应商也无需额外确认。电脑自动校验控制权及提交范围，断线或被接管后旧连接失效。具体双向通道待验证。

Q11 已明确：全插件不做计费计价，B01 保留回答末行的非金额指标。

以下问题已有推荐方案，等待用户决定，不代表缺少设计或已获实施授权。Q9 不改变两类补丁的判定与检查时机。

- [blocking] Q3: 首批建议 Windows x64 桌面 + Linux x64 SSH / WSL + 支持用户脚本的移动浏览器。其他桌面平台按实测加入，不按同指纹宣称兼容。
- [blocking] Q4: 设置中心建议 App 级右侧扩展视图，不随工作区重建；独立入口和齿轮共用一页。居中窗口是另一种选择。
- [blocking] Q6: 建议展示偏好即时保存，压缩参数点击保存；模型请求独立触发。也可将普通显示设置改为统一提交。
- [blocking] Q9: 推荐客户端按基础 Host、桌面渲染、移动远控分别管理依赖；每个实际引擎只装一份固定补丁、整份恢复，两项压缩功能独立启停。也可分别打两项引擎补丁并独立恢复，需维护组合指纹。未知指纹不写入。

# 验收示例

[K10 验收场景草案](specs/zcode-kit/spec.md#k10-验收场景草案) 逐项列出 22 组输入、操作及预期结果。以下为来源表到场景的追踪索引，V 不是正式验收 ID；用户决定明确后才提交 Runtime 分配 ID 并回填上表。

| 来源 | 场景 | 核对重点 |
|---|---|---|
| A01–07、A09–12、A16–29、B01–09 | V01–V05 | 实时与结算、主子归属、Git、布局、回答和生成 |
| C01–06、C08–18 | V06–V07 | 四入口六页、导出、任务表现 |
| D01–13 | V08–V09、V17–V18 | 水位、三种触发、独立策略与跨端执行 |
| F03–12、H01–06、H08–10 | V10–V12 | 探测、草稿、历史、本机界面和资源 |
| L01–05、L07 | V13–V14、V17–V19 | 多来源、非默认目录、移动接管与隔离 |
| M01–02、M04–09 | V15–V20 | 共用查询、设置中心、配置和补丁安全边界 |
| L01–03、M09 | V22 | SSH / WSL 查询模块装卸、自动同步、与引擎补丁互不干扰 |
| 构建与全部排除项 | V21 | 可独立加载与禁止出现的行为 |

建议后续使用 Supervisor 分拆：基础契约与只读查询负责 V01–02、V15；桌面 UI 负责 V03–08、V10–12、V16；执行端与补丁负责 V09、V17、V19–20、V22；移动端负责 V14、V18。前者先行，桌面与执行端可并行，移动端依赖桌面接入。父任务负责 V13、V21 和全部跨模块回归。当前仅建议分工，未创建子任务、分配正式验收 ID 或选择推进方式。
