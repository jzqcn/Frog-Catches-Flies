# 🐸 HTML5 青蛙吃苍蝇小游戏 | Frog Catches Flies

> 🇨🇳 **中文说明**  |  🇺🇸 **English Version below**

---

## 📖 简介 | Introduction

纯 HTML5 + CSS3 + JavaScript 实现的**青蛙吃苍蝇小游戏**，无需任何框架或构建工具，浏览器直接打开即可游玩。玩家控制青蛙射出舌头捕食苍蝇，在 30 秒内尽可能多地得分！

A **Frog Catches Flies game** built with pure HTML5 + CSS3 + JavaScript — no frameworks or build tools required. Just open in a browser and play! Control the frog to shoot its tongue and catch flies, scoring as many points as possible in 30 seconds!

---

## ✨ 游戏特色 | Features

| 功能 | 说明 |
|------|------|
| 🎯 **舌头射击** | 鼠标/触摸控制方向，点击射出舌头捕食苍蝇 |
| 👀 **眼球追踪** | 青蛙眼睛实时跟随鼠标/触摸位置移动 |
| ⏱️ **30秒倒计时** | 限时挑战，争分夺秒 |
| 🏆 **最高分记录** | 本地存储 Top 10 排行榜（localStorage） |
| 🌗 **昼夜主题** | 支持白天/黑夜两种视觉主题切换 |
| 🎵 **背景音乐** | 可开关的背景音效 |
| 📱 **移动端适配** | 支持触摸操作，响应式布局 |

---

## 🚀 使用方法 | How to Use

1. 📂 直接用浏览器打开 `index.html` 即可开始游戏
2. 🖱️ 移动鼠标控制青蛙视线方向，**点击**射出舌头捕食苍蝇
3. 📱 移动端直接**触摸屏幕**即可操作

1. 📂 Open `index.html` in any modern browser to start the game
2. 🖱️ Move the mouse to aim, **click** to shoot the tongue and catch flies
3. 📱 On mobile, simply **tap the screen** to play

---

## 📁 项目结构 | Project Structure

```
├── index.html            # 主页面（含 CSS 样式与游戏 DOM 结构）
├── js/
│   ├── index.js          # 游戏核心逻辑
│   └── prefixfree.min.js # CSS 前缀自动补全库
├── zzsc.mp3              # 背景音乐
└── README.md             # 项目说明
```

---

## 🎮 玩法说明 | Gameplay

- 游戏开始后，苍蝇会随机出现在屏幕上方飞行
- 移动鼠标（或触摸屏幕），青蛙的眼睛会跟随移动
- 点击屏幕，青蛙会朝点击方向射出舌头
- 舌头命中苍蝇即可得分，30 秒内尽可能多捕食！

- After the game starts, flies randomly appear and fly across the screen
- Move the mouse (or touch the screen), the frog's eyes will follow
- Click/tap the screen, the frog shoots its tongue toward that direction
- Hit a fly to score! Catch as many as you can in 30 seconds!

---

## 🔧 技术栈 | Tech Stack

- **HTML5** — 游戏页面结构
- **CSS3** — 动画、主题切换、响应式布局
- **Vanilla JavaScript** — 游戏逻辑、DOM 操作、localStorage 存储
- **无任何框架依赖** — 纯原生实现