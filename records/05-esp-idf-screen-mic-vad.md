# Stage 05 - ESP-IDF Screen, Microphone, and VAD / 阶段 05 - ESP-IDF 屏幕、麦克风与 VAD

## English

This stage moved into lower-level and more stable development.

I used ESP-IDF to verify the screen, microphone sampling, and the basic voice pipeline on CoreS3.

What I focused on:

- ESP-IDF build and flash flow
- screen output
- microphone sampling
- VAD behavior

What this stage taught me:

- stability matters more than one-time success
- lower-level control makes the device more predictable
- this is the right layer for deeper firmware work

## 中文

这一阶段进入更底层、更稳定的开发。

我开始用 ESP-IDF 验证 CoreS3 的屏幕、麦克风采样和基础语音流程。

这一阶段我关注的是：

- ESP-IDF 的编译和烧录流程
- 屏幕输出
- 麦克风采样
- VAD 行为

这一阶段让我明白：

- 稳定性比一次成功更重要
- 更底层的控制能让设备更可预测
- 这一层适合继续往更深入的固件开发走

