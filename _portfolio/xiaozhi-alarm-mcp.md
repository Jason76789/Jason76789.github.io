---
title: "小智AI闹钟"
excerpt: "高精度硬件定时闹钟系统，集成多外设硬件抽象层、本地音效与语音交互逻辑。"
collection: portfolio
permalink: /portfolio/xiaozhi-alarm-mcp/
---

[GitHub Repository](https://github.com/Jason76789/xiaozhi-alarm-mcp)

**时间：** 2026.1 - 2026.2  
**定位：** 高精度硬件定时 AI 闹钟系统  
**技术栈：** MCP, ESP32, hardware timer, OLED/LCD, audio codec, camera, LED strip

小智AI闹钟围绕硬件定时、外设抽象和语音交互可靠性展开。我重点处理了闹钟触发、本地响铃、多外设适配和系统休眠等核心问题，让设备在真实硬件环境中稳定执行定时任务。

## Highlights

- 构建硬件抽象层，适配 OLED/LCD、音频编解码器、摄像头、LED 灯条等多类外设。
- 基于硬件定时器实现高精度闹钟触发，集成 K10AudioCodec 实现本地音效响铃功能。
- 修复语音回答后无法自动聆听与系统误休眠导致闹钟失效等核心逻辑缺陷。

## Why It Matters

这个项目体现了我在嵌入式系统中处理可靠性问题的能力：不只是让功能跑起来，还要让它在定时、休眠、音频和语音状态切换中保持稳定。
