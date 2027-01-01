+++
title = "Run NVIDIA NGC models with llmman"
description = "Pull a model from NVIDIA’s NGC catalog and serve it on your own GPU, in two commands. Public models need no account and no key."
date = 2027-01-01

[taxonomies]
tags = ["ngc", "nvidia", "vllm", "opencode", "launch", "system-one"]

[extra.hero]
stage = true
commands = ["llmman pull ngc://nim/qwen/qwen3.6-35b-a3b:nim-spark-nvfp4-fast-mtp", "llmman launch opencode"]
note = "New here? [Install llmman first](#quickstart). On a DGX Spark, [set the memory share](#leave-memory-for-the-cpu) too."

[[extra.hero.facts]]
label = "Account"
value = "None"
note = "for public models"

[[extra.hero.facts]]
label = "Download"
value = "23.7 GB"
note = "Qwen3.6 35B A3B, NVFP4"

[[extra.hero.facts]]
label = "Engine"
value = "vLLM v0.36.0"
note = "llmman fetches it"

[[extra.hero.facts]]
label = "Model made for"
value = "DGX Spark"
note = "we ran it on one"

[extra.hero.video]
src = "https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-ngc-models/ngc-models.mp4"
poster = "https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-ngc-models/ngc-models.png"
label = "llmman pulls a Qwen model from NVIDIA NGC, OpenCode opens with it, and the model writes a web page with fireworks over a city at night"
caption = "From the pull to OpenCode to a fireworks show. Labels mark the sped-up parts; the finished page was recorded frame by frame."
captions = "captions.vtt"
width = 1920
height = 1080
+++

## How it fits together

NGC is NVIDIA's model catalog. llmman now pulls from it and serves the model on
your GPU, with an API and your coding agent on top.

<!-- more -->

{{ <flow
  steps={[
    ["NGC catalog", "NVIDIA’s models, at ngc://"],
    ["llmman", "pulls, verifies, starts"],
    ["vLLM", "runs on your GPU"],
    ["API and agents", "at 127.0.0.1:17434"]
  ]}
  inside="Your machine"
  own={2}
/> }}

## Quickstart

{% <steps> %}
1. **Install llmman and OpenCode.** You need Linux, an NVIDIA GPU, and Docker with
   the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
   If you already have llmman, the first line updates it: you need v0.1.1043 or newer.

   ```sh
   curl -fsSL https://llmmanorg.github.io/install.sh | sh
   curl -fsSL https://opencode.ai/v2/install | bash
   ```

2. **Pull the model.** Qwen3.6 35B A3B is a model for coding agents. NVIDIA made this
   version for the DGX Spark, and that is where we ran it. Its
   [NGC page](https://catalog.ngc.nvidia.com/orgs/nim/teams/qwen/models/qwen3.6-35b-a3b)
   names the license: NVIDIA Open Model Agreement, with Apache 2.0 as additional
   information.

   ```sh
   llmman pull ngc://nim/qwen/qwen3.6-35b-a3b:nim-spark-nvfp4-fast-mtp
   ```

3. **Start OpenCode** in your project. The first time, llmman also downloads
   vLLM: 10.2 GB on x86_64, 11.7 GB on arm64.

   ```sh
   llmman launch opencode
   ```
{% </steps> %}

OpenCode opens with the model you pulled last already selected. If it returns to one you
used before, name this one with `--model`. There is nothing to set for tool calls.

### Leave memory for the CPU

On a DGX Spark, do this before step 3. The CPU and the GPU share one memory there, and
vLLM can ask for more of it than is free. Start llmman in a terminal of its own, with
the smaller share and the context of 131,072 tokens that we used:

```sh
LLMMAN_CONTEXT_LENGTH=131072 \
  LLMMAN_VLLM_ARGS='--gpu-memory-utilization 0.35' \
  llmman serve
```

The install script can set llmman up as a service. If it is already running, [restart it
with these settings](https://github.com/llmmanorg/llmman/blob/main/docs/troubleshooting.md#restart-the-server-with-a-setting).

## A fireworks show in four prompts

This page is a single HTML file of 7,154 bytes. Qwen3.6 wrote all of it in OpenCode: a
first prompt, then three follow-ups. Nobody edited the code.

{{ <demo
  src="fireworks.html"
  label="Start the show"
  cover="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-ngc-models/fireworks.jpg"
  width={1920}
  height={1080}
  alt="Fireworks over a city at night, mirrored in the water"
  caption="Click or tap the sky to launch a rocket."
/> }}

The first prompt describes the scene in detail. An excerpt:

> Make a New Year's fireworks show in one file, index.html: one canvas that fills the window, no libraries, nothing stored. […] Then check it with node and in headless google-chrome […]. Fix what is wrong, and leave no test code in index.html.

The follow-ups asked for fuller bursts, then for smoother motion, then for longer tails
and less yellow.

The model tested its own work. Its check in headless Chrome showed a black sky: the code
never called the function that draws the scene. Later one of its edits broke the syntax.
It found and fixed both.

{% <fold title="All four prompts, word for word"> %}
{% <prompt title="Prompt 1"> %}
Make a New Year's fireworks show in one file, index.html: one canvas that fills the window, no libraries, nothing stored. Keep all times in seconds and take dt from requestAnimationFrame, at most 0.05. Every frame, draw a scene canvas kept in memory, as wide as the window and 72% of its height, in this order: a sky from #02030c at the top to #14235c at the bottom, 250 small twinkling stars, burst glows, rockets and sparks with globalCompositeOperation "lighter", and last, in front, a dark city skyline with small warm lit windows, drawn once into its own canvas, houses 8% to 28% of the window height tall. Then copy the scene canvas to the top of the page, and below it draw calm water: the scene upside down and half as tall, in strips 4 px high, dimmed to 55% over near black, each strip shifted sideways by a slow sine wave of at most 5 px. launch(x, y) sends a rocket with a glowing tail from the skyline to that point in 1.1 seconds, where it bursts into 200 sparks. Every 0.5 seconds one starts by itself, to a random x and a y at 10% to 40% of the window height, and a click launches one to the clicked point. Sparks fly out in all directions, slow down by air drag (speed times exp(-1.7 * dt)), sink at 70 px per second squared, glitter and fade. Draw each spark as one straight line 3 px wide from where it is now to where it was 10 frames ago. Mix three types: full round shells (speeds from 50 to 560 px per second, 2 seconds), golden willows (speeds up to 420, 3.5 seconds), and double rings (speeds 520 and 290, 2 seconds) whose second color is the next in the list. Colors: bold gold, red, green, blue, violet, white. Every burst lights up the sky within 500 px in its color, softly, for half a second. Never use shadowBlur. Then check it with node and in headless google-chrome: after 5 seconds there is no error, about 10 rockets have started, and the pixels of the page, read back in the sky and in the water, are blue, not black. Fix what is wrong, and leave no test code in index.html.
{% </prompt> %}

{% <prompt title="Prompt 2, the first follow-up"> %}
It works and it runs smoothly. But the bursts look thin, like loose dashes. Make them full and rich: twice as many sparks, tails more than twice as long that fade out towards their end, a small white glowing head on every spark, and a glitter while they fade. Sparks sometimes jump sideways, let them fly smoothly. And every burst should light up the sky at once and more strongly.
{% </prompt> %}

{% <prompt title="Prompt 3, the second follow-up"> %}
Much richer, but now it stutters at about 9 frames per second. Draw every tail with only three strokes instead of forty: faint at the old end, medium in the middle, bright at the head. Now it is the wrong way round, brightest at the old end. Draw the heads as small squares with fillRect, and let them fade with their spark. The ring bursts look like flat discs, so drop them and use only shells and willows. Keep everything else.
{% </prompt> %}

{% <prompt title="Prompt 4, the third follow-up"> %}
It is fast now, but the sparks look like dots, because the three strokes only cover the last three positions. Keep the last 24 positions of every spark and let the three strokes cover all of them: faint from the oldest one to one third, medium from there to two thirds, bright from there to the spark itself, 2 px wide. Make the heads 3 px squares. And most bursts are yellow now: make only one in four bursts a willow. Keep everything else.
{% </prompt> %}
{% </fold> %}

## Pick a model

llmman takes NGC versions that hold safetensors or GGUF weights. We pulled and ran these
five, without a key:

{% <models> %}
{% <model name="Qwen3.6 35B A3B" by="Qwen, built by NVIDIA for DGX Spark" size="23.7 GB" ref="ngc://nim/qwen/qwen3.6-35b-a3b:nim-spark-nvfp4-fast-mtp"> %}
Writes code and calls tools. The one to pick for a coding agent.
{% </model> %}
{% <model name="Muse Glimmer" by="Meta, 30B" size="24.7 GB" ref="ngc://nim/meta/muse-glimmer:NVFP4-1.2"> %}
Reads text and images. For chat.
{% </model> %}
{% <model name="Nemotron 3.5 Decision" by="NVIDIA, 8B" size="7.1 GB" ref="ngc://nim/nvidia/nemotron-3.5-decision-8b:hf-1433cf7-nvfp4"> %}
Answers questions about a text with probabilities.
{% </model> %}
{% <model name="Nemotron 3.5 Bolt" by="NVIDIA, from Gemma 4 E4B" size="16.0 GB" ref="ngc://nim/nvidia/nemotron-3.5-bolt-e4b-4gb:hf-be155ac"> %}
A small model for chat and reasoning.
{% </model> %}
{% <model name="Nemotron 3.5 Content Safety" by="NVIDIA, from Gemma 3 4B" size="8.6 GB" ref="ngc://nim/nvidia/nemotron-3.5-content-safety:BF16-1.1"> %}
Says whether a message is safe, in many languages.
{% </model> %}
{% </models> %}

For any other model, open its page in the
[catalog](https://catalog.ngc.nvidia.com/models). The address has the org, the team
and the model; the page lists the versions.

{{ <anatomy parts={[
  ["ngc://", "catalog"],
  ["nim/", "org"],
  ["qwen/", "team"],
  ["qwen3.6-35b-a3b", "model"],
  [":nim-spark-nvfp4-fast-mtp", "version"]
]} /> }}

## Ask for a decision

Nemotron 3.5 Decision answers a question about your text and says how sure it is:

{% <term cmd="llmman run ngc://nim/nvidia/nemotron-3.5-decision-8b:hf-1433cf7-nvfp4 --ask 'Is the customer asking for a refund?' 'I was charged twice for my order and want my money back.'"> %}
yes  100%
{% </term> %}

In your own program, one call to `/v1/systemone` answers several questions at once:

{% <term cmd="curl -s http://127.0.0.1:17434/v1/systemone -H 'Content-Type: application/json' -d @ticket.json | jq '.answers | map_values(.choice // .noul // .score)'"> %}
{
  "team": "billing",
  "refund": 0.999244594299783,
  "severity": 0.9705041104193852
}
{% </term> %}

The refund value is a probability. Severity is a place on a scale from 0 to 2, so 0.97 is
close to 1, “Needs attention”.

{% <fold title="What goes into ticket.json"> %}
A text and your questions: a choice, a yes or no, a score. The full reply has a
probability for every possible answer.

```json
{
  "model": "ngc://nim/nvidia/nemotron-3.5-decision-8b:hf-1433cf7-nvfp4",
  "state": "I was charged twice for my order and want my money back.",
  "questions": {
    "team": {
      "type": "choice",
      "instructions": "Which team should handle this?",
      "criteria": {
        "billing": "Payments and refunds",
        "shipping": "Delivery",
        "tech": "Problems with the site"
      }
    },
    "refund": {
      "type": "noul",
      "instructions": "The customer is asking for a refund."
    },
    "severity": {
      "type": "score",
      "instructions": "How severe is the problem?",
      "criteria": ["Minor annoyance", "Needs attention", "Critical"]
    }
  }
}
```
{% </fold> %}

## Leave out the version

Without a version, llmman takes the newest one NGC names, and tells you which. If that
one has no weights, llmman pulls nothing and lists versions to try:

{% <term cmd="llmman pull ngc://nim/moonshotai/kimi-k2.6"> %}
[llmman] ngc://nim/moonshotai/kimi-k2.6: using version h200-config-v5, the newest NGC names
Error: the newest version of ngc://nim/moonshotai/kimi-k2.6, h200-config-v5, has no model weights llmman can use, so nothing was pulled. Its newest larger versions:
  nvfp4-2fd3a800-b3  595.2 GB  2026-08-03
  eagle3-d49b3f03-b3  6.0 GB  2026-08-03
  vlm-nim-with-checksum  595.2 GB  2026-05-27
  hf-bc8e70-nim  595.2 GB  2026-04-21
Name one, for example: llmman pull ngc://nim/moonshotai/kimi-k2.6:nvfp4-2fd3a800-b3
{% </term> %}

## Gated models

Some models need an NGC account that has access to them. Ask for access on the model's
page, [create a key](https://org.ngc.nvidia.com/setup/api-keys) and log in once:

{% <term cmd="llmman login ngc.nvidia.com"> %}
API key (from https://org.ngc.nvidia.com/setup/api-keys):
Login succeeded for ngc.nvidia.com
{% </term> %}

The next pull uses the key, without a restart. llmman sends it only to NGC's API, not to
the host the files come from.

{% <fold title="What you see without a key"> %}
{% <term cmd="llmman pull ngc://nim/deepseek-ai/deepseek-v4-flash"> %}
[llmman] ngc://nim/deepseek-ai/deepseek-v4-flash: using version hf-nim-fp8-checksum, the newest NGC names
Error: ngc://nim/deepseek-ai/deepseek-v4-flash needs an NGC key: ask for access at https://catalog.ngc.nvidia.com/orgs/nim/teams/deepseek-ai/models/deepseek-v4-flash, then run `llmman login ngc.nvidia.com` with a key from https://org.ngc.nvidia.com/setup/api-keys and pull again. NGC_API_KEY works too, in the environment of the llmman daemon.
{% </term> %}
{% </fold> %}

## Next to NVIDIA NIM

NVIDIA's own container for serving a model from the catalog is the Model-Free NIM. Both
run vLLM on your GPU. NVIDIA's steps here come from its pages on the
[container](https://docs.nvidia.com/nim/large-language-models/2.1.8/deployment/model-free-nim),
the [cache](https://docs.nvidia.com/nim/large-language-models/2.1.8/get-started/configuration)
and the [key](https://docs.nvidia.com/nim/large-language-models/2.1.8/deployment/model-download).

{% <compare even={true}> %}
{% <side title="llmman: two commands" own={true}> %}
```sh
# Pull the model
llmman pull ngc://nim/qwen/qwen3.6-35b-a3b:nim-spark-nvfp4-fast-mtp

# Serve it, with OpenCode on top
llmman launch opencode
```

OpenCode is open. The API is at `127.0.0.1:17434/v1`.
{% </side> %}
{% <side title="Model-Free NIM: four commands"> %}
```sh
# A key for NGC
export NGC_API_KEY="nvapi-..."

# A cache on your machine
export LOCAL_NIM_CACHE=~/.cache/nim
mkdir -p "$LOCAL_NIM_CACHE"

# Pull the model and serve it
docker run --gpus=all -u $(id -u):0 \
  -e NIM_MODEL_PATH=ngc://nim/qwen/qwen3.6-35b-a3b:nim-spark-nvfp4-fast-mtp \
  -e NGC_API_KEY \
  -v "$LOCAL_NIM_CACHE:/opt/nim/.cache" \
  -p 8000:8000 \
  nvcr.io/nim/nvidia/vllm-model-free-nim:2.1.8
```

The API is at `localhost:8000/v1`.
{% </side> %}
{% </compare> %}

For an agent, NVIDIA's docs add
[two flags for tool calls](https://docs.nvidia.com/nim/large-language-models/2.1.8/advanced-use-cases/tool-calling-and-mcp)
to the NIM command. llmman sets them itself for this model. NVIDIA also has a
[container made for this model](https://catalog.ngc.nvidia.com/orgs/nim/teams/qwen/containers/qwen3.6-35b-a3b).

NIM has things llmman does not: profiles that NVIDIA measured for a model on its
hardware, and deployment across several machines. If you need those, use NIM.

## vLLM moves with llmman

Each llmman release names one vLLM release, v0.36.0 today, and starts its image for your
GPU, NVIDIA or AMD. There is no image tag to look after. To run another release, use
`llmman serve --vllm-version`.

## Read on

- [NGC models in the llmman documentation](https://github.com/llmmanorg/llmman/blob/main/docs/configuration.md#nvidia-ngc-models)
- [The NGC catalog](https://catalog.ngc.nvidia.com/models)
- [Muse Glimmer 1.5 in OpenCode](@/blog/muse-glimmer-1-5-opencode/index.md)
