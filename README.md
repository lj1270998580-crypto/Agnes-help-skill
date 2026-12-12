# Agnes AI 帮助中心

> Agnes AI，让世界级 AI 属于每一个人。
>
> **当前 Skill 版本：v1.3.19**（2026-12-12 更新）

本仓库是 Agnes AI API 的**非官方帮助资源集合**，包含完整 API 文档与通用支持 Skill，帮助开发者快速接入 Agnes AI 全模态 API（文本、图像、视频）。

---

## 📢 重要公告

**🧩 Agnes Harness API（AGH）已开放：托管智能体 + 云端沙箱独立计费（2026-12-12 巡检发现）**：官方 [订阅计划页](https://www.agnes-ai.com/zh-Hans/docs/tokenplan) FAQ 已由 11-09 的「AGH 为后续规划、当前未开放」改为「请在控制台查看账户的 AGH API 开通入口与可用状态」；[定价页](https://www.agnes-ai.com/zh-Hans/docs/pricing) 新增「Agnes Harness API」计费章节，并上线 [概述](https://www.agnes-ai.com/zh-Hans/docs/agh-overview) / [快速接入](https://www.agnes-ai.com/zh-Hans/docs/agh) / [连接接口](https://www.agnes-ai.com/zh-Hans/docs/agh-api) / [计费与排错](https://www.agnes-ai.com/zh-Hans/docs/agh-billing) 四个独立文档页（国内站对应页同步，页面 `dateModified` 为 2026-12-10）。这是独立于普通模型 API 的**托管沙箱服务，不是新模型**。计费：云端沙箱 **$0.10/小时**（国内站 ¥0.70/小时，按秒向上取整至分钟、最低 1 分钟），工具调用 **$0.01/次**（¥0.07/次，当前限免、仅成功调用计费），模型调用按所选模型价格与 Token 用量计费，三者分开核算，Agent Plan 模型折扣不推定适用于沙箱/工具。开通入口 https://platform.agnes-ai.com/apiService/aghApi ，专用 Key 前缀 `agh_sk_`（普通 `sk-` Key 不可替代），开机需余额覆盖约 5 分钟沙箱费（约 `$0.00833`，建议 ≥ `$0.01`）；连接发现 `POST https://platform-backend.agnes-ai.com/api/agh/connection`（Bearer AGH Key、body `{}`）返回 `data.sandbox_url` / `data.traffic_token`，沙箱请求注入 `e2b-traffic-access-token`。关闭本地客户端**不会**关闭云端沙箱，须在控制台关闭以停止计费；AGH 仅兼容聊天接口的文本模型可用，图片/视频生成走普通模型 API。其余模型集合、USD/¥ 价格、RPM、Agent Plan / Token Plan、折扣、积分包、3.0-pro 闲时七折与 2.5-flash 下线状态均无变化。Skill 版本更新至 **v1.3.19**。

**🔧 Agnes Video 3.0 Preview 分辨率订正为仅 1080P（2026-12-10 巡检发现）**：官方 [国际站定价页](https://www.agnes-ai.com/zh-Hans/docs/pricing) 与 [独立文档页](https://www.agnes-ai.com/zh-Hans/docs/agnes-video-30-preview) 当前均只列 **`1080P` 单一档**——定价页「刊例价」表仅一行 `1080P $0.08/秒`，文档页「概述」写分辨率支持 `1080P`、`size` 参数仅支持 `"1080P"`；国内站 [定价页](https://www.agnes-ai.cn/zh-Hans/docs/pricing) / [独立文档页](https://www.agnes-ai.cn/zh-Hans/docs/agnes-video-30-preview) 同步为仅 `1080P`（¥0.50/秒），两站 live 一致。本地此前记录的 `480P` / `720P` / `1080P` 三档口径已作废，`size` 仅可用 `"1080P"`；价格 $0.08/秒（¥0.50/秒）、接口 `POST /v1/videos` 与查询 `GET /agnesapi?video_id=...&model_name=agnes-video-3.0-preview` 均不变。其余模型集合、文本/图片价格、RPM、订阅、折扣与换算基准，以及 `agnes-3.0-pro` 闲时七折、`agnes-2.5-flash` 下线状态均无变化。Skill 版本更新至 **v1.3.18**。

**🎬 Agnes Video 3.0 Preview 已上线（国际站 · 2026-12-08 巡检发现 · 历史留存）**：官方[国际站定价页](https://www.agnes-ai.com/zh-Hans/docs/pricing)、[独立文档页](https://www.agnes-ai.com/zh-Hans/docs/agnes-video-30-preview) 与[订阅计划页](https://www.agnes-ai.com/zh-Hans/docs/tokenplan)已由 12-07 的「待上线、刊例价与接口待公布」更新为「**已在国际站上线，优先在 Agent Plan 中开放体验**」并公布完整接口与计费规则；国内站[定价页](https://www.agnes-ai.cn/zh-Hans/docs/pricing)、[独立文档页](https://www.agnes-ai.cn/zh-Hans/docs/agnes-video-30-preview)与[订阅计划页](https://www.agnes-ai.cn/zh-Hans/docs/tokenplan)同步公布人民币刊例价与接口说明（两站 live 一致）。模型 ID **`agnes-video-3.0-preview`**，仅文生视频（`mode: "text"`），分辨率 480P / 720P / 1080P（**该三档口径已于 2026-12-10 订正为仅 1080P，见上方最新公告**）；刊例价国际站三档均 **$0.08/秒**（5 秒 $0.40）、国内站均 **¥0.50/秒**（5 秒 ¥2.50）。创建任务 `POST /v1/videos`，查询任务 `GET /agnesapi?video_id=<ID>&model_name=agnes-video-3.0-preview`（**不含 `/v1` 前缀**，用 `video_id` 不用 `task_id`）；可选参数 `seconds` / `size` / `aspect_ratio` / `seed` / `n`，完成响应顶层 `url` 为视频地址；官方建议单次查询超时 180 秒、间隔 10 秒、整体轮询 3,600 秒，可按需延长，超时/429 时继续查同一 `video_id` 以免重复扣费。Agent Plan 按刊例价折算 Credits，实际权限与扣费以控制台为准。其余模型集合、文本/图片价格、RPM、订阅计划、折扣与换算基准无变化。Skill 版本更新至 **v1.3.17**。

**🌙 agnes-3.0-pro 闲时优惠 + agnes-2.5-flash 已从定价页移除（2026-12-03 巡检发现）**：官方[国际站定价页](https://www.agnes-ai.com/zh-Hans/docs/pricing)、[3.0 Pro 文档](https://www.agnes-ai.com/zh-Hans/docs/agnes-30-pro)、[订阅计划页](https://www.agnes-ai.com/zh-Hans/docs/tokenplan)及国内站对应页面新增 **`agnes-3.0-pro` 限时闲时七折**：**2026-12-03 起至 2026-12-31 23:59:59（UTC+8）**，周一至周五 **21:00～次日 09:00**、周六日全天，刊例价 ×0.7（输入缓存未命中 $0.07/M、缓存命中 $0.007/M、输出 $0.21/M；国内站 ¥0.49 / ¥0.049 / ¥1.40）；Agent Plan 可叠加套餐折扣：`Credits = 刊例价对应 Credits × 套餐折扣系数 × 0.7`，非优惠时段与活动结束后恢复常规计费。同时，官方定价页文本模型表**已移除 `agnes-2.5-flash`**，其独立文档页 `agnes-25-flash` 现 **301 跳转至 `agnes-30-flash`**，结合 11-21 下线公告与 11-30 下线日按**已下线**处理，统一迁移至 `agnes-3.0-flash`（部分 CDN 缓存仍显示旧「计划于 2026-11-30 下线」，以 live 为准）。其余模型集合、刊例价、RPM、套餐档位、积分包与换算基准无变化。Skill 版本更新至 **v1.3.15**。

**⏸️ Agent Plan 5 小时窗口限额限时取消（2026-11-30 巡检发现）**：官方[国际站订阅计划页](https://www.agnes-ai.com/zh-Hans/docs/tokenplan)与[国内站](https://www.agnes-ai.cn/zh-Hans/docs/tokenplan)现均以加粗提示「**Agent Plan 5 小时窗口限额限时取消，恢复时间以公告为准。活动期间按套餐剩余 Credits 使用，不受原 5 小时窗口额度限制；套餐总额度、有效期、模型折扣及 RPM 限制保持不变**」，四档套餐卡片均标注「5 小时限额限时取消」，并新增「5 小时窗口限时取消与扣款顺序」小节。扣款顺序：① 套餐剩余 Credits → ② 加购积分包 → ③ 余额不足时补充额度；仅取消窗口限额，不增加 Credits 总量、不补回已消耗额度，不影响 Token Plan 配额规则。此前本地口径「受每 5 小时窗口限额约束」与官方现行口径相反，已订正；套餐价格 / 折扣 / 积分包 / 6,600 Credits=$1 换算基准及模型集合、价格、RPM、下线日期均无变化。Skill 版本更新至 **v1.3.14**。

**🎞️ Agnes 3.0 Flash / 3.0 Pro 新增视频理解输入（2026-11-26 巡检发现）**：官方国际站与国内站的 [3.0 Flash](https://www.agnes-ai.com/zh-Hans/docs/agnes-30-flash) / [3.0 Pro](https://www.agnes-ai.com/zh-Hans/docs/agnes-30-pro) 独立文档页均已写明**输入模态为「文本、图像 URL、视频画面（Chat Completions）」**，并新增「视频理解」小节：在 `messages[].content` 中传 `video_url` 内容块（`data:video/mp4;base64,...` MP4 Data URI）即可分析视频画面顺序变化，官方示例识别黄 → 蓝 → 红；官方称该输入格式已在国际站验证，账户权限与计费以控制台/账单为准。模型集合、价格、RPM、订阅与 2.5-flash 下线日期均无变化，本次为新输入模态的文档补录，Skill 版本更新至 **v1.3.13**。

**📢 官方《Agnes 新模型上线及旧模型下线通知》（2026-11-23）**：官方正式确认 **`agnes-3.0-pro`（3.0 Pro 文本模型）与 `agnes-sys1-1.0`（Sys1 1.0 决策模型）已正式上线 API 平台，两款均为付费模型**（3.0 Pro `$0.01/$0.10/$0.30`；Sys1 1.0 输入 `$0.03/M`、输出免费、专用接口 `POST /v1/systemone`）；**`agnes-2.5-flash` 将于 2026-11-30 在国内、国际站正式下线**，请迁移至 `agnes-3.0-flash`。以上状态/价格/日期均已在 v1.3.7–v1.3.10 逐条同步，本次按官方正式通知口径汇总固化，并明确「3.0 Pro / Sys1 1.0 两款均为付费模型」。官方文档已同步：[国际站 overview](https://agnes-ai.com/zh-Hans/docs/overview) / [国内站 overview](https://www.agnes-ai.cn/zh-Hans/docs/overview)。

**✅ agnes-3.0-pro 独立文档页改为「已正式上线」（2026-11-22 巡检发现）**：官方独立文档页（[国际站](https://www.agnes-ai.com/zh-Hans/docs/agnes-30-pro) / [国内站](https://www.agnes-ai.cn/zh-Hans/docs/agnes-30-pro)）均已由「即将上线」改为**「已正式上线」**，与定价页口径一致，此前记录的「定价页已上线、文档页仍写即将上线」不一致已消除；官方文档补齐规格 **1M 上下文 / 256K 最大输出**，价格不变（`$0.01/$0.10/$0.30`）；账户可用性与速率限制以控制台 / API Key 权限为准。

**⏳ agnes-2.5-flash 下线公告（2026-11-21 巡检发现）**：官方 [Agnes 2.5 Flash 模型文档](https://www.agnes-ai.com/zh-Hans/docs/agnes-25-flash) 与[定价页](https://www.agnes-ai.com/zh-Hans/docs/pricing)已发布公告——`agnes-2.5-flash` 将于 **2026 年 11 月 30 日**正式下线，请提前迁移至 `agnes-3.0-flash`（免费、512K 上下文、65,536 最大输出、三端点 + Thinking）。下线前的可用性、RPM 与计费以账户 / API Key 权限为准；`agnes-2.0-flash` 已废弃，勿作为兼容回退。

**🧠 agnes-sys1-1.0 已正式上线（2026-11-21 状态更新）**：官方定价页与独立文档页 `agnes-sys1-10` 均已由「即将上线」改为**「已正式上线」**，可通过 API 接入（权限以账户为准）；专用接口 `POST /v1/systemone`，`state` + `questions` 输入 / `answers` 输出（choice / noul），输入 `$0.03/M`、输出免费。官方新增内部自测估算成绩（均标注「预估」，非独立验证、非 AA 官方成绩）：HLE-MultiChoice 39.0%、When2Call 95.2%、WildGuardTest 93.6%、Omniscience 准确率 38.8% / 非幻觉率 73.7%、综合 71.0/100；`noul` 与 `confidence` 均保留原始数值，不做业务推定。

**Agnes 3.0 Flash 已上线：面向 Agent 编程与工具驱动任务的新一代文本模型，当前免费！**

- ✅ **所有 Flash 系列模型（文本 / 图像 / 视频）目前全部免费**，仅 Pro 推理系列与 `agnes-video-2.5` 为付费模型
- ✅ 最新文本模型 `agnes-3.0-flash`：512K 上下文、65,536 最大输出、三端点（Chat Completions / Responses / Anthropic 兼容 Messages）、支持 Thinking 模式；2026-11-26 官方补录**视频理解**输入（`video_url` 内容块 / MP4 Base64 Data URI，`agnes-3.0-pro` 同样支持）
- ✅ 最新图像模型 `agnes-image-2.5-flash`：整体能力全面超过 2.1 Flash，参数与尺寸完全一致，直接换模型名即可升级
- ✅ 注册官网 → 生成 KEY → 直接调用
- ✅ 文本、图像、视频全能适配，模型持续升级

**最新模型速览：**

| 模态 | 最新模型 | 状态 |
|------|----------|------|
| 文本 / Agent 编程 | `agnes-3.0-flash` | ✅ 免费 |
| 图像生成 / 编辑 | `agnes-image-2.5-flash` | ✅ 免费 |
| 视频生成 | `agnes-video-2.5-flash` | ✅ 免费（限时） |
| 视频生成（高清付费） | `agnes-video-2.5` | 💰 付费 |

- ⏱️ **文本模型 RPM 调整（2026-09-23）**：免费/默认额度由 20 RPM 下调至 **10 RPM**，企业认证由 40 下调至 **20 RPM**，Token Plan 1000 不变；图片、视频 RPM 维持不变
- 🔒 **实名认证及风控升级（2026-10-26 公告）**：国内站账号须于 2026-10-26 12:00 前完成实名认证（期限已过，当前 2026-11-07 未认证账号 RPM 已受限，建议尽快补认证）；认证入口 **https://platform.agnes-ai.cn/** ；本次**仅限国内站**，国际站暂不需要；未实名认证用户调用频率（RPM）将被降低，认证后解除；切勿在群内发送身份证照片、证件号码等敏感信息
- 📦 **订阅体系重构（2026-10-29 官方调整）**：新增 **Agent Plan**（Lite/Plus/Pro/Max，文本/图片/视频共用 Credits 计费）作为主推订阅；原有 **Token Plan 降级为「老用户保留」**（权益不变、暂不重新开放购买）；**免费/企业 RPM 改为「动态调整」**（以控制台为准，不再固定 10/20）；⚠️ **免费/限时免费仅适用于 default 用户**，Agent Plan / Token Plan 按刊例价（或折扣）计费；Token Plan **仅可调用 Flash 模型**；**Agent Plan 新增年付档位（付 10 个月：Lite $29.90 / Plus $149.90 / Pro $299.90 / Max $750）与加购永久积分包（Mini 20K $2.99 ~ Ultimate 600K $85.99），各套餐含文本 Flash/图片/视频限时折扣（如 Pro 0.6/0.6/0.7，以控制台为准）**
- 🧠 **新增决策模型 agnes-sys1-1.0 + Agnes 3.0 Pro 状态更新（2026-11-20 巡检发现）**：官方定价页新增「决策模型」分类与独立文档页 `agnes-sys1-10`；**`agnes-sys1-1.0`**（状态「即将上线」）使用**专用接口 `POST /v1/systemone`**，通过 `state` + `questions` 返回 `answers` 结构化决策结果（-choice/noul），输入 Token `$0.03/M`、**输出免费**，用于工作流路由 / 意图分类 / 规则判断，是 Agnes Harness 的 9B「System 1」决策模型；**`agnes-3.0-pro` 定价页由「即将上线」改为「已正式上线」**（刊例价 $0.01/$0.10/$0.30，与 2.5-pro-beta/theta 同档），当时独立文档页仍写「即将上线」（该口径不一致已于 2026-11-22 消除，独立文档页也改为已正式上线）；实际可用性以控制台 / 上线公告为准；三文件已同步，Skill 版本更新至 **v1.3.8**
- 🆕 **agnes-2.5-pro-theta 价格调整（2026-11-10 定价页巡检发现）**：`agnes-2.5-pro-theta` 刊例价由此前与 `agnes-2.5-pro` 同档（$0.045/$0.45/$0.90）**下调至与 `agnes-2.5-pro-beta` / agnes-3.0-pro 同档（$0.01/$0.10/$0.30，输入成本降约 78%）**，定位付费推理系列；default 用户按刊例价计费，Agent Plan 用户按文本 Pro 折扣（Lite 1.0 / Plus 0.95 / Pro 0.9 / Max 0.85）折算 Credits；具体 Context 窗口与能力以官方文档为准（暂无独立文档页）

**官方平台：** https://platform.agnes-ai.com

---

## 📦 仓库内容

| 文件 | 说明 | 用途 |
|------|------|------|
| `agnes-ai-api-documentation.md` | 完整 API 文档 | 整合官方全部接口信息，供 Agent 读取（**带版本号**） |
| `SKILL.md` | 通用支持 Skill | 兼容 OpenClaw / Claude Code / Claude Desktop / Hermes / Codex / WorkBuddy / Cherry Studio / Opencode / Kimi Work（**加载时检查更新**） |

---

## 🚀 快速开始

### 方式一：Skill（⭐ 推荐，AI 工具链集成）

将 `SKILL.md` 放入你的 AI 工具 Skill 目录，即可让 Agent 自动：

- 指导新用户完成 Agnes AI 接入
- 诊断 401/400/429/500/503 等错误
- 排查视频排队过长、图像生成失败等问题
- 指导 Thinking 模式、流式输出、工具调用等高级功能
- 指导 Codex、OpenClaw、Hermes、Claude CLI/Desktop、WorkBuddy、Cherry Studio、Opencode 等工具集成

**兼容工具：** OpenClaw、Claude Code、Claude Desktop、Hermes、Codex、WorkBuddy、Cherry Studio、Opencode、Kimi Work

**📋 一键安装（复制发给 Agent）：**
```
请读取并安装 Agnes AI 支持 Skill：https://github.com/lj1270998580-crypto/Agnes-help-skill
```

安装完成后，只需配置 Agnes API Key 即可使用。告诉 Agent"我要生图""我要生视频"，Agent 会自动判断并执行。

### 方式二：Agnes 创意空间（推荐自助创作与排查）

无需下载，直接访问 **Agnes 创意空间** 在线使用：

**🔗 https://ailabing.cn/tools/agnes-creative-space/**

**功能：**
- ✨ **生成模式**：文生图、图生图、文生视频、图生视频
- 💬 **对话模式**：Agnes AI 智能助手，支持图片分析、自助排查问题、接入指导
- 🎨 **参数调节**：支持多种尺寸比例、自定义参数调整
- 🔑 **API Key 设置**：输入自己的 Agnes API Key 即可直接使用

**适用场景：**
- 快速体验 Agnes AI 图像/视频生成能力
- 通过对话模式自助排查问题、获取接入建议
- 无需搭建环境，浏览器直接创作

### 方式三：API 文档（推荐 Agent / 开发者）

`agnes-ai-api-documentation.md` 整合了 Agnes AI 官方文档的全部内容：

- 概述与核心能力
- **Agnes 3.0 Flash**（最新 · 免费）：三端点、512K 上下文、65,536 最大输出、Thinking 模式与示例
- Agnes 2.0 Flash / 2.5 Flash 完整参数与示例
- Agnes 2.5 Pro / Pro Beta / Pro Alpha（付费推理）参数与价格
- **Agnes Image 2.0 / 2.1 / 2.5 Flash**完整参数与示例
- Agnes Video 2.5 / 2.5 Flash / V2.0 完整参数与示例（含异步轮询与画幅像素表）
- **Token Plan 订阅配额与 RPM 限制**
- 隐私政策与服务条款

---

### 自动更新提醒

本仓库的所有文件都支持**版本检查与更新提醒**：

- **SKILL.md**：每次被 Agent 加载时，Agent 会检查 GitHub 最新 commit，有更新则在回复开头提醒用户
- **API 文档**：文件头部标注版本号，建议定期同步最新版

**手动检查更新方式：**
1. 访问 GitHub 仓库查看最新 commit：https://github.com/lj1270998580-crypto/Agnes-help-skill
2. 或直接让 Agent 执行：`请检查 Agnes AI 支持 Skill 是否有更新`

---

## 🔑 接入要点速记

```
Base URL（国际站账号）: https://apihub.agnes-ai.com/v1
Base URL（国内站账号）: https://api.agnes-ai.cn/v1
Base URL（国际站账号·国内网络镜像）: https://apihub.agnes-ai.cn/v1
Headers:
  Authorization: Bearer YOUR_API_KEY
  Content-Type: application/json
```

**模型名称：**
- **Agent 编程 / 工具调用（最新）：`agnes-3.0-flash`（免费）** — 512K 上下文、65,536 最大输出、Chat Completions / Responses / Messages 三端点、支持 Thinking
- 通用对话：`agnes-3.0-flash`（免费；`agnes-2.5-flash` 将于 2026-11-30 下线）
- 编程/Agent/推理：`agnes-3.0-flash`（免费，支持 Thinking）
- 结构化决策（已正式上线）：`agnes-sys1-1.0`，专用接口 `POST /v1/systemone`（输入 $0.03/M、输出免费）
- 高级推理（付费，GA）：`agnes-2.5-pro`
- 高级推理（付费，Beta）：`agnes-2.5-pro-beta`
- 高级推理（付费，Alpha）：`agnes-2.5-pro-alpha`
- 兼容旧版：`agnes-2.0-flash`（免费）
- **图像生成（最新 · 推荐）：`agnes-image-2.5-flash`（免费）**
- 图像生成：`agnes-image-2.1-flash`（免费）
- 视频生成（推荐 / 免费）：`agnes-video-2.5-flash`
- 视频生成（付费，高清）：`agnes-video-2.5`
- 视频生成（旧版 / 免费）：`agnes-video-v2.0`

**⚠️ 视频接口重要提醒：**
- 🎬 **Agnes Video 2.5 Flash 已正式上线，限时免费（$0/秒）**：支持 text / keyframe / reference 三种模式，详见[国际站文档](https://www.agnes-ai.com/zh-Hans/docs/agnes-video-25-flash) / [国内站文档](https://www.agnes-ai.cn/zh-Hans/docs/agnes-video-25-flash)
- **Agnes Video 2.5（付费高清版）**也已上线：720P/1080P/1K/2K 四档（2026-09 起取消 960P），`reference` 模式支持视频输入，详见[国际站文档](https://www.agnes-ai.com/zh-Hans/docs/agnes-video-25) / [国内站文档](https://www.agnes-ai.cn/zh-Hans/docs/agnes-video-25)
- **必须用 `video_id` 查询视频结果**：`GET /agnesapi?video_id=<ID>`
- **不要用 `task_id` 查询**，会导致排队异常延长（超过 5 分钟大概率是接口搞错了）

---

## 📖 Agnes Help Skill 教程图

> 一图看懂：如何安装 Skill、如何用 Skill 生图/生视频、如何用 Skill 接入工具、如何用 Skill 排查问题

![Agnes Help Skill 教程信息图](https://raw.githubusercontent.com/lj1270998580-crypto/Agnes-help-skill/main/assets/agnes-help-skill-tutorial.png)

---

## 📚 官方与社区资源

| 资源 | 链接 |
|------|------|
| 官方平台 | https://platform.agnes-ai.com |
| 官方文档（国际站） | https://www.agnes-ai.com/zh-Hans/docs/overview |
| 官方文档（国内站） | https://www.agnes-ai.cn/zh-Hans/docs/overview |
| 操作手册 | https://agnes-ai.com/doc/常用接入文档 |
| 文本文档（3.0 Flash · 国际站） | https://www.agnes-ai.com/zh-Hans/docs/agnes-30-flash |
| 文本文档（3.0 Flash · 国内站） | https://www.agnes-ai.cn/zh-Hans/docs/agnes-30-flash |
| 图像文档（Image 2.5 Flash · 国际站） | https://www.agnes-ai.com/zh-Hans/docs/agnes-image-25-flash |
| 视频文档（2.5 · 国际站） | https://www.agnes-ai.com/zh-Hans/docs/agnes-video-25 |
| 视频文档（2.5 · 国内站） | https://www.agnes-ai.cn/zh-Hans/docs/agnes-video-25 |
| 视频文档（2.5 Flash · 国际站） | https://www.agnes-ai.com/zh-Hans/docs/agnes-video-25-flash |
| 视频文档（2.5 Flash · 国内站） | https://www.agnes-ai.cn/zh-Hans/docs/agnes-video-25-flash |
| 视频文档（v2.0） | https://agnes-ai.com/doc/agnes-video-v20 |
| OpenClaw 接入 | https://agnes-ai.com/doc/cid1 |
| Hermes 接入 | https://agnes-ai.com/doc/cid2 |
| Claude CLI 接入 | https://agnes-ai.com/doc/cid3 |
| Claude Desktop 接入 | https://agnes-ai.com/doc/cid4 |
| WorkBuddy 接入 | https://agnes-ai.com/doc/cid5 |
| Cherry Studio 接入 | https://agnes-ai.com/doc/cid6 |
| Opencode 接入 | https://agnes-ai.com/doc/cid7 |
| Codex++ 接入 | https://agnes-ai.com/doc/cid8 |
| 常见问题 QA | https://icn1d2hdv39m.feishu.cn/wiki/R7TEwjadJibD62kWeS9cubtpnPi |
| **Bug 反馈与需求建议** | **https://github.com/AgnesAI-Labs/Agnes-AI/issues** |
| **反馈进度看板** | **https://github.com/users/AgnesAI-Labs/projects/1** |
| 支持邮箱 | support@agnes-ai.com |

---

## 🔄 更新记录

| 日期 | 更新内容 |
|------|----------|
| 2026-12-12 | **补录官方 Agnes Harness API（AGH）开放与独立计费**：官网订阅计划页 FAQ 由「后续规划、当前未开放」改为「控制台查看开通入口与可用状态」，定价页新增 AGH 计费章节，并上线 agh-overview / agh / agh-api / agh-billing 四个独立文档页（国际站 + 国内站同步，页面内容日期 2026-12-10，晚于当日巡检）。沙箱 $0.10/小时（¥0.70/小时，分钟级、最低 1 分钟）、工具调用 $0.01/次（¥0.07/次，当前限免、成功计费）、模型 Token 按所选模型计费，三者分开核算；控制台开启、专用 `agh_sk_` Key、连接发现 `POST /api/agh/connection`、双层鉴权与「关闭本地客户端不等于关闭云端沙箱」等要点一并写入 SKILL.md 公告区与第 4 章、API 文档新增独立章节、README 公告区；四处版本更新至 **v1.3.19**。其余模型、价格、RPM、订阅、折扣、闲时七折与 2.5-flash 下线状态无变化 |
| 2026-12-10 | **订正官方 Agnes Video 3.0 Preview 分辨率为仅 1080P 单档**：国际站定价页 / 独立文档页与国内站对应页面当前均只列 `1080P`（定价页刊例价表仅 `1080P $0.08/秒` 一行、文档页概述「分辨率支持 1080P」、`size` 参数仅 `"1080P"`；国内站 ¥0.50/秒），两站 live 一致。本地此前记录的 480P/720P/1080P 三档口径作废；价格、接口、轮询建议与其余模型集合、价格、RPM、订阅、折扣，以及 3.0-pro 闲时七折、2.5-flash 下线状态均无变化。更新 SKILL.md 公告区/免费模型表/状态更新/第 4 章视频小节、README 公告区、API 文档顶部通知与视频章节；四处版本更新至 **v1.3.18** |
| 2026-12-08 | **同步官方 Agnes Video 3.0 Preview 由「待上线」转为「已上线」并公布价格与接口**：国际站定价页 / 独立文档页 / 订阅计划页与国内站对应页面均更新为「已在国际站上线，优先在 Agent Plan 中开放体验」，公布模型 ID `agnes-video-3.0-preview`、仅文生视频（`mode: "text"`）、480P/720P/1080P 刊例价 $0.08/秒（国内站 ¥0.50/秒）、创建 `POST /v1/videos`、查询 `GET /agnesapi?video_id=...&model_name=agnes-video-3.0-preview`（不含 `/v1` 前缀）、请求参数与查询超时/轮询建议（180 秒 / 10 秒 / 3,600 秒）；更新 SKILL.md 公告区/免费模型表/模型选择表/视频文档链接/第 4 章视频模型小节、README 公告区、API 文档顶部通知与目录/视频章节；四处版本更新至 **v1.3.17**；其余模型、价格、RPM、订阅与折扣均无变化 |
| 2026-12-07 | **同步官方 Agnes Video 3.0 Preview 预告（待上线）**：国际站与国内站定价页「视频模型」章节新增条目「Agnes Video 3.0 Preview 待上线，仅支持文生视频。刊例价、接口参数与计费规则待公布。」并上线独立文档页 agnes-video-30-preview（两站 live 一致）。状态为待上线、尚未开放调用，接口/计费规则均待公布，Skill 不提供虚构参数；当前可用视频模型仍为 agnes-video-2.5-flash / agnes-video-2.5。更新 SKILL.md 公告区/免费模型表/模型选择表/视频文档链接/第 4 章视频模型小节、README 公告区、API 文档顶部通知与目录/视频章节；四处版本更新至 **v1.3.16**；其余模型、价格、RPM、订阅与折扣均无变化 |
| 2026-12-03 | **同步官方 agnes-3.0-pro 闲时优惠与 2.5-flash 下线条目变更**：官方国际站/国内站定价页、3.0 Pro 文档与订阅计划页新增 `agnes-3.0-pro` 限时闲时七折（2026-12-03～12-31 23:59:59，UTC+8；工作日 21:00～次日 09:00 + 周末全天；$0.07/$0.007/$0.21 每百万 Token，国内站 ¥0.49/¥0.049/¥1.40；Agent Plan 叠加 `Credits = 刊例价 Credits × 套餐折扣 × 0.7`）；官方定价页文本模型表移除 `agnes-2.5-flash`、`agnes-25-flash` 文档页 301 跳转 `agnes-30-flash`，按已下线处理并迁移至 `agnes-3.0-flash`。更新 SKILL.md 公告区/免费模型表/模型选择表/3.0-pro 与 2.5-flash 小节、README 公告区、API 文档顶部通知与第九章/10.7；四处版本更新至 **v1.3.15**；其余模型、价格、RPM、套餐档位与积分包无变化 |
| 2026-11-30 | **同步官方 Agent Plan「5 小时窗口限额限时取消」政策**：国际站 + 国内站订阅计划页均以加粗提示「5 小时窗口限额限时取消，恢复时间以公告为准」，四档套餐卡片标注「5 小时限额限时取消」并新增「5 小时窗口限时取消与扣款顺序」小节；活动期间按套餐剩余 Credits 使用、不受原窗口额度限制，扣款顺序 ① 套餐剩余 Credits → ② 加购积分包 → ③ 余额不足补充额度；不增加总量、不补回已消耗额度，套餐有效期 / 折扣 / RPM 仍生效，不影响 Token Plan 配额。修正 SKILL.md 公告区 / Agent Plan 要点 / 429 速查表、README 公告区、API 文档 10.7 的「受 5 小时窗口限额约束」旧口径；套餐价格 / 折扣 / 积分包 / 6,600 Credits=$1 与模型集合、价格、RPM、下线日期均无变化；四处版本更新至 **v1.3.14** |
| 2026-11-26 | **同步官方 Agnes 3.0 Flash / 3.0 Pro 新增视频理解（video_url 输入）**：国际站 + 国内站独立文档页均已将输入模态补为「文本、图像 URL、视频画面（Chat Completions）」，新增视频理解小节与 MP4 Base64 Data URI 请求示例（黄→蓝→红画面顺序识别，官方称已在国际站验证）；更新 SKILL.md 公告区与第 4 章两模型小节、README 公告区、API 文档 3.0 Flash / Pro 系列章节与文档版本，四处版本更新至 **v1.3.13**；模型集合、价格、RPM、订阅与下线日期均无变化 |
| 2026-11-23 | **修复 GitHub issues #2 与 #4**：① **#2 frontmatter 非法 YAML**——删除 SKILL.md 第 9 行 `>  触发词` 行首 `>` 并补齐 2 空格缩进，PyYAML `safe_load` 实测通过、description 恢复完整 431 字符（此前严格解析器报 ScannerError、触发词段丢失）；② **#4 国内站 Endpoint 未说明**——按官方国内站 overview / agnes-30-pro 补上原生 Base URL `https://api.agnes-ai.cn/v1`，明确与 `apihub.agnes-ai.cn`（国际站国内网络镜像）的区别及账号/Key 不互通；同步 SKILL.md 域名段落/接入速记/排障/检查清单、README 速记、API 文档基本网址；四处版本更新至 **v1.3.12** |
| 2026-11-23 | **按官方正式通知汇总固化，明确两款新模型均为付费模型**：官方发布《Agnes 新模型上线及旧模型下线通知》——`agnes-3.0-pro` 文本模型与 `agnes-sys1-1.0` 决策模型已正式上线 API 平台且**两款均为付费模型**，`agnes-2.5-flash` 将于 2026-11-30 在国内、国际站下线并迁移 `agnes-3.0-flash`；状态/价格/日期均已在 v1.3.7–v1.3.10 逐条同步，本次仅按官方正式通知口径汇总并补充「付费模型」定性，无新增模型/改价/日期变更；更新 SKILL.md 公告区与 Sys1 付费定性、README 公告区、API 文档顶部通知；四处版本更新至 **v1.3.11** |
| 2026-11-22 | **同步官方 agnes-3.0-pro 独立文档页「已正式上线」与规格补齐**：官方独立文档页（国际站 + 国内站）由「即将上线」改为 **「已正式上线」**，与定价页口径一致，此前「定价页已上线、文档页仍写即将上线」的不一致已消除；官方文档补齐 **1M 上下文 / 256K 最大输出**（本地此前记 65,536 输出，以官方文档当前 256K 为准），价格不变（$0.01/$0.10/$0.30）；更新 SKILL.md 公告区/免费模型一览状态/模型选择表/第 4 章 3.0-pro 小节、README 公告区、API 文档顶部说明与第九章 2.5 Pro 系列表；四处版本更新至 **v1.3.10** |
| 2026-11-21 | **同步官方 agnes-2.5-flash 下线公告与 agnes-sys1-1.0 正式上线**：`agnes-2.5-flash` 将于 **2026-11-30** 下线，官方建议迁移至 `agnes-3.0-flash`；更新 SKILL.md 公告区/免费模型一览/模型选择表/第 4 章模型小节/最佳实践与 Codex 模型表，README 公告区，API 文档顶部状态说明与 Sys1 章节；`agnes-sys1-1.0` 定价页与独立文档页均由「即将上线」改为「已正式上线」（接口 `POST /v1/systemone`、输入 $0.03/M、输出免费不变），并补录官方内部自测估算成绩（标注预估、非独立验证）；Skill 版本更新至 **v1.3.9** |
| 2026-11-20 | **同步官方新增决策模型 agnes-sys1-1.0 与 agnes-3.0-pro 状态更新**：官方定价页新增「决策模型」分类并上线独立文档页 `agnes-sys1-10`；新增 `agnes-sys1-1.0`（即将上线，专用接口 `POST /v1/systemone`，`state`+`questions` 输入、`answers` 结构化输出，含 choice/noul 题型，输入 $0.03/M、输出免费，Agnes Harness 的 9B System 1 决策模型）；`agnes-3.0-pro` 定价页标注由「即将上线」改为「已正式上线」（$0.01/$0.10/$0.30，独立文档页仍写即将上线、以控制台 / 上线公告为准）；同步更新 SKILL.md 公告区/模型选择表/第 4 章新增两小节、README 公告区、API 文档新增决策模型章节与目录；Skill 版本更新至 **v1.3.8** |
| 2026-11-10 | **官方定价页 agnes-2.5-pro-theta 价格调整**：agnes-2.5-pro-theta 刊例价由此前 pro 档（$0.045/$0.45/$0.90）下调至与 pro-beta / 即将上线的 agnes-3.0-pro 同档（$0.01/$0.10/$0.30，输入成本降约 78%）；同步修正 SKILL.md 模型选择表/免费模型一览/公告区/第 4 章 theta 小节、README 公告区与更新记录、API 文档定价页说明与文档版本号；补全三文件模型折扣表为「基础折扣（限时促销折扣）」格式以对齐官方页；Skill 版本更新至 **v1.3.7**；另将 agnes-3.0-pro（即将上线）预览刊例价由旧的 pro 档 $0.045/$0.45/$0.90 订正为官方定价页当前同档 $0.01/$0.10/$0.30 |
| 2026-11-08 | **官方定价页新增付费推理模型 agnes-2.5-pro-theta**：官方 pricing 页新增 `agnes-2.5-pro-theta`，与 `agnes-2.5-pro` 同属付费推理系列、刊例价完全一致（缓存命中 $0.045 / 输入 $0.45 / 输出 $0.90 / 1M）；同步 SKILL.md 模型选择表、免费模型一览、第 4 章新增小节与公告区，README 公告区与更新记录，API 文档目录、版本号与定价页新增说明；并就 Agent Plan 各档图片/视频 RPM 与 API 文档 10.7 对齐；Skill 版本更新至 **v1.3.6** |
| 2026-11-07 | **据官方订阅计划页补充 Agent Plan 年付档位、加购 Credits 积分包价格与完整模型折扣系数**：新增 Agent Plan 年付（付 10 个月：Lite $29.90 / Plus $149.90 / Pro $299.90 / Max $750）；加购永久积分包 Mini 20K $2.99 / Standard 100K $14.99 / Premium 240K $34.99 / Ultimate 600K $85.99；补全各套餐模型折扣系数（文本 Flash / 图片 / 视频限时折扣，文本 Pro 较小）；换算基准 6,600 Credits = $1；SKILL.md 与 API 文档「10.7 Agent Plan」同步，README 公告区与更新记录同步；Skill 版本更新至 **v1.3.5**（并修正 API 文档版本号遗留的 v1.3.3 → v1.3.5） |
| 2026-11-07 | **同步官方 2026-10-29 订阅体系重构与 RPM 动态调整**：新增 Agent Plan（Lite/Plus/Pro/Max，全模态 Credits 计费）作为主推订阅；Token Plan 降级为「老用户保留」；免费/企业 RPM 改为动态调整（不再固定 10/20）；明确「免费/限时免费仅适用于 default 用户」、Token Plan 仅可调用 Flash 模型；更新 Token Plan 配额模型名（agnes-3.0-flash / agnes-image-2.5-flash / agnes-video-2.5-flash）；API 文档第 10 章新增「10.7 Agent Plan」小节、补充 agnes-3.0-pro 即将上线预告；SKILL.md 公告区新增 Agent Plan 通知、修正免费模型与 RPM 口径、429 速查表；README 公告区与更新记录同步；Skill 版本更新至 **v1.3.4** |
| 2026-11-07 | **同步官方「实名认证及风控升级通知（2026-10-26）」**：国内站账号须完成实名认证，未认证用户调用频率（RPM）将被降低、认证后解除；认证入口 https://platform.agnes-ai.cn/ ，本次仅限国内站、国际站暂不需要；提醒切勿在群内发送身份证等敏感信息；在 SKILL.md 公告区、README 公告区与 API 文档「10.6 实名认证与风控升级」章节同步新增，并补充国内官网 platform.agnes-ai.cn；Skill 版本更新至 **v1.3.3** |
| 2026-09-23 | **同步官方文本模型 RPM 调整通知与视频参数差异提醒**：免费/默认额度文本 RPM 由 20 下调至 **10**、企业认证由 40 下调至 **20**、Token Plan 1000 不变（2026-09-23 起生效）；图片、视频模型 RPM 维持不变；新增「视频模型参数差异提醒」，强调 `agnes-video-2.5` / `agnes-video-2.5-flash` / `agnes-video-v2.0` 三者请求参数存在差异、不可直接复用或混用，需按实际调用模型查阅对应官方文档；同步更新 API 文档文本 RPM 表、生效日期与视频章节提醒；Skill 版本更新至 **v1.3.2** |
| 2026-09-09 | **仓库说明全面更新**：公告区改为 Agnes 3.0 Flash 上线口径并新增「最新模型速览」表；顶部标注当前 Skill 版本；API 文档清单补充 3.0 Flash、Image 2.5 Flash 与 Token Plan/RPM 章节；资源表新增 3.0 Flash（国际/国内站）与 Image 2.5 Flash 官方文档链接；同步修正 `agnes-ai-assistant.html`（移除已下线的 `agnes-1.5-flash`，改为 3.0 Flash / 2.5 Flash / Image 2.5 Flash / Video 2.5 系列）与 API 文档中 3 处下线模型示例；SKILL.md 旧公告标注为历史并修正「全模态免费」的过时口径；Skill 版本更新至 **v1.3.1** |
| 2026-09-09 | **新增 Agnes 3.0 Flash**：`agnes-3.0-flash`，面向 Agent 编程与工具驱动任务，512K 上下文 / 65,536 最大输出，支持 Chat Completions、Responses、Anthropic 兼容 Messages 三端点与 Thinking 模式，当前免费（刊例价 $0.005/$0.05/$0.15，现价全 $0）；**新增 Agnes Image 2.5 Flash**：`agnes-image-2.5-flash`，整体能力全面超过 2.1 Flash，参数与尺寸完全一致可直接换名升级，当前免费；**`agnes-video-2.5` 分辨率档位更新**：`960P` 取消，改为 `720P` / `1080P` / `1K` / `2K`，补充三档画幅像素表、参考媒体限制（图片 8 / 视频 1 / 音频 3，总数 ≤12）与音画协同说明；`agnes-video-2.5-flash` 补充参考音频上限 3 段与 720P 实测像素表；Skill 版本更新至 **v1.3.0** |
| 2026-08-27 | 核验官方 Token Plan FAQ 与定价页：**RPM 数值全部确认无误**（文本 20/40/1000，图片 1K:20/2K:10/3K-4K:1，视频 1/2/5）；新增 **Token Plan 订阅配额说明**（文本 `agnes-2.5-flash` 每 5 小时 1,500~30,000 次、图片每天 4,000 张、视频每天 500 秒）；明确 **所有 Flash 系列模型当前全部免费**（文本/图像/视频均 $0，仅 Pro 系列与 `agnes-video-2.5` 付费）；补全 `agnes-video-2.5` 输入视频时长计入总时长的计费规则；模型选择表统一标注免费/付费；Skill 版本更新至 **v1.2.22** |
| 2026-08-27 | 同步官方文档大版本更新：`agnes-2.5-pro-alpha` 已转**付费模型**（Context 1M，Cache hit $0.045，权重 Apache 2.0 开源）；新增付费推理模型 `agnes-2.5-pro`（GA）与 `agnes-2.5-pro-beta`（Beta，$0.10/$0.30/1M）；新增视频模型 `agnes-video-2.5`（付费高清，720P/960P/2K，reference 支持视频输入）；`agnes-2.5-flash` 与 Pro 系列补充 Responses / Messages 端点；修正 `agnes-2.0-flash` 价格（$0.03/$0.15）与图像模型按张计费明细（1K $0.010–4K $0.024，前 3 张参考图免费）；官方文档链接统一至新站 /zh-Hans/docs；Skill 版本更新至 **v1.2.21** |
| 2026-08-27 | **Agnes Video 2.5 Flash 正式上线，限时免费（$0/秒，原价 $0.025/秒）**：新增模型 `agnes-video-2.5-flash`（`POST /v1/videos`），支持 text / keyframe / reference 三种模式，`size` 固定 `"720P"`，`seconds` 支持 `"4"`–`"12"`，`reference` 模式最多 5 张图片；官方文档同步更新（[国际站](https://www.agnes-ai.com/zh-Hans/docs/agnes-video-25-flash) / [国内站](https://www.agnes-ai.cn/zh-Hans/docs/agnes-video-25-flash)）；同步更新 Skill 版本至 **v1.2.20** |
| 2026-07-28 | 移除 HTML 交互式助手板块（对用户帮助有限）；`agnes-2.5-pro-alpha` 更新为**测试中**状态（暂无付费通道）；仓库描述与文档同步为最新版 |
| 2026-07-28 | 新增国内 **.cn 域名支持**：Base URL（国内）`https://apihub.agnes-ai.cn/v1`，方便国内用户直接访问；同步更新 Skill 版本至 **v1.2.18** |
| 2026-07-27 | 新增 Agnes 2.5 系列模型支持：`agnes-2.5-flash`（2.0 升级版，API 兼容，512K/65.5K，免费）和 `agnes-2.5-pro-alpha`（付费推理模型，262K，$0.45/$0.90/1M）；`agnes-1.5-flash` 已从模型列表移除 |
| 2026-07-27 | 同步官方视频文档更新：补充 ~18s 视频时长配置（441帧@24fps）、支持 480p/720p/1080p 三档分辨率、5 种宽高比、关键帧动画模式；经全面检查，官方暂未发布新模型 |
| 2026-06-30 | 同步官方 Token Plan 文档更新：图片模型支持 **1K/2K/3K/4K 四档分辨率**，RPM 按分辨率分档（1K:20, 2K:10, 3K/4K:1）；文本模型 RPM 20，视频模型 RPM 1；尺寸必须是 **16 的倍数**，否则返回 500 错误；新增 Token Plan 订阅损耗说明 |
| 2026-06-30 | 同步官方文档更新：Opencode 接入指南从通用模板升级为**完整配置指南**（含 CLI 配置、Desktop 配置、环境变量设置、验证步骤），修复章节编号错误（17.x → 18.x） |
| 2026-06-23 | 新增 **自动更新检查**功能：Skill 加载时自动检测版本，读取更新日志告知用户具体更新内容，并询问是否更新；新增 **问题反馈与官方渠道指引**章节（Bug 反馈、需求建议、进度查询三种场景） |
| 2026-06-23 | 视频生成 **RPM 限制调整为 1**（每分钟内只能生成 1 个视频），文本/图像模型保持 RPM 20；同步更新所有文档中的 RPM 说明 |
| 2026-06-13 | 新增 **Agnes 创意空间**（https://ailabing.cn/tools/agnes-creative-space/）为**方式二**，支持在线生成（文生图/图生图/文生视频/图生视频）和对话模式自助排查问题 |
| 2026-06-10 | 隐藏社区 Skill 推荐（可能未及时更新），仅保留本仓库官方维护的内容 |
| 2026-06-09 | Skill 改为**方式一（⭐ 推荐）**，新增 Agnes Help Skill **教程信息图**和完整**使用说明**（生图/生视频、接入工具、排查问题三大场景） |
| 2026-06-08 | Agnes-2.0-Flash 上下文窗口回退：官方从 1M 回退至 **256K**（Context 1M → 256K，Max Output 1M → 64K），此前 1M 支持因稳定性问题已回退 |
| 2026-06-07 | 精简触发词列表，新增 **Prompt 模板库**章节（文生图/图生图/视频/文本模板） |
| 2026-06-06 | 修复图生图 `image` 参数位置：必须放在 `extra_body` 中，不能放请求体顶层（官方文档错误修正） |
| 2026-06-06 | 补充 Codex++ 官方接入指南（区分 GUI 工具与 CLI 工具） |
| 2026-06-06 | 初始版本：整合官方文档、创建交互式 HTML 助手、编写通用 Skill |

---

## ⚠️ 免责声明

本仓库为社区整理的非官方资源，内容基于 Agnes AI 官方公开文档。如有与官方文档冲突之处，请以官方文档为准。

> Agnes AI 官方公司：Sapiens AI / Agnes AI
