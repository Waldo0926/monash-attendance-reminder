# Monash Attendance Helper

[![类型](https://img.shields.io/badge/%E7%B1%BB%E5%9E%8B-Chrome_%E6%89%A9%E5%B1%95-2563eb?style=for-the-badge)](#)
[![技术](https://img.shields.io/badge/%E6%8A%80%E6%9C%AF-JavaScript-7c3aed?style=for-the-badge)](#)
[![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows_%7C_macOS_%7C_Linux-16a34a?style=for-the-badge)](#功能)
[![许可证](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-%E4%BF%9D%E7%95%99%E6%89%80%E6%9C%89%E6%9D%83%E5%88%A9-dc2626?style=for-the-badge)](#免责声明与许可)
[![文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-docs.sxwen.com-1e5eff?style=for-the-badge)](https://docs.sxwen.com/zh-cn/attendance/)
[![Chrome 应用商店](https://img.shields.io/badge/Chrome_%E5%BA%94%E7%94%A8%E5%95%86%E5%BA%97-%E6%B7%BB%E5%8A%A0%E8%87%B3_Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/monash-attendance-helper/mnbkcmgkjmfngcifndchaidndhdfafcd?hl=zh-CN)

[English](README.md) | **简体中文**

> 当前扩展版本：**v1.3.52**。完整更新日志见 [CHANGELOG.zh-CN.md](CHANGELOG.zh-CN.md)，图文安装教程见 [docs.sxwen.com/zh-cn/attendance](https://docs.sxwen.com/zh-cn/attendance/)。

一个注重隐私的 Chrome 扩展，帮助 Monash 学生自动发现近期考勤活动，从 Gmail、Ed Discussion 和 Moodle 中寻找对应签到码并在同一页面核对，只在学生主动勾选出勤声明后才提交。默认模式**无需手动录入课表**。

> **重要：** 本项目不是无人值守的自动签到工具，只负责整理与核对考勤信息；正式提交前，学生必须确认自己真实参加了该课程。

## 功能

- **跨平台浏览器支持：** 基于标准 Chrome/Chromium 扩展 API 运行于 **Windows、macOS 与 Linux**（商店安装或本地加载），没有任何 macOS 专属运行时依赖。
- **自动课程发现：** 读取当前 Chrome Profile 已登录的 Monash Attendance 近期活动（覆盖过去一周至本周日），并将同日多节已完成课程按班次分别保留。
- **多来源查码与解析：** 按 **Gmail → Ed Discussion → Moodle** 顺序检索，支持直读文本表格、内置本地 OCR 识别图片签到表，以及在内存中解压 `.docx` 附件并识别其中表格截图（不落盘、不弹下载框）。
- **兼容期中假的周次定位：** 从 Moodle 版块标题读取每周真实开始日期，而非硬数日历周。
- **后台核对与可靠反馈：** 区分「本周 / 上周」，锁定「未开始」课程，对 OCR 分歧候选降级标红提示；扫描与最终 DOM 核对在后台一次消息中完成，并在确认页持久化展示调试日志。
- **系统时区提醒与备用课表：** 按电脑当前系统时区定时提醒，同时保留手动课表作为自动发现失效时的备用。

## 工作流程

确保 Monash Attendance、Gmail、Monash Moodle 和 Ed Discussion（如课程使用）登录在**同一个 Chrome Profile** 中：

```text
Monash Attendance（发现近期课程 + 读取已完成状态）
  ↓
Gmail ──► Ed Discussion ──► Moodle（查码 + 内存解压 .docx / 本地 OCR）
  ↓
按课程 / 活动 / 班号 / 日期 / 时间匹配 + 最终实时 DOM 状态核对
  ↓
确认页面（仅开放未完成且已开课记录供学生核对提交）
```

### Moodle 回退查找

当 Gmail 与 Ed 未找到签到码时，扩展会从 `My units` 进入对应课程的近期 Week 版块与 Attendance 活动继续排查，覆盖仅在 Moodle 内发布签到码的课程。

### 状态说明

- **已签到：** Attendance 已显示完成，禁止再次提交。
- **未开始：** 尚未到达上课时间；即使提前找到了签到码也仅作展示，勾选框保持禁用。
- **高可信：** 匹配明确，等待核对后提交。
- **请核对：** 存在多个候选或 OCR 读法分歧，需要学生亲自确认。
- **未找到：** 「本周」通常表示老师尚未发布；「上周」仍未找到则建议手动检查原文是否漏签。

## Chrome 安装方法（Windows / macOS / Linux）

带截图的完整教程见 [docs.sxwen.com/zh-cn/attendance](https://docs.sxwen.com/zh-cn/attendance/)。

### 从 Chrome 应用商店安装（推荐）

1. 打开 [Chrome 应用商店页面](https://chromewebstore.google.com/detail/monash-attendance-helper/mnbkcmgkjmfngcifndchaidndhdfafcd?hl=zh-CN) 点击 **添加至 Chrome**（后续可自动更新）。
2. 固定扩展图标并打开 **选项**，确认 Gmail、Moodle、Ed 与 Attendance 已登录同一 Profile。
3. 保持自动发现开启，填好本学期 **Week 1 星期一** 日期与提醒时间，点击 **保存后立即测试** 运行一次完整后台扫描与核对。

### 用 zip 手动加载

适合在商店过审前体验最新构建（注意不要在同一 Profile 同时保留商店版和本地版，以免重复提醒）：

1. 下载 [monash-attendance-helper.zip](https://docs.sxwen.com/downloads/monash-attendance-helper.zip) 并解压（或下载/克隆本仓库）。
2. 打开 `chrome://extensions`，打开右上角 **开发者模式**，点击 **加载已解压的扩展程序**：如果下载的是预打包的 zip，直接选择解压后的文件夹即可（根目录即为 `manifest.json`）；如果是克隆或下载本仓库源码，则选择其中的 **`extension`** 子文件夹。
3. 后续更新后，在 `chrome://extensions` 点击重新加载，确保版本号与 `manifest.json` 一致。

## 日常使用与学期记录导出

![扩展弹窗显示本周已找到签到码数量及常用按钮](docs/screenshots/popup.png)

1. 点击扩展图标查看本周进度（例如 `4/5`），点击 **立即查码**（或直接点击系统提醒通知）即可打开确认页。

![确认页面列出课程、签到码、状态标签与出勤声明勾选框](docs/screenshots/confirm-page.png)

2. 仅勾选你实际参加的课程，勾选底部出勤声明并点击 **确认并提交所选记录**。扩展提交后会自动重开当天 Attendance 页面核对是否真正签上，并逐课展示成功或失败原因。

![设置页面突出显示 Week 1 星期一日期与导出本学期历史记录按钮](docs/screenshots/export-history.png)

3. 由于 Attendance 通常只允许补填约一周内的课，设置页的 **导出本学期历史记录** 会从 Week 1 起到今天完整补扫一遍（优先复用缓存）并导出 CSV 表格，方便留底或联系任课老师人工补签。

## 手动课表备用模式与 Web 配置器

自动发现失效时可切回手动课表（支持课程代码、Moodle/Ed 链接、可选 Ed 分类、班次与上课时间，`examples/` 仅作格式示例）。`site/` 目录下的图形化 Web 配置器可生成 `attendance-helper-config.json` 供设置页直接导入。

## 隐私、安全与限制

- **纯本地运行、零数据上传：** 密码、Cookie、邮件正文、课程页面和个人课表均只留在本地浏览器存储；Tesseract OCR Worker、WASM 核心与英文模型全部打包在扩展内（`extension/vendor/`），除 Monash 平台、Gmail 与 Moodle 签名文件域名 `d25zr1xy094zys.cloudfront.net` 外不联系任何第三方服务器。详见[隐私政策](PRIVACY.md)。
- **必须人工确认：** 签到码不能证明本人真实到课，因此已完成与未开始记录绝不放行，缺失码绝不猜测，且必须勾选出勤声明才可提交。
- **主要限制：** 每个 Chrome Profile 需独立配置；仅支持读取 `.docx` 附件（不支持 PDF）；多次 OCR 读法不一致时（如 `W47VD / W4ZVD`）会降为「请核对」；从 v1.3.48 之前升级需在 `chrome://extensions` 重新加载以授予 CloudFront 权限；扫描截止到本周日，不提前读取下一周；上游网页改版可能导致选择器失效。

## 开发与测试

```sh
node --test tests/*.test.mjs
cd site && npm ci && npm test && npm run lint
```

回归测试覆盖 Gmail 多账号发现、严格班次匹配、本地 OCR 离线打包扫描、Moodle 回退、同日多条已完成记录去重、最终 DOM 核对、防重复提交、`executeScript` 超时控制、本周/上周标签及未开始拦截。

### 项目结构

```text
extension/   Chrome 扩展源码、manifest 与打包好的本地 OCR 资源
site/        图形化 Web 配置器（含单测与 lint）
examples/    示例配置（仅作演示）
scripts/     打包与远程代码扫描脚本（build-store-zip.sh）
tests/       自动化解析与回归测试
```

## 免责声明与许可

学生个人开发的辅助工具，**非 Monash University 官方产品**。请遵守 Monash 出勤、学术诚信与 IT 政策，仅在你真实参加了相应课程时提交记录。

Copyright © 2026 Waldo. All rights reserved. Monash 同学可按原样自用或分享安装，禁止在修改后重新分发，也禁止 fork 后移除人工确认步骤以改造成无人值守自动签到工具。使用风险由使用者自行承担。
