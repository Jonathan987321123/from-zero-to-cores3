# From Zero to M5Stack CoreS3 / 从零到 M5Stack CoreS3

If you look at the final result first, this may look like a simple project story.
如果先看结果，这似乎只是一个普通的项目故事。

But for me, it started with confusion, tiny wins, repeated failures, and the decision to keep going.
但对我来说，它开始于迷茫、一次次很小的成功、反复的失败，以及继续往前走的决定。

This is the story of how a beginner moved step by step from UIFlow2 to Arduino, then to ESP-IDF, and slowly turned a small device into a real learning path.
这是一个小白一步一步从 UIFlow2 走到 Arduino，再走到 ESP-IDF，慢慢把一个小设备变成真实学习路径的故事。

## English

I did not start as someone who could program.

When I first picked up the M5Stack CoreS3, I did not have a clear plan, a strong technical background, or a complete understanding of embedded development on the ESP32-S3 platform. I only had one simple idea: I wanted this device to do something useful.

At the beginning, I treated CoreS3 as a learning tool. I tried to make it react, display information, receive input, and control hardware step by step. Every small success mattered.

A screen that could show text, a button that could trigger an action, an infrared command that actually worked, or a voice recording that could be processed correctly all felt like major progress.

My first stage was UIFlow2.

UIFlow2 was important because it gave me the fastest path from zero to something visible. I could see results quickly, and that made the learning process easier. I used it to understand the device itself: the screen, buttons, power, ports, infrared modules, and the logic of simple events on M5Stack CoreS3.

At that stage, I was not trying to build a perfect system. I was trying to understand how the device worked at all.

As I kept going, I realized that UIFlow2 was useful, but not enough for everything I wanted to build.

Some problems needed more control. Some hardware behaviors needed more stability. Some ideas were easier to express in code than in blocks. That was when I moved toward Arduino.

Arduino marked a bigger shift in my learning.

At that stage, I stopped thinking only in terms of quick experiments. I started thinking about reusable code, stable behavior, and real development habits.

I began saving code properly, writing down stage records, and separating different attempts so I could compare them later.

I was no longer just testing a device. I was building a development path.

Then I moved into ESP-IDF.

This was the point where I started caring much more about stability and lower-level behavior. It was no longer enough to make something work once. I wanted the screen to initialize reliably, the microphone to sample correctly, and the voice pipeline to behave in a predictable way.

That is when I worked on screen tests, microphone sampling, VAD logic, wake-word experiments, and voice-related workflows.

Looking back, my development route has been very clear:

- start with the easiest entry point
- learn by making small things work
- move deeper when the current layer is no longer enough
- keep records instead of relying on memory
- treat every failed attempt as part of the process

This repository is the result of that approach.

It contains not just code, but also the history of how I learned to build.

I also learned something else along the way: a beginner does not need to wait until they understand everything before starting. In fact, the opposite is true. You often only understand the system after you try to build it. The first step is not to be perfect. The first step is to begin.

That is why I want to share this project.

If you are also starting from zero, I want this repository to show you that the path is real. You can begin with a simple device, a simple tool, and a simple goal. You can learn one layer at a time. You can move from UIFlow2 to Arduino, from Arduino to ESP-IDF, and from experiments to stable projects.

I am still on that path.

This repository will keep growing with code, notes, and stage summaries. Over time, it will become a clearer map of how a beginner can move toward real embedded development and practical device projects.

If you are also starting from zero, I hope this story gives you one clear message: you do not need to know everything before you begin.
如果你也是从零开始，我希望这个故事能告诉你一件事：你不需要什么都懂了以后才开始。

You only need one small step, then another.
你只需要先走出一小步，然后再走下一步。

## 中文

我一开始并不是会编程的人。

第一次接触 CoreS3 的时候，我没有清晰的规划，没有扎实的技术基础，也没有完整的嵌入式理解。我只有一个很简单的想法：让这个设备做点有用的事情。

一开始我把 CoreS3 当成学习工具，一步一步尝试让它响应、显示信息、接收输入、控制硬件。每一个小成功都很重要。

一块能显示文字的屏幕、一个能触发动作的按键、一条真的生效的红外指令、一次能正确处理的语音录音，对我来说都像是很大的进步。

我的第一个阶段是 UIFlow2。

UIFlow2 之所以重要，是因为它给了我一条从零到可见结果最快的路。我能很快看到效果，这让学习变得容易很多。我用它去理解设备本身：屏幕、按键、电源、接口、红外模块，还有简单事件的逻辑。

在那个阶段，我并不是想做一个完美系统，我只是想先弄明白设备到底是怎么工作的。

继续往下做之后，我发现 UIFlow2 很有用，但并不够覆盖我想做的所有内容。

有些问题需要更多控制，有些硬件行为需要更高稳定性，有些想法用代码比用积木块更容易表达。于是我开始转向 Arduino。

Arduino 代表了我学习上的一次更大转折。

到了这个阶段，我不再只想着快速实验，而是开始考虑可复用代码、稳定行为和真正的开发习惯。

我开始认真保存代码，写阶段记录，把不同尝试分开，方便后面比较。

我不再只是测试一个设备，而是在搭建一条开发路径。

后来我又进入了 ESP-IDF。

从这个阶段开始，我更在意稳定性和底层行为。能跑一次已经不够了，我希望屏幕初始化稳定，麦克风采样稳定，语音流程也能稳定地按预期工作。

于是我开始做屏幕测试、麦克风采样、VAD 逻辑、唤醒词实验，以及语音相关流程。

回头看，我的开发路线其实很清楚：

- 从最容易入手的地方开始
- 通过做成一个个小功能来学习
- 当前层不够用了，再往下深入
- 保留记录，而不是只靠记忆
- 把每次失败都当作过程的一部分

这个仓库就是这种方式的结果。

它不只是代码，也包含我学习“怎么做出来”的过程。

我还学到了一件事：小白不需要等到什么都懂了以后才开始。事实往往相反，很多东西只有在真正动手做的时候才会慢慢明白。第一步不是完美，第一步是开始。

所以我想把这个项目分享出来。

如果你也是从零开始，我希望这个仓库能告诉你，这条路是真的可以走通的。你可以从一个简单设备、一个简单工具、一个简单目标开始。你可以一层一层学，从 M5Stack CoreS3 的 UIFlow2 到 Arduino，再到 ESP-IDF，从实验走向稳定项目。

我也仍然走在这条路上。

这个仓库会继续加入代码、笔记和阶段总结。慢慢地，它会变成一张更清晰的地图，记录一个小白怎样走向真正的嵌入式开发和实用设备项目。

如果你也是从零开始，我希望这个故事能告诉你一件事：你不需要什么都懂了以后才开始。

你只需要先走出一小步，然后再走下一步。
