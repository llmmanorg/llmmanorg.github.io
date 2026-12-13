+++
title = "Pull and run Qwen4 from OpenClaw with llmman"
description = "Qwen4 is a 36 GB download. OpenClaw's settings page can now ask llmman to pull it, so you can pull, pick and chat from the browser."
date = 2026-12-13

[taxonomies]
tags = ["qwen4", "openclaw", "pull", "llama.cpp"]
+++

OpenClaw's web UI can now ask llmman to download a model. Before, you needed a
terminal and the command `llmman pull qwen4`. Now Settings > Models has a "Pull
a model" section. This post pulls Qwen4 with it, picks the model and chats with
it, all in the browser.

<video controls preload="metadata" width="1280" height="720" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-openclaw-pull/openclaw-pull-qwen4.mp4"></video>

*Type qwen4, press Pull, watch the progress bar. The 24 minute download is sped up.*

<!-- more -->

This is new. OpenClaw PR
[openclaw/openclaw#212713](https://github.com/openclaw/openclaw/pull/212713)
added the section. It was merged on 12 December 2026, after the 2026.12.10
release. So it is in main now and will be in the next release. We recorded
everything with a build of main at that merge.

## What you need

- llmman installed, with `llmman serve` running.
- An OpenClaw build that has the new section.
- A machine that can hold a 36 GB model.

We used one NVIDIA DGX Spark for llmman, the OpenClaw Gateway (the OpenClaw
server process) and Qwen4. Only the browser was on another machine. llmman was
v0.1.800 on the default address, 127.0.0.1:17434, and its model store was empty.
This Spark had no Docker daemon running, so we set `LLMMAN_RUNTIME=bin`. That
makes llmman download llama.cpp's prebuilt llama-server (build b12977) instead
of using a container. The OpenClaw profile was fresh, with nothing configured.

To learn about the model itself, read
[the first Qwen4 post](@/blog/qwen4-llmman-launch.md).

## Pull Qwen4 from Settings

1. Open Settings, then Models.
2. Scroll to Pull a model.
3. Leave Server on llmman. The other choice is Ollama.
4. Type `qwen4` in the Model box.
5. Press Pull.

The section says: "Ask the llmman or Ollama server this Gateway uses to
download a model. Nothing downloads until you press Pull."

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-openclaw-pull/pull-start.png" alt="the Pull a model section a few seconds after pressing Pull, with status pulling, 229 MB of 34 GB (0%) and a Stop watching button" width="1280" height="720" loading="lazy">

*A few seconds in: "229 MB of 34 GB (0%)".*

The Gateway asks the llmman server it already uses to download the model. So
the model lands in llmman's store on that machine. Your browser never contacts
llmman. While the pull runs, the section shows llmman's status line, the bytes
and the percent.

The pull took 24 minutes, about 25 MB per second on this connection. It ended
with a green message: "qwen4 was pulled to llmman. The model lists on this page
are refreshed."

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-openclaw-pull/pull-done.png" alt="the Pull a model section with the green message that qwen4 was pulled to llmman" width="1280" height="720" loading="lazy">

*The pull is done.*

The page says 34 GB and `llmman list` says 36.1 GB for
`docker.io/ai/qwen4:latest`. These are the same bytes. The page counts in binary
units. A bare name such as `qwen4` means Docker Hub. The model is Q4_K_M in two
GGUF shards, plus an mmproj file for vision.

OpenClaw's docs say the Stop watching button stops only the progress display.
With llmman, the download may continue in the background, and closing the
browser has the same effect. Run `llmman list` to see the result. We did not
test this.

## Connect llmman and pick Qwen4

1. In Settings > Models, search for llmman and click Connect.
2. Enter `llmman-local` as the API key. A local server needs no real key.
3. Click Save provider.
4. The card shows "llmman server", 1 model and Ready.
5. Under "Defaults for all agents", open the Model dropdown and pick `qwen4`.

<video controls preload="metadata" width="1280" height="720" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-openclaw-pull/openclaw-connect-llmman.mp4"></video>

*Connect llmman, see Ready, pick qwen4. The wait on Save is cut.*

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-openclaw-pull/llmman-ready.png" alt="the llmman server card showing Ready with 1 model and a note that the check didn’t finish" width="1280" height="720" loading="lazy">

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-openclaw-pull/model-dropdown.png" alt="the Model dropdown listing qwen4" width="1280" height="720" loading="lazy">

Two rough edges are in this connect step. They are not in the pull. First, the
card shows a note: "API key saved, but the check didn’t finish". The provider
is still Ready and it works. Second, in this take the Save button stayed on
"Saving…" for about two and a half minutes. An earlier take took 8 seconds. The
first is fixed in
[openclaw/openclaw#219853](https://github.com/openclaw/openclaw/pull/219853),
which is open now. The second is a freeze in the web page, not in the Gateway
or in llmman. It is described in the same PR and is not fixed yet.

## Chat with it

Back in the chat view, the model was unloaded. We asked: "What machine are you
running on? Check the CPU, the GPU and the memory, then tell me in three short
sentences."

Qwen4 ran one shell command through OpenClaw. The command used lscpu, free,
lspci and nvidia-smi. Then it answered:

> I'm running on what looks like an NVIDIA DGX Spark (hostname spark): a 20-core ARM64 machine with Cortex-X925 performance cores and Cortex-A725 efficiency cores. It has 121 GiB of unified memory, currently ~88 GiB in use with ~33 GiB available. The GPU is an NVIDIA GB10 (Grace Blackwell, GB20B) sharing that unified memory, which nvidia-smi reports without a separate VRAM total.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-openclaw-pull/chat-machine.png" alt="Qwen4's answer about the machine in OpenClaw, with the shell command it ran" width="1280" height="720" loading="lazy">

The first answer took about 50 seconds from pressing Enter. That includes 21
seconds for llmman to load the 36 GB model. llama.cpp's log for the request
shows 11,778 prompt tokens processed at 1,763 tokens per second. Generation ran
at 37 tokens per second. The prompt is large because OpenClaw describes the
assistant's tools in it.

Then we attached a screenshot of the pull at 50% and asked: "This is a
screenshot I took during the download. What is it showing, and how far along is
it?" Qwen4 answered in about 13 seconds. It said the screenshot shows the
OpenClaw Settings, Models page with the "Pull a model" action in progress,
pulling qwen4 from the llmman server. It said the bar was at 50%, 17 GB of
34 GB. All of this is correct.

<video controls preload="metadata" width="1280" height="720" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-openclaw-pull/openclaw-qwen4-chat.mp4"></video>

*Both questions. The waiting is sped up.*

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-openclaw-pull/chat-screenshot.png" alt="Qwen4's answer in OpenClaw describing the screenshot of the pull at 50%" width="1280" height="720" loading="lazy">

## What we did not test

- The Ollama choice in the same section.
- Names other than `qwen4` for the main take, such as `hf.co/org/model`. A small
  test pull of `qwen3.5:0.8b` also worked.
- Stop watching, a failed or interrupted pull, and a Gateway on a different
  machine than llmman.
- Any other hardware. This was one machine, one pull of Qwen4 and one take of
  each video.

## Try it

Install llmman and start it:

```sh
curl -fsSL https://llmmanorg.github.io/install.sh | sh
llmman serve
```

Then open Settings > Models in OpenClaw and pull a model.
