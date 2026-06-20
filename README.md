# From Zero to CoreS3 / 从零到 CoreS3

This repository is a personal learning log and project archive for my journey from a complete beginner to building practical CoreS3 projects.
这个仓库记录了我从编程小白到能独立做 CoreS3 项目的学习和开发过程。

I started with almost no embedded-development background. I first learned how to make CoreS3 do the simplest things, then gradually moved into Arduino, then ESP-IDF, and finally began exploring more stable voice and hardware workflows.
一开始我几乎没有嵌入式开发基础。我先学会让 CoreS3 做最简单的事，然后逐步进入 Arduino，再进入 ESP-IDF，最后开始探索更稳定的语音和硬件流程。

The goal of this repository is not only to preserve code, but also to preserve the path behind the code:
这个仓库不仅是保存代码，更是保存代码背后的成长路径：

- what I tried / 我尝试了什么
- what worked / 什么方法有效
- what failed / 什么地方失败了
- what I learned / 我学到了什么
- what I will build next / 我下一步要做什么

## Why this repository exists / 为什么要做这个仓库

CoreS3 was my starting point for learning embedded development in a hands-on way.
CoreS3 是我开始动手学习嵌入式开发的起点。

At first, I only wanted to make the device react, display, and control simple hardware. Later, I realized that each stage of development had its own value.
一开始我只想让设备能响应、能显示、能控制简单硬件。后来我发现，每一个阶段都有自己的价值。

- UIFlow2 helped me understand the device and get immediate feedback / UIFlow2 让我快速理解设备并看到结果
- Arduino helped me move closer to real firmware development / Arduino 让我更接近真正的固件开发
- ESP-IDF helped me understand lower-level, more stable hardware control / ESP-IDF 让我理解更底层、更稳定的硬件控制
- voice and wake-word experiments helped me connect hardware with a practical usage scenario / 语音和唤醒词实验让我把硬件和真实使用场景连起来

## What is included / 包含什么

The repository will gradually collect:
这个仓库会逐步收录：

- project notes / 项目笔记
- development stages / 开发阶段记录
- code snapshots / 代码快照
- voice control experiments / 语音控制实验
- wake-word experiments / 唤醒词实验
- hardware test records / 硬件测试记录
- future design decisions / 未来设计决策

## Current learning path / 当前学习路线

My current path can be summarized like this:
我现在的路线可以概括为：

1. UIFlow2 for entry-level learning and quick validation / 用 UIFlow2 入门并快速验证
2. Arduino for practical embedded development / 用 Arduino 做实际嵌入式开发
3. ESP-IDF for lower-level control and stability / 用 ESP-IDF 做更底层、更稳定的控制
4. Voice pipeline experiments for real-world usage / 用语音流程实验连接真实场景
5. Future expansion into more complete device workflows / 后续扩展成更完整的设备流程

## Repository structure / 仓库结构

This repository is intentionally simple for now.
这个仓库目前保持尽量简单。

Planned structure:
建议的结构：

```text
from-zero-to-cores3/
  README.md
  article.md
```

## Writing style / 写作风格

When I add new notes, I want them to be:
后面新增笔记时，我希望它们做到：

- short and clear / 简短清楚
- honest about failures / 真实记录失败
- specific about what changed / 明确写出改动
- focused on reproducible steps / 便于复现
- written in a way that I can understand later / 以后自己也能看懂

## Status / 当前状态

This repository is still being organized.
这个仓库还在整理中。

The next steps are:
下一步是：

- collect the existing stage records / 整理现有阶段记录
- keep the repository clean / 保持仓库简洁
- add summaries as the project grows / 随着项目推进继续补充总结
