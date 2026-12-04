+++
title = "Run Qwen4 35B-A3B locally with one command: llmman launch opencode"
description = "One command pulls Qwen4 35B-A3B, starts llmman's daemon and opens opencode on it. A walk-through with a real coding task, thinking levels and your own llama.cpp. It also shows picking the model from OpenClaw."
date = 2026-12-04

[taxonomies]
tags = ["qwen4", "opencode", "launch", "llama.cpp", "thinking"]
+++

`llmman launch opencode --model qwen4` pulls Qwen4 35B-A3B, starts llmman's
daemon, writes opencode's config and opens opencode already pointed at the
model. You end up with a coding agent that runs on your own hardware, with no
API key and no account.

<!-- more -->

## Quickstart

```sh
llmman launch opencode --model qwen4
```

The recording below was made on an NVIDIA DGX Spark. It shows three things:
the daemon starting, the model loading, and opencode opening with
`qwen4:latest` already selected. Then Qwen4 writes and runs `fizzbuzz.py`. The
video speeds up the model load.

Except for the OpenClaw recording, everything in this post was run on an NVIDIA
DGX Spark (GB10, 121 GB unified memory).

This is the command at the shell prompt, before you press enter:

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/00-launch-command.png" alt="the shell prompt with llmman launch opencode --model qwen4 typed" width="1128" height="668" loading="lazy">

<video controls preload="metadata" width="1128" height="668" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/qwen4-launch-opencode.mp4"></video>

The video starts at a shell prompt, types `llmman launch opencode --model qwen4` and presses enter. Then it shows the model loading (sped up). The first screen has opencode already on qwen4:latest with the llmman provider. Qwen4 then writes and runs fizzbuzz.py.

This is what opencode looks like when it is ready:

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/01-qwen4-opencode-ready.png" alt="opencode open in a terminal on a DGX Spark, with the model qwen4:latest from the llmman provider selected and an empty prompt" width="1128" height="668" loading="lazy">

Two things need to be true first. You need llmman and opencode installed, and
you need a machine that can hold the model. More on that last point below.

## What the first run does

`launch` does four jobs in order:

1. It pulls the model if it is missing.
2. It starts llmman's daemon, which starts llama.cpp for the model.
3. It writes opencode's config for the `llmman` provider.
4. It starts opencode, and passes `--model` so that opencode opens on the
   model you asked for.

If you only want the first job, `llmman pull qwen4` does the same pull and
starts nothing.

A bare name means Docker Hub. `qwen4` is short for `docker.io/ai/qwen4:latest`,
which is 36.1 GB: Qwen4-35B-A3B at Q4_K_M in two GGUF shards, plus an mmproj
file for vision. A name with one slash and no host, such as
`unsloth/Qwen4-35B-A3B-GGUF`, means Hugging Face (`hf.co`). The same rule
applies to `run`, `pull`, `push`, `launch` and the other commands that take a
model name.

llmman normally manages llama.cpp for you, either as a container image or as
its own download. Everything below was run with a llama.cpp we installed by
hand instead, which is covered in its own section.

## A real task

A model that answers one question tells you little about a coding agent. So
the first test was a small job that needs several steps: write a file, run it,
look at the output. Qwen4 was asked to write `fizzbuzz.py` and run it, and it did, as the
recording above shows.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/02-qwen4-fizzbuzz-done.png" alt="opencode after the finished fizzbuzz turn, showing the generated fizzbuzz.py, its output, and a footer with 13.7 seconds" width="1128" height="668" loading="lazy">

Before the answer, opencode showed "+ 1 command, 1 edit, 2 thoughts". It wrote
`fizzbuzz.py`, ran it, and printed the first 15 lines.

The finished turn took 13.7 s at 40.8 tok/s, on the Spark with the default
thinking level. On the Spark, a 6,643-token prompt was processed at 1,562
tok/s and generation ran at about 35 to 41 tok/s. That is one run, not a
benchmark.

## Thinking levels

In opencode, `ctrl+t` cycles the model's variants. For Qwen4 through llmman
the variants are `none`, `low`, `high` and `xhigh`. The default is `high`. The
status line shows the current one, as in `qwen4:latest llmman · high`, and a
"Switched variant to xhigh" note appears in the session when you change it.

<video controls preload="metadata" width="1128" height="668" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/qwen4-thinking-levels.mp4"></video>

Same machine. The video starts with the typed command, then ctrl+t cycles the thinking variants. At "none" the bat-and-ball question is answered with no thinking block. At "xhigh" a "+ 1 thought" block appears first.

We asked the classic bat and ball question at two levels. At `none`:

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/03-thinking-none.png" alt="opencode with the thinking variant switched to none for qwen4:latest, before the bat and ball question is sent" width="1128" height="668" loading="lazy">

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/04-none-answer.png" alt="opencode showing the answer to the bat and ball question at the none level: no thought block, 4.9 seconds at 39.9 tokens per second" width="1128" height="668" loading="lazy">

The answer arrived with no thought block, in 4.9 s at 39.9 tok/s. At `xhigh`:

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/05-thinking-xhigh.png" alt="opencode with the thinking variant switched to xhigh for qwen4:latest, before the bat and ball question is sent" width="1128" height="668" loading="lazy">

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/06-xhigh-answer.png" alt="opencode showing the answer to the bat and ball question at the xhigh level: a collapsed '+ 1 thought' block above the answer, 4.4 seconds at 40.4 tokens per second" width="1128" height="668" loading="lazy">

Here opencode shows "+ 1 thought" before the answer, and the turn took 4.4 s
at 40.4 tok/s. So on this question the extra thinking cost no extra time. Do
not read much into that. It is one easy question, asked once per
level.

One caveat. We judged the levels by what opencode shows and by timings. We did
not read the request bodies to check what llmman sent to llama.cpp for each
level. "No thought block at `none`, a thought block at `xhigh`" is what we
saw, and that is all we claim.

For sampling, Unsloth recommends temperature 1.0, top_p 0.95 and top_k 20 for
thinking, and 0.7, 0.8 and 20 with a presence penalty of 1.5 for non-thinking
(see [their page](https://unsloth.ai/docs/models/qwen4)). We did not tune
sampling.

## Pick the model from OpenClaw

`llmman launch` is one way in. The other is to add llmman to an agent that you
already run. We did that with OpenClaw 2026.11.10 and its web UI (the Control
UI), without `llmman launch`.

llmman speaks the OpenAI API on port 17434 by default, so OpenClaw only needs a
provider entry:

```json5
{
  models: {
    providers: {
      llmman: {
        baseUrl: "http://127.0.0.1:17434/v1",
        apiKey: "llmman-local",
        api: "openai-completions",
        models: [
          {
            id: "qwen4",
            name: "Qwen4 35B-A3B",
            reasoning: true,
            input: ["text", "image"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 65536,
            maxTokens: 8192,
          },
        ],
      },
    },
  },
}
```

OpenClaw also has a built-in llmman provider page in its docs
(`docs/providers/llmman` in the OpenClaw docs). llmman has to be running with
the model. Use `llmman serve qwen4`, or any command that starts the daemon.

There is one extra step. A fresh OpenClaw profile opens the Control UI on its
first-run model setup page. That page lists hosted providers and a few local
servers, but not a custom provider like llmman. So we set the default model once
from a terminal:

```sh
openclaw models set llmman/qwen4
```

After that the chat opens normally. Run `openclaw gateway` to start the gateway.
The Control UI is at http://127.0.0.1:18789/ by default.

<video controls preload="metadata" width="1280" height="720" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/openclaw-web-qwen4.mp4"></video>

This video starts in the web UI, not at a terminal prompt. It opens a new chat in
the Control UI. The model picker next to the composer lists the llmman provider
with "Qwen4 35B-A3B", which is the default and has a 66k context. Then it asks
three questions. Each one uses a different setting on the effort slider, which
sits next to the model picker. The bat and ball question runs at Medium, the
default for a new chat. "What is 17 times 24?" runs at Off. A sheep question
("A farmer has 17 sheep. All but 9 run away. How many are left?") runs at High.
The answers were $0.05, 408 and 9. All three are correct. The waiting time in the
video is sped up.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/13-openclaw-web-model-picker.png" alt="OpenClaw's model picker listing llmman Qwen4 35B-A3B" width="1280" height="720" loading="lazy">

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/15-openclaw-web-thinking-off.png" alt="the effort slider set to Off" width="1280" height="720" loading="lazy">

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/16-openclaw-web-thinking-high.png" alt="the effort slider set to High" width="1280" height="720" loading="lazy">

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-qwen4-llmman-launch/17-openclaw-web-answers.png" alt="the chat with the three answers" width="1280" height="720" loading="lazy">

Please read this part. We recorded this on a different machine from the Spark.
OpenClaw talked to llmman through an SSH tunnel, so `baseUrl` pointed at the
tunnel's local port in the recording. The web UI did not show a separate thought
block in these three short runs. We did not compare quality or speed across
effort settings.

## Use a llama.cpp you installed yourself

If you would rather not let llmman manage llama.cpp, put `llama-server` on
your `PATH` and tell llmman to use it with `LLMMAN_RUNTIME=path`. Every opencode run in
this post was made that way, with llama.cpp release b12977 (which is llama.cpp
v1.1.1).

On Linux or macOS:

```sh
export PATH="$HOME/llama.cpp/build/bin:$PATH"
export LLMMAN_RUNTIME=path
llmman launch opencode --model qwen4
```

On Windows, the same commands in PowerShell look like this:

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

Press `ctrl+t` to change the thinking level.

The same pattern should work for the other agents `llmman launch` supports,
such as claude, codex and pi. Run `llmman launch --help` for the list. We
tested only opencode with `llmman launch`.

Questions are welcome at
[github.com/llmmanorg/llmman](https://github.com/llmmanorg/llmman). Don't be
afraid to give the project a star or open a PR. For more on llmman and Qwen
models, see [llmman now runs Qwen-Image 2.1](@/blog/qwen-image-2-1.md).
