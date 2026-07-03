# REND // 考研战术日历

> **ReEnd-Components 设计风格**的考研全流程战术管理系统 — 将倒计时焦虑转化为可执行的时间表与任务流

![Version](https://img.shields.io/badge/version-3.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![HTML5](https://img.shields.io/badge/HTML5-单文件-orange.svg)
![Design](https://img.shields.io/badge/design-ReEnd--Components-darkviolet.svg)

## 📸 预览

![考研战术日历截图](./preview.png)

> **设计灵感**: [VBeatDead/ReEnd-Components](https://github.com/VBeatDead/ReEnd-Components)
>
> 战术 HUD 界面 · 琥珀黄主色调 · 扫描线背景 · 军事化信息密度

---

## 🎯 项目简介

**考研战术日历** 是一款专为考研学生设计的**全流程时间管理系统的单页面应用**。采用 ReEnd-Components 的赛博军事 HUD 设计风格，将抽象的倒计时焦虑转化为：

- ✅ **可执行的每日时间表**（TACTICAL SCHEDULE）
- ✅ **可视化的科目进度雷达**（RADAR CHART）
- ✅ **连续打卡激励机制**（STREAK）
- ✅ **任务优先级管理体系**（P0-P3）
- ✅ **每周复习热力图**（HEATMAP）

### 核心设计理念

```
焦虑(倒计时) → 转化为 → 行动(时间表 + 任务)
抽象(复习进度) → 转化为 → 可视(雷达图 + 热力图)
延迟(意志力) → 转化为 → 习惯(打卡 + 模板)
```

---

## ✨ 功能特性

### 📅 核心功能

| 功能模块 | 描述 | 状态 |
|---------|------|------|
| **DISTANCE TO D-DAY** | 精确到天的倒计时 + 阶段进度条 | ✅ 完成 |
| **TACTICAL SCHEDULE** | 可拖拽的每日时间表（6:00-23:00） | ✅ 完成 |
| **RADAR CHART** | 4科目进度可视化（可编辑弹窗） | ✅ 完成 |
| **TODAY DIRECTIVES** | 任务管理（P0-P3优先级 + 筛选） | ✅ 完成 |
| **STREAK** | 连续打卡计数 + 火焰动画 | ✅ 完成 |
| **HEATMAP** | 每周复习时间热力图 | ✅ 完成 |
| **TODAY FOCUS** | 今日聚焦视图（快捷键 `F`） | ✅ 完成 |
| **WEEKLY VIEW** | 每周时间分配饼图 | ✅ 完成 |
| **TEMPLATES** | 快速添加常用任务模板 | ✅ 完成 |
| **EXPORT / IMPORT** | 数据备份与恢复（JSON） | ✅ 完成 |
| **NOTIFY** | 关键节点浏览器通知 | ✅ 完成 |
| **FULLSCREEN** | 全屏专注模式（快捷键 `X`） | ✅ 完成 |

### 🎨 设计特性

- **ReEnd-Components 风格**：琥珀黄主色 + 深灰背景 + 扫描线动画
- **角括号装饰**：所有面板采用黄色角落边框（战术感）
- **等宽字体**：Orbitron + Share Tech Mono + Noto Sans SC
- **响应式布局**：左（300px）+ 中（弹性）+ 右（320px）三栏
- **移动端适配**：`@media(max-width:1100px)` 自动切换单栏

---

## 🚀 快速开始

### 方式一：直接打开（推荐）

1. 下载 `kaoyan-calendar.html`
2. 用浏览器打开（Chrome/Edge/Firefox）
3. 开始使用！

> **无需服务器、无需安装、无需网络**（字体从 Google Fonts CDN 加载，首次需联网）

### 方式二：本地部署

```bash
# 克隆仓库
git clone https://github.com/FahuWWWWWWW/REND-KAOYAN-TACTICAL-CALENDAR.git

# 进入目录
cd REND-KAOYAN-TACTICAL-CALENDAR

# 用浏览器打开
open kaoyan-calendar.html   # macOS
start kaoyan-calendar.html  # Windows
xdg-open kaoyan-calendar.html  # Linux
```

---

## 📖 使用指南

### 1. 设置考试科目

项目默认配置（可根据实际需要修改）：

```javascript
// 在 kaoyan-calendar.html 第 1415 行附近
const SUBJECTS = [
  { name:'政治', code:'101',          progress:25 },
  { name:'英语一', code:'201',        progress:48 },
  { name:'数学一', code:'301',        progress:55 },
  { name:'信号与系统', code:'858',    progress:40 },
];
```

**修改方式**：
1. 打开 `kaoyan-calendar.html`
2. 搜索 `SUBJECTS`
3. 修改科目名称和初始进度
4. 刷新页面（或清除 localStorage 后刷新）

### 2. 设置考试日期

```javascript
// 在 kaoyan-calendar.html 第 1413 行附近
const EXAM_DATE = new Date(2026, 11, 19); // 月份0基 → 12月19日
const EXAM_DATE2 = new Date(2026, 11, 20); // 第二天（备用）
```

### 3. 添加每日任务

- 在 **TODAY DIRECTIVES** 输入框中输入任务
- 选择科目和优先级（P0=紧急重要，P3=不紧急不重要）
- 按 `Enter` 或点击 `+` 按钮

### 4. 制定时间表

- 在 **TACTICAL SCHEDULE** 中点击时间槽
- 选择科目和任务类型
- 拖拽调整时间块（支持拖拽排序）

### 5. 查看进度

- **RADAR CHART**：点击科目名称可修改进度
- **HEATMAP**：自动记录每日完成任务数
- **STREAK**：连续完成任务的天数

### 6. 快捷键

| 快捷键 | 功能 |
|-------|------|
| `F` | 切换今日聚焦视图 |
| `X` | 切换全屏模式 |
| `?` | 显示快捷键帮助 |
| `Esc` | 关闭弹窗/退出全屏 |

---

## 🛠️ 技术架构

### 技术栈

- **纯前端**：HTML5 + CSS3 + Vanilla JavaScript（单文件，零依赖）
- **存储**：localStorage（自动保存）
- **字体**：Google Fonts CDN（Orbitron, Share Tech Mono, Noto Sans SC）
- **图标**：纯 CSS（无图标库）

### 文件结构

```
REND-KAOYAN-TACTICAL-CALENDAR/
├── kaoyan-calendar.html    # 主文件（单文件应用，~3000行）
├── README.md               # 项目说明（本文件）
└── preview.png             # 预览图（可选）
```

### 核心代码模块

```javascript
// 1. 数据层
const store = {
  tasks: [],          // 任务列表
  schedule: [],       // 时间表
  subjects: [],       // 科目进度
  streak: 0,         // 连续打卡
  // ...
};

// 2. 渲染层
function renderCalendar() { /* 月历 */ }
function renderSchedule() { /* 时间表 */ }
function renderRadar()    { /* 雷达图 */ }
function renderTasks()    { /* 任务列表 */ }

// 3. 交互层
function addTask()        { /* 添加任务 */ }
function openRadarPopover(){ /* 编辑科目进度 */ }
function save()           { /* 自动保存到 localStorage */ }
```

---

## 🎨 设计系统

### 色彩规范

| 角色 | 色值 | 用途 |
|------|------|------|
| **EF-YELLOW** | `#FFB347` (HSL 48 100% 58%) | 主色调、强调、倒计时 |
| **EF-BLUE** | `#4A9FE0` (HSL 201 66% 58%) | 链接、信息 |
| **EF-RED** | `#FF6B6B` (HSL 355 100% 64%) | 警告、删除 |
| **EF-GREEN** | `#52C47A` (HSL 145 67% 51%) | 成功、完成 |
| **BG** | `#0A0A0A` (HSL 0 0% 4%) | 背景 |

### 字体规范

| 用途 | 字体 |
|------|------|
| 标题、数字 | Orbitron（800-900 weight） |
| 等宽文字 | Share Tech Mono |
| 中文正文 | Noto Sans SC（300-700 weight） |

### 动画规范

| 动画 | 时长 | 缓动 |
|------|------|------|
| 扫描线 | 8s | linear（循环） |
| 面板悬停 | 150ms | ease |
| 弹窗出现 | 300ms | ease |
| 火焰动画 | 0.4s | steps(2) |

---

## 📊 功能详解

### DISTANCE TO D-DAY（倒计时）

- 显示距离考试还有 **多少天**
- 自动计算阶段进度（基础期 → 强化期 → 冲刺期 → D-7）
- 阶段进度条 + 当前阶段说明

### TACTICAL SCHEDULE（战术时间表）

- **时间范围**：6:00 - 23:00（17个时间槽）
- **支持拖拽**：调整时间块位置
- **科目配色**：每个科目对应一种颜色
- **当前高亮**：自动高亮当前时间槽

### RADAR CHART（雷达图）

- **4科目进度**：政治、英语一、数学一、信号与系统
- **可点击编辑**：点击科目名称弹出编辑框
- **综合进度 AVG**：自动计算4科平均分
- **SVG 渲染**：纯手写 SVG，无图表库

### TODAY DIRECTIVES（今日指令）

- **优先级**：P0（紧急重要）→ P3（不紧急不重要）
- **科目筛选**：按科目过滤任务
- **状态切换**：待办 ↔ 完成
- **删除**：右键删除任务

### STREAK（连续打卡）

- 自动记录连续完成任务的天数
- 火焰动画效果
- 激励文案（"保持节奏！"）

### HEATMAP（热力图）

- 每周复习时间分布
- 颜色深浅表示复习强度
- 鼠标悬停显示具体时间

---

## 🔧 自定义配置

### 修改考试日期

```javascript
// 找到这一行（约 1413 行）
const EXAM_DATE = new Date(2026, 11, 19); // 2026年12月19日

// 修改为你的考试日期（注意：月份从0开始！）
const EXAM_DATE = new Date(2027, 11, 20); // 2027年12月20日
```

### 修改科目

```javascript
// 找到 SUBJECTS 数组（约 1415 行）
const SUBJECTS = [
  { name:'政治', code:'101',          progress:25 },
  { name:'英语一', code:'201',        progress:48 },
  { name:'数学一', code:'301',        progress:55 },
  { name:'信号与系统', code:'858',    progress:40 },
];

// 修改为你的科目
const SUBJECTS = [
  { name:'政治', code:'101',     progress:30 },
  { name:'英语二', code:'204',   progress:50 },
  { name:'数学二', code:'302',   progress:60 },
  { name:'专业课', code:'xxx',   progress:40 },
];
```

### 修改配色

```css
/* 找到 :root 变量定义（约 19 行） */
:root{
  --ef-yellow:  48 100% 58%;  /* 主色调 */
  --ef-blue:    201 66% 58%;   /* 链接色 */
  /* 修改这些值即可改变整体配色 */
}
```

---

## 💾 数据管理

### 自动保存

所有数据自动保存到浏览器的 `localStorage`：

```javascript
// 保存键值
localStorage.setItem('kaoyan_store', JSON.stringify(store));
```

### 手动备份

1. 点击顶栏 **↧ EXPORT** 按钮
2. 下载 `kaoyan-backup-YYYYMMDD.json`
3. 安全保存该文件

### 恢复备份

1. 点击顶栏 **↥ IMPORT** 按钮
2. 选择之前下载的 JSON 备份文件
3. 数据自动恢复

### 清除数据

```javascript
// 在浏览器控制台执行
localStorage.removeItem('kaoyan_store');
location.reload();
```

---

## 🐛 常见问题

### Q1: 倒计时显示不正确？

**A**: 检查 `EXAM_DATE` 是否正确，注意 JavaScript 的 `Date` 月份从 **0** 开始（0=1月，11=12月）。

### Q2: 修改了科目但没生效？

**A**: 科目配置只在首次加载时初始化。已保存的数据会覆盖默认配置。解决方法：

```javascript
// 在浏览器控制台执行
localStorage.removeItem('kaoyan_store');
location.reload();
```

### Q3: 字体加载慢？

**A**: 项目使用 Google Fonts CDN，首次加载需要联网。可以：
1. 等待字体加载完成
2. 或下载字体到本地并修改 `@font-face`

### Q4: 移动端显示不正常？

**A**: 项目主要针对桌面端设计。移动端会切换为单栏布局，但部分功能（如时间表拖拽）可能体验不佳。建议在平板或电脑上使用。

### Q5: 如何分享给同学？

**A**: 直接发送 `kaoyan-calendar.html` 文件即可。注意：
- 数据保存在各自浏览器的 localStorage 中
- 不包含任何网络通信
- 可以安全分享

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

### 开发流程

```bash
# 1. Fork 本仓库
# 2. 创建功能分支
git checkout -b feature/AmazingFeature

# 3. 提交更改
git commit -m 'Add some AmazingFeature'

# 4. 推送到分支
git push origin feature/AmazingFeature

# 5. 提交 Pull Request
```

### 代码规范

- **HTML**: 使用 2 空格缩进
- **CSS**: 使用紧凑格式（单行多个属性）
- **JavaScript**: 使用 2 空格缩进
- **注释**: 中文注释，说明复杂逻辑

---

## 📄 许可证

本项目采用 **MIT 许可证** - 查看 [LICENSE](LICENSE) 文件了解详情。

---

## 🙏 致谢

- **设计灵感**: [VBeatDead/ReEnd-Components](https://github.com/VBeatDead/ReEnd-Components)
- **字体**: Google Fonts (Orbitron, Share Tech Mono, Noto Sans SC)
- **图标**: 纯 CSS 实现（无外部图标库）

---

## 📮 联系方式

- **GitHub Issues**: [提交问题](https://github.com/FahuWWWWWWW/REND-KAOYAN-TACTICAL-CALENDAR/issues)
- **邮箱**: [请替换为你的邮箱]

---

## 🔖 版本历史

### v3.0.0 (2026-07-03)

- ✅ 重构倒计时显示为 "168 DAYS" 简洁格式
- ✅ 修复倒计时 168 vs 169 不一致 bug（统一使用 `Math.floor`）
- ✅ 科目修正（英语二→英语一，数学二→数学一）
- ✅ 新增全屏切换功能（按钮 + 快捷键 `X`）
- ✅ 雷达图紧凑化（viewBox 220×180，R=58）
- ✅ 启用 AVG 综合进度条
- ✅ FOCUS 区倒计时始终精确到秒

### v2.0.0 (2026-07-02)

- ✅ 添加 TACTICAL SCHEDULE 拖拽功能
- ✅ 添加 TODAY FOCUS 聚焦视图
- ✅ 添加 WEEKLY VIEW 每周视图
- ✅ 添加 EXPORT / IMPORT 数据备份

### v1.0.0 (2026-07-01)

- ✅ 初始版本发布
- ✅ 基础倒计时 + 日历 + 任务管理

---

<div align="center">

**🎯 祝你考研顺利，一战成硕！ 🎯**

Made with ❤️ by [FahuWWWWWWW](https://github.com/FahuWWWWWWW)

</div>
