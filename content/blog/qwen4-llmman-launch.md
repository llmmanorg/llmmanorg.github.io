+++
title = "Run Qwen4 locally with llmman, OpenCode and OpenClaw"
description = "One command runs Qwen4 on your own machine with llmman. We build a game from one prompt in OpenCode, rebuild a web page from a screenshot, and show how to pick the model in OpenClaw."
date = 2026-12-04

[taxonomies]
tags = ["qwen4", "opencode", "launch", "llama.cpp", "thinking"]
+++

Qwen4 runs on your own hardware. llmman gets it running with one command, and
then OpenCode (a coding agent) and OpenClaw (a personal assistant) can use it.
Everything below ran on an NVIDIA DGX Spark for the OpenCode runs, at roughly
36 to 38 tokens per second of generation.

<video controls preload="metadata" width="1280" height="720" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/qwen4-tetris.mp4"></video>

*One prompt in OpenCode, then a follow-up fix, then the game playing itself. The waiting is sped up.*

<!-- more -->

## Quickstart

```sh
llmman launch opencode --model qwen4
```

The first time, this pulls the model. It then starts llmman's daemon and opens
OpenCode on Qwen4. You need llmman and OpenCode installed, and a machine that
can hold the model (more on that at the end).

## One prompt, one game

We typed this into OpenCode:

> Build a polished Tetris game as one index.html in this folder (plain HTML, CSS and JavaScript, no libraries). It needs: all 7 pieces with rotation and wall kicks, a ghost piece, hold (C), a next queue of 3, soft drop and hard drop (space), line clears with a particle burst and a little screen shake, score, level and speed-up, neon glow on a dark background, pause (P), a game over screen with restart (R), and a demo mode (press A) where a simple AI plays by itself. When it is done, render it in headless Chrome to a screenshot, look at it, and fix anything that looks wrong.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/tetris-prompt.png" alt="the Tetris prompt typed into OpenCode" width="1280" height="720" loading="lazy">

*The prompt typed into OpenCode.*

The first turn took 23 min 33 s at 37.9 tok/s. Qwen4 thinks first, then writes
a 21 KB file, then checks it in headless Chrome. OpenCode ran at its default
thinking level for this model, which is xhigh.

The result looked right.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/tetris-play-1.png" alt="the finished Tetris game in demo mode with a score of 1,526 after 6 lines" width="1280" height="720" loading="lazy">

*The finished game in demo mode: 1,526 points after 6 lines.*

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/tetris-play-2.png" alt="the finished Tetris game in demo mode with a score of 4,466 after 17 lines" width="1280" height="720" loading="lazy">

*Later in the same run: 4,466 points after 17 lines.*

Now the honest part. The first demo AI stacked pieces in the middle of the
board and never cleared a line. So we asked a follow-up:

> The demo AI (A) just stacks pieces in the middle and never clears a line. Rewrite it so it scores every possible placement (aggregate height, holes, bumpiness, completed lines) and plays well. Then test it in headless Chrome for 30 seconds and tell me the final score and lines.

That turn took 7 min 4 s at 35.5 tok/s. The model's own 30 second headless test
reported 22 to 26 lines and scores of 6,026 and 7,616. Before the fix it had
managed 8 to 11 lines.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/tetris-ai-fix.png" alt="OpenCode reporting the result of the 30 second headless test after the AI rewrite" width="1280" height="720" loading="lazy">

*The model's report after the fix.*

To replay the finished game we opened `index.html#demo`. That is a test hook the
model added for its screenshots.

## It can see: screenshot to web page

Qwen4 takes images. So we gave OpenCode a screenshot of the llmman home page
and asked it to rebuild it:

```sh
llmman launch opencode --model qwen4 -- run --auto -f site.png "Recreate the attached screenshot as a single index.html in this folder (HTML and CSS only, no libraries or build step). Match the layout, colours, fonts and spacing as closely as you can, and draw the manatee logo as an inline SVG."
```

It took 13 min 57 s. The agent rendered its own page in headless Chrome, looked
at the screenshot it took and fixed things before it stopped. The result is one
9.8 KB `index.html`.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/vision-compare.png" alt="the original screenshot next to the page Qwen4 built" width="1660" height="620" loading="lazy">

*The original screenshot on one side, the page Qwen4 built on the other.*

Layout and colours are close. The mascot is simpler, and the spacing is not
pixel perfect.

## Turn thinking up or down

In OpenCode, press `ctrl+t` to cycle through `none`, `low`, `high` and `xhigh`.
The level shows next to the model name.

We gave the same prompt in a fresh session at each end:

> Create lighthouse-none.svg: a detailed SVG illustration of a lighthouse on a rocky cliff at sunset, with waves, clouds, gulls and a glowing lamp beam. Only write the file.

For the `xhigh` run only the file name changed, to `lighthouse-xhigh.svg`.

At `none` the run took 4 min 45 s and showed no thought block. At `xhigh` it
took 8 min 4 s and showed "2 thoughts" first.

<video controls preload="metadata" width="1280" height="720" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/qwen4-thinking-levels.mp4"></video>

*Both runs, sped up.*

The pictures differ.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/lighthouse-compare.png" alt="the none lighthouse on the left and the xhigh lighthouse on the right" width="1660" height="720" loading="lazy">

*The `none` lighthouse on the left and the `xhigh` lighthouse on the right.*

One prompt is not a benchmark, and neither picture is clearly better. `xhigh`
costs minutes, so use it when the task is hard.

## Pick it from OpenClaw

llmman is also a provider in OpenClaw's web UI. You do not need a config file.

This is new. OpenClaw PR
[openclaw/openclaw#201941](https://github.com/openclaw/openclaw/pull/201941)
added a bundled llmman provider. It was merged on 4 December 2026, after the
2026.12.2 release. So it is in main now and will be in the next release. We
recorded this with a build of main (2026.12.2 plus that change).

The steps:

1. Start llmman with the model. It listens on `127.0.0.1:17434` by default.
2. In the OpenClaw web UI, open Settings, then Models. Search for llmman and
   click Connect.
3. Enter `llmman-local` as the API key and save. A local server needs no real
   key.
4. The card shows Ready with 1 model.
5. Pick `qwen4` in the Model dropdown.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/openclaw-connect.png" alt="the llmman provider showing Ready with 1 model" width="1280" height="720" loading="lazy">

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/openclaw-pick-model.png" alt="the Model dropdown listing qwen4" width="1280" height="720" loading="lazy">

Then chat. We attached the llmman home page screenshot and asked:

> What is this page? Give me the install command it shows and the three main features it lists.

Qwen4 answered that it is the llmman landing page. It quoted the install
command, `curl -fsSL https://llmmanorg.github.io/install.sh | sh`, and summed
up the page as any agent, any model, one command. It also noted that the page
has no explicit features list.

<video controls preload="metadata" width="1280" height="720" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/openclaw-llmman-web.mp4"></video>

*Connect llmman, pick qwen4, ask about a screenshot. The waiting is sped up.*

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/openclaw-answer.png" alt="Qwen4 answering the question about the screenshot in OpenClaw" width="1280" height="720" loading="lazy">

One note. We recorded this on another machine than the Spark. The Spark's
llmman was forwarded to that machine's port 17434, so OpenClaw found it at the
default address.

## What the first run does

`launch` does four jobs in order:

1. It pulls the model if it is missing.
2. It starts llmman's daemon, which starts llama.cpp for the model.
3. It writes OpenCode's config for the `llmman` provider.
4. It starts OpenCode on the model you asked for.

If you only want the pull, `llmman pull qwen4` does that and starts nothing.

A bare name means Docker Hub. `qwen4` is short for `docker.io/ai/qwen4:latest`,
which is 36.1 GB: Q4_K_M in two GGUF shards, plus an mmproj file for vision. A
name with one slash and no host, such as `unsloth/Qwen4-35B-A3B-GGUF`, means Hugging
Face (`hf.co`).

## Use a llama.cpp you installed yourself

llmman normally manages llama.cpp for you. If you would rather use your own,
put `llama-server` on your `PATH` and set `LLMMAN_RUNTIME=path`. Every OpenCode
run in this post was made that way, with llama.cpp release b12977 (which is
llama.cpp v1.1.1).

On Linux or macOS:

```sh
export PATH="$HOME/llama.cpp/build/bin:$PATH"
export LLMMAN_RUNTIME=path
llmman launch opencode --model qwen4
```

On Windows, in PowerShell:

```powershell
$env:Path = "C:\llama.cpp;" + $env:Path
$env:LLMMAN_RUNTIME = "path"
llmman launch opencode --model qwen4
```

Change the directory to wherever you unpacked llama.cpp.

Loading Qwen4's split GGUF shards from a hand-installed llama.cpp needs a
llmman release newer than v0.1.756. The fix is merged in
[#945](https://github.com/llmmanorg/llmman/pull/945). Before it, llama-server
failed with "invalid split file name".

## What you need

A 4-bit build of the weights is about 22 GB, and you need room for context on
top. Unsloth's table lists UD-Q4_K_XL and UD-IQ4_XS at around that size.
llmman's `docker.io/ai/qwen4:latest` is a bigger Q4_K_M, at 36 GB. We ran it
only on the Spark, and we will not guess whether it fits your machine.

## Try it

```sh
llmman launch opencode --model qwen4
```

Then type your own prompt and see what Qwen4 builds.

Questions are welcome at
[github.com/llmmanorg/llmman](https://github.com/llmmanorg/llmman). Don't be
afraid to give the project a star or open a PR. For more on llmman and Qwen
models, see [llmman now runs Qwen-Image 2.1](@/blog/qwen-image-2-1.md).
