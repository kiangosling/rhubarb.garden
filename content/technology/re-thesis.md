---
draft: false
title: NVIDIA GSP RE
menus:
    main:
        parent: technology
---

# Bachelor Thesis

### An Analysis of the Nvidia GPU System Processor GA10X Kernel Binary

---

Welcome to a short and sweet overview of the work I did for my Bachelor's thesis. For this project, I researched the *GPU System Processor* (GSP) found on newer Nvidia cards, and then took a close look at the chip's firmware. {{< boldred >}}The catch: it's proprietary{{< /boldred >}}, and the only publicly available version is a binary blob that Nvidia publishes to the Linux firmware tree. 

So off I went learning the basics of Reverse Engineering, the RISC-V standard, and more, to see what few useful nuggets of information I could glean from this binary. This page is the short version, you can {{< boldred >}}download the full thing{{< /boldred >}} [**here**]().

## Motivation

Why did I choose this project for my Bachelor's thesis, when I could have just programmed a couple of chess algorithms and called it a day? Well, there are a few good reasons:

1. I previously did a class where we built a {{< boldred >}}toy ARM kernel{{< /boldred >}} from scratch, and it was very very super duper funnn!!
2. Another class I really liked at uni contained a lot of {{< boldred >}}CTF challenges{{< /boldred >}} where the goal was to exploit a buffer overflow to overwrite a return address or function parameter, so obviously I'm already a master hacker. 
3. My thesis supervisor said he might use my findings for future research into GPU hardware vulnerabilities, and I wanted to {{< boldred >}}contribute to something real :-){{< /boldred >}}
4. I felt that installing proprietary Nvidia drivers on Linux was harder than it should have been. I wanted to {{< boldred >}}stick it to the man{{< /boldred >}}.

## Background

Before we talk about the analysis part, there are some questions we need to answer. Since this is the short version, I will go through them rapid-fire:


|{{< boldred >}}Question{{< /boldred >}}|{{< boldred >}}Answer{{< /boldred >}}|
|-|-|
|**What is the GSP?**|The GSP is a coprocessor chip which is responsible for a number of GPU system and resource management tasks. According to Nvidia, the chip’s main job is to offload GPU initialization and resource management tasks from the CPU. It is also described as sitting "at the top of the GPU", meaning that it also acts as an interface for communication with the host system. The GSP has been included in GPUs since the Turing architecture, and is based on the RISC-V open standard.|
|**What is RISC-V?**|RISC-V is an open CPU architecture and ISA like ARM, but more flexible and customizable and under an open license. It's an attractive choice for embedded chip designers because it can be tweaked, customized and extended, and using it doesn't require paying royalties.|
|**Wait, didn't Nvidia open-source their drivers?**|Sort of. They made a [big deal](https://developer.nvidia.com/blog/nvidia-transitions-fully-towards-open-source-gpu-kernel-modules/) about transitioning to open GPU kernel modules for their drivers. While this sounds like a lot of code is finally going to be made open-source, in reality [they just moved most of it to firmware](https://www.pcgamer.com/nvidias-moved-most-of-the-code-to-firmware-before-releasing-open-source-linux-drivers/), i.e. to the GSP.|
{.#re-thesis-bg-tbl}

## Poking at the Blob

Before loading the firmware up in Ghidra, it's important to know what we're working with and explore other avenues that might save us some time.
