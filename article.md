# From Zero to CoreS3

I did not start as someone who could program.

When I first picked up CoreS3, I did not have a clear plan, a strong technical background, or a complete understanding of embedded development. I only had one simple idea: I wanted this device to do something useful.

At the beginning, I treated CoreS3 as a learning tool. I tried to make it react, display information, receive input, and control hardware step by step. Every small success mattered. A screen that could show text, a button that could trigger an action, an infrared command that actually worked, or a voice recording that could be processed correctly all felt like major progress.

My first stage was UIFlow2.

UIFlow2 was important because it gave me the fastest path from zero to something visible. I could see results quickly, and that made the learning process easier. I used it to understand the device itself: the screen, buttons, power, ports, infrared modules, and the logic of simple events. At that stage, I was not trying to build a perfect system. I was trying to understand how the device worked at all.

As I kept going, I realized that UIFlow2 was useful, but not enough for everything I wanted to build.

Some problems needed more control. Some hardware behaviors needed more stability. Some ideas were easier to express in code than in blocks. That was when I moved toward Arduino.

Arduino marked a bigger shift in my learning.

At that stage, I stopped thinking only in terms of quick experiments. I started thinking about reusable code, stable behavior, and real development habits. I began saving code properly, writing down stage records, and separating different attempts so I could compare them later. I was no longer just testing a device. I was building a development path.

Then I moved into ESP-IDF.

This was the point where I started caring much more about stability and lower-level behavior. It was no longer enough to make something work once. I wanted the screen to initialize reliably, the microphone to sample correctly, and the voice pipeline to behave in a predictable way. That is when I worked on screen tests, microphone sampling, VAD logic, wake-word experiments, and voice-related workflows.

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

