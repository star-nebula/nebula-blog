---
title: JobForge：本地求职工作台
abstract: 本地求职工作台：简历 → 关键词 → 岗位抓取（BOSS 直聘）→ 匹配度排序，一条龙单机工具。Windows 优先，数据全落本机 SQLite。
created: 2026-07-07
updated: 2026-12-08
type: 教程
tags:
  - 作坊
  - 求职
  - Python
  - FastAPI
  - SQLite
---

# JobForge：本地求职工作台

**在线演示**：https://star-nebula.github.io/JobForge-workbench/ ｜ **源码**：https://github.com/star-nebula/JobForge-workbench

> 简历 → 关键词 → 岗位抓取（BOSS 直聘）→ 匹配度排序，一条龙单机工具。数据全落本机 SQLite，不上云、不买号。

## 为什么做这个项目？

找工作最耗时间的不是投递，而是**筛选**：打开招聘软件，一屏几十个岗位，绝大多数和自己不匹配。JobForge 的思路很简单——把「简历解析 → 关键词提取 → 岗位抓取 → 匹配打分」串成一条本地流水线，让机器先帮你把不合适的岗位筛掉，人只看剩下的。

它不是聚合器，也不是自动投递机器人——它是一个**单机工作台**：数据全在本机、抓取走真实浏览器、排序用可解释的规则 + LLM 辅助。

## 平台要求

仅支持 Windows 10 / 11。原生抓取通道依赖 Windows UI 自动化（pywinauto / UIA TextPattern）与键鼠自动化（pyautogui / pygetwindow），这些仅 Windows 可用的库在 server 启动的 import 链上——macOS / Linux 下 server 无法启动。另需桌面版 Chrome 与 Python 3.10+。

## 核心功能

- **个人资料**：简历上传解析、字段比对采纳、本地规则评分与优化建议、简历预览、导出 PDF
- **智能抓取**：从简历关键词抓取 BOSS 岗位（原生浏览器通道），抓取历史 + 岗位级防重复
- **岗位市场**：岗位落库、JD 详情抓取与正文清洗、按 AI 分析分排序、JD 获取统计（已获取 / 未获取 / 疑似残缺，胶囊可点击筛选；疑似残缺可在详情弹窗人工确认或重抓）
- **匹配判断**：只剩一条链路——AI 分析（LLM 通读 JD + 标题 / 薪资 / 城市 / 岗位标签等硬信息），卡片只给这一个分数，还没分析的岗显式标「待分析」而不是拿代理分冒充
- **AI 能力**（多模型配置，OpenAI 兼容协议，密钥仅存本机 SQLite）：BOSS 打招呼语生成、岗位 AI 匹配分析（详情弹窗自动运行 + 岗位市场一键批量）、简历润色（diff 比对后采纳）
- **投递流水线**：看板拖拽管理 6 状态（discovered / reviewing / applied / interviewing / rejected / offered）
- **消息中心**：只读同步 BOSS 直聘会话（CDP 响应拦截）
- **悬浮进度窗**：抓取期间置顶显示进度，带暂停 / 继续 / 结束按钮；窗口不抢焦点、鼠标点击穿透，不会打断正在进行的键鼠抓取

## 界面一览

### 个人资料与简历解析

![[jobforge-profile.png|个人资料：字段解析比对与「简历体检」得分]]

左侧填个人信息与工作 / 教育经历，右侧上传简历后自动解析比对，右侧同时给出「简历体检」得分与逐项优化建议。

### 岗位市场

![[jobforge-job-market.png|岗位市场：按 AI 分析分排序的岗位卡片]]

岗位以卡片网格展示，顶部可按 AI 分析分排序、按状态与城市筛选，并显示 JD 获取覆盖率；每张卡直达原始岗位、进入评估或标记不合适。

### 投递流水线

![[jobforge-pipeline.png|投递流水线：按状态分列的看板]]

岗位按状态分列成看板（评估中 / 已投递 / 面试中 / 已 Offer / 不合适），卡片可拖拽改状态，临近或已过期的岗位带「已过期」提醒。

### 数据看板

![[jobforge-dashboard.png|数据看板：指标卡、发现趋势与状态分布]]

顶部是累计岗位 / AI 高分 / 已投递 / 面试中四张指标卡，下方是近 14 天「发现趋势」折线图与投递流水线各状态的实时分布。

## 技术选型

| 技术决策 | 选定方案 | 为什么选这个 |
|---------|---------|-------------|
| 后端 | FastAPI | 单进程拉起全部子进程，接口清晰 |
| 数据库 | SQLite | 零配置，数据全落本机 |
| 抓取通道 | Windows UI 自动化（pywinauto / UIA） | 走真实浏览器，不用买号 / 不绕风控 |
| 键鼠自动化 | pyautogui / pygetwindow | 处理弹窗、焦点切换 |
| LLM | OpenAI 兼容协议（多模型可配） | 密钥仅存本机，模型可换 |
| 前端 | 单页 HTML（6 视图） | 无构建链，直接由 server 托管 |
| 会话同步 | CDP 响应拦截 | 只读，不改 BOSS 数据 |

## 数据流与目录结构

```
JobForge-workbench/
├─ src/jobforge/
│  ├─ server.py                  # FastAPI 入口
│  ├─ paths.py                   # 项目路径唯一来源（代码位置与数据位置解耦）
│  ├─ spider.py  fetch_jd.py  fetch_jd_native.py  fetch_gate.py
│  ├─ db.py  llm.py  profile.py
│  └─ tools/                     # 子进程脚本，由 server 以 python -m jobforge.tools.* 拉起
│     └─ hud.py  messages.py  grab_cookies.py
├─ web/job-workbench.html        # 前端单页（6 视图）
├─ data/                         # 运行时数据（不入库）：jobs.db、cookies.json、messages.json、chrome-profile/
├─ tests/                        # pytest 回归
├─ docs/                         # architecture.md（信息架构图）+ screenshots/
└─ run.bat  setup.bat  requirements.txt  README.md
```

**路径唯一来源**：数据文件路径一律从 `paths.py` 取，不再各自用 `__file__` 推算——搬代码不会带走数据。CDP 调试 Chrome 的 user-data-dir（含 BOSS 登录态）也放在 `data/chrome-profile/`。

**投递状态单一真相**：前端 `STATUS_META`（看板列、详情弹窗状态选择器、仪表盘管道都从它派生），后端 `db.VALID_STATUSES`。两者同集合、且每个状态都有可达的写库入口，由 `tests/test_frontend_status_contract.py` 钉住。

## 快速开始

```bash
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
python -m jobforge.server        # 启动 FastAPI + 前端单页
```

首次运行会在 `data/` 下初始化 `jobs.db`，并按需拉起 Chrome（CDP 调试模式）。

## 两个值得讲的「坑」

### 坑 1：状态列和数据库状态不一致

早期看板只渲染 4 列，但数据库里已有 6 种状态——`rejected` / `offered` 在 UI 上无从设置，库里 114 个岗位因此只剩两个值能被看到。

**解法**：把状态定义收敛成单一真相（前端 `STATUS_META` 与后端 `db.VALID_STATUSES` 同集合），并加 `test_frontend_status_contract.py` 回归钉死。

### 坑 2：`.bat` 文件行尾被改坏

`.bat` 必须是 CRLF 行尾。如果构建 / 编辑器把它改成 LF，`cmd.exe` 会在「chcp 切换代码页 + 中文注释 + 裸 LF」下按字节偏移错位解析，静默吃掉 `set "PYTHONPATH=..."` 这一行。

**解法**：在 `.gitattributes` 里声明 `*.bat text eol=crlf`。

## 项目信息

- **类型**：项目 / 个人工具
- **源码**：[GitHub](https://github.com/star-nebula/JobForge-workbench)
- **开发方式**：全程 AI 编程工具辅助，遵循 AI Engineering Loop
- **技术栈**：Python / FastAPI / SQLite / Windows UI 自动化 / Chrome CDP / OpenAI 兼容 LLM
- **平台**：Windows 10 / 11，Python 3.10+
- **演示**：demo 视频 2:48，含看板、匹配分析、悬浮进度窗等界面录屏（详见源码仓 docs/screenshots）