# 🪐 星球吞噬 · Planet Eater

> 于星海之中，点亮自己。

一款基于 HTML5 Canvas 的星球吞噬进化游戏。在 4000×4000 的宇宙中，你从一颗微小星尘起步，吞噬、进化、成长，最终点燃为恒星。支持单人探索与 WebRTC 点对点联机对战。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange)](https://developer.mozilla.org/zh-CN/docs/Web/API/Canvas_API)
[![WebRTC](https://img.shields.io/badge/WebRTC-P2P-blue)](https://webrtc.org/)

---

## ✨ 在线体验

**无需安装，打开即玩**

```
直接打开 index.html 即可开始游戏
```

> 建议使用现代浏览器（Chrome / Edge / Safari），并开启声音以获得最佳体验。

---

## 🎮 玩法介绍

### 单人模式
- **弹射移动**：按住屏幕/鼠标向后拖动，松手朝反方向弹射
- **吞噬成长**：撞上比你小的星球即可吞噬，质量增长
- **连击加成**：短时间内连续吞噬触发连击，得分节节攀升
- **进化链**：星尘 → 陨石 → 小行星 → 岩质行星 → 气态巨星 → **恒星**
- **红色警戒**：比你大的星球环绕红色虚线光环，撞上即被吞噬
- **猎手星球**：暗红色 AI 会主动追捕你，数量随阶段提升

### 联机对战
- **WebRTC 点对点直连**，无需服务器
- 房主创建房间 → 生成邀请码 → 好友粘贴回应码 → 直连开战
- **谁先成为恒星谁赢**，被吞噬即败北
- 顶部实时显示对手进化阶段

---

## 🖼 游戏截图

> 截图占位，欢迎补充！

| 主菜单 | 游戏画面 | 联机面板 |
|:---:|:---:|:---:|
| ![menu](docs/screenshot-menu.png) | ![game](docs/screenshot-game.png) | ![net](docs/screenshot-net.png) |

---

## 🚀 快速开始

### 本地运行

```bash
# 克隆仓库
git clone https://github.com/yourname/planet-eater.git
cd planet-eater

# 直接用浏览器打开
open app/index.html        # macOS
start app/index.html       # Windows
xdg-open app/index.html    # Linux
```

### 本地服务器（推荐用于联机测试）

```bash
# Python 3
cd app && python -m http.server 8080

# Node.js
npx serve app

# 然后访问 http://localhost:8080
```

> 联机功能需要 HTTPS 或 localhost 环境才能正常使用 WebRTC。

---

## 🌐 联机教程

### 创建房间（房主）
1. 点击「联机对战」
2. 输入你的星名，点击「创建房间」
3. 将生成的**邀请码**发送给好友
4. 收到好友的**回应码**后粘贴到下方输入框
5. 点击「开始连接」，等待好友进入

### 加入房间（来客）
1. 点击「联机对战」
2. 输入你的星名，点击「加入房间」
3. 粘贴房主发来的**邀请码**
4. 点击「生成回应码」，将回应码发回给房主
5. 等待房主确认连接

> 💡 邀请码和回应码通过 base64 编码，可直接复制粘贴到微信/QQ 发送。

---

## 🛠 技术栈

| 技术 | 说明 |
|------|------|
| HTML5 Canvas 2D | 游戏渲染引擎 |
| Web Audio API | 实时合成音效（无外部音频文件） |
| WebRTC DataChannel | 点对点联机通信 |
| Pointer Events | 统一鼠标/触屏输入 |
| CSS3 | UI 界面与动画 |

**零外部依赖**，单文件 `index.html`（约 80KB）即可完整运行。

---

## 📁 项目结构

```
planet-eater/
├── app/
│   └── index.html          # 完整游戏（单文件）
├── docs/
│   └── screenshot-*.png      # 游戏截图（待补充）
├── README.md               # 本文件
└── LICENSE                 # MIT 许可证
```

---

## 🎯 核心特性

- [x] **大地图探索** — 4000×4000 宇宙，镜头跟随，小地图导航
- [x] **N 体引力模拟** — 所有星球互相吸引、合并
- [x] **智能人机** — 9 个有名字的 AI，具备逃跑/追捕/觅食状态机
- [x] **道具系统** — 加速、护盾、磁力、双倍得分
- [x] **WebRTC 联机** — 点对点直连，无需服务器
- [x] **进化系统** — 6 个阶段，最终点燃为恒星
- [x] **新手引导** — 4 页动画演示引导
- [x] **双端适配** — 支持 PC 鼠标拖拽与手机触屏操作
- [x] **本地存储** — 最佳纪录持久化

---

## 🎨 音效说明

游戏内所有音效均由 **Web Audio API** 实时合成：
- 弹射呼啸（噪声滤波）
- 吞噬音阶（正弦波，随连击升调）
- 进化提示（双音和弦）
- 死亡爆炸（低频噪声 + 衰减正弦）
- 胜利琶音（五音阶上升）

无需加载任何外部音频文件。

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

### 开发建议

```bash
# 本地开发时建议开启热重载
npx browser-sync app --files "app/*"
```

### 代码风格
- 使用 2 空格缩进
- 变量命名采用 camelCase
- 游戏常量使用全大写 + 下划线

---

## 📜 开源协议

[MIT License](LICENSE)

```
Copyright (c) 2026 Planet Eater Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🙏 致谢

- 灵感来源于 [Agar.io](https://agar.io/) 与 [球球大作战](https://www.battleofballs.com/)
- WebRTC 信令方案参考自开源社区实践
- 星空渲染算法参考自经典视差滚动技术

---

> 🌟 如果这个项目对你有帮助，请点个 Star 支持一下！
