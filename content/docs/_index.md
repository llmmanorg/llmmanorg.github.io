+++
title = "Docs"
description = "Quick start commands and links to every llmman guide on GitHub."
template = "docs.html"

[[extra.start]]
label = "Install"
cmd = "curl -fsSL https://llmmanorg.github.io/install.sh | sh"

[[extra.start]]
label = "Run a model"
cmd = "llmman run qwen3.8"

[[extra.start]]
label = "Launch an agent"
cmd = "llmman launch claude --model qwen3.8"

[[extra.groups]]
title = "Start here"
items = [
  { name = "Troubleshooting", url = "https://github.com/llmmanorg/llmman/blob/main/docs/troubleshooting.md", desc = "When the first run goes wrong: symptoms, causes and fixes" },
  { name = "The background server", url = "https://github.com/llmmanorg/llmman/blob/main/docs/server.md", desc = "Checking its version, stopping, restarting, upgrading and logs" },
  { name = "Air-gapped / offline", url = "https://github.com/llmmanorg/llmman/blob/main/docs/air-gapped.md", desc = "Running llmman on a machine with no internet" },
  { name = "Uninstall", url = "https://github.com/llmmanorg/llmman/blob/main/docs/uninstall.md", desc = "Free disk space or uninstall llmman and optionally remove its models" },
  { name = "Python examples", url = "https://github.com/llmmanorg/llmman/tree/main/examples/python/", desc = "Chat, streaming, tool calls and embeddings with the OpenAI client" },
]

[[extra.groups]]
title = "Agents and providers"
items = [
  { name = "Hosted providers", url = "https://github.com/llmmanorg/llmman/blob/main/docs/providers.md", desc = "API keys, and which integrations can use them" },
  { name = "VS Code", url = "https://github.com/llmmanorg/llmman/blob/main/docs/editors/vscode.md", desc = "Pointing VS Code's own chat and agent at llmman serve" },
  { name = "Sandboxes", url = "https://github.com/llmmanorg/llmman/blob/main/docs/sandbox.md", desc = "launch --sandbox: what each sandbox shares and how it reaches the daemon" },
  { name = "Optimizers", url = "https://github.com/llmmanorg/llmman/blob/main/docs/optimizers.md", desc = "launch --optimizer: what none, tk, cvmn and hdrm do, what tk filters, and their limits" },
  { name = "Web search", url = "https://github.com/llmmanorg/llmman/blob/main/docs/web-search.md", desc = "Web search for agents on local models, through a search service you choose" },
  { name = "Android", url = "https://github.com/llmmanorg/llmman/blob/main/docs/android.md", desc = "The Android app: install, what runs on the phone, building the APK" },
]

[[extra.groups]]
title = "Engines and hardware"
items = [
  { name = "Backends", url = "https://github.com/llmmanorg/llmman/blob/main/docs/backends.md", desc = "llama.cpp, vLLM, SGLang, MLX, containers, and building from source" },
  { name = "Intel and integrated GPUs", url = "https://github.com/llmmanorg/llmman/blob/main/docs/intel-gpu.md", desc = "Discrete Intel Arc and integrated GPUs (Intel or AMD) through Vulkan" },
  { name = "Windows WSL2", url = "https://github.com/llmmanorg/llmman/blob/main/docs/wsl.md", desc = "Run llmman on Windows with WSL2 and an NVIDIA GPU" },
  { name = "Tuning", url = "https://github.com/llmmanorg/llmman/blob/main/docs/tuning.md", desc = "llmman tune: the fastest engine settings for a model on this machine, and sharing them" },
  { name = "Benchmarks", url = "https://github.com/llmmanorg/llmman/blob/main/docs/bench.md", desc = "llmman-bench: the agent workload, and comparing engines fairly" },
]

[[extra.groups]]
title = "Servers and clusters"
items = [
  { name = "Aggregation", url = "https://github.com/llmmanorg/llmman/blob/main/docs/aggregation.md", desc = "Pooling several machines into one endpoint" },
  { name = "Compose", url = "https://github.com/llmmanorg/llmman/blob/main/docs/compose.md", desc = "Compose deployment behind a gateway, with persistent model storage" },
  { name = "Kubernetes", url = "https://github.com/llmmanorg/llmman/blob/main/docs/kubernetes.md", desc = "The CSI driver that mounts ModelPack models into pods, and its Helm chart" },
  { name = "llmman-hub", url = "https://github.com/llmmanorg/llmman/blob/main/docs/hub.md", desc = "The OCI and Hugging Face compatible registry, format, deduplication, scanning, signing and benchmarks" },
  { name = "SSH transfer", url = "https://github.com/llmmanorg/llmman/blob/main/docs/ssh.md", desc = "push, pull and list over ssh: command shape, protocol, trust, resume and troubleshooting" },
  { name = "Torrents", url = "https://github.com/llmmanorg/llmman/blob/main/docs/torrent.md", desc = "Pulling from a magnet link or .torrent file: storage name, resume, safety and privacy settings" },
  { name = "Verification", url = "https://github.com/llmmanorg/llmman/blob/main/docs/verification.md", desc = "Signing models and pull-time trust policy" },
]

[[extra.groups]]
title = "Reference"
items = [
  { name = "Commands", url = "https://github.com/llmmanorg/llmman/blob/main/docs/commands.md", desc = "Every subcommand, one line each" },
  { name = "HTTP API", url = "https://github.com/llmmanorg/llmman/blob/main/docs/api.md", desc = "Every HTTP endpoint, and per-API notes" },
  { name = "Configuration", url = "https://github.com/llmmanorg/llmman/blob/main/docs/configuration.md", desc = "llmman.conf, llmman config, registry mirrors, environment variables, store layout" },
  { name = "Scan", url = "https://github.com/llmmanorg/llmman/blob/main/docs/scan.md", desc = "llmman scan: every finding ID, what it checks, and its limits" },
  { name = "Metrics", url = "https://github.com/llmmanorg/llmman/blob/main/docs/metrics.md", desc = "The Prometheus /metrics families" },
  { name = "Library layer", url = "https://github.com/llmmanorg/llmman/blob/main/docs/library.md", desc = "The gateway feature: extension points, and how to add a dialect or a wire" },
]
+++

Every guide lives in the [llmman repository on GitHub](https://github.com/llmmanorg/llmman/tree/main/docs) so this page never drifts out of date.
