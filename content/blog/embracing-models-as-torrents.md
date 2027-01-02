+++
title = "Embracing models as torrents"
description = "llmman can now pull a model from a magnet link or a .torrent file and store it as a normal ModelPack. We pulled Mistral's 63.3 GB Nano preview that way and show what lands on disk."
date = 2026-12-22

[taxonomies]
tags = ["torrent", "pull", "modelpack", "mistral", "vllm"]
+++

Mistral shared the weights of its Mistral 5 Nano preview as a torrent link.
llmman can now take a link like that and turn it into a normal local model.
One command pulled 63.3 GB, checked every piece and stored the result.

<video controls preload="metadata" width="1280" height="720" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-embracing-models-as-torrents/pull.mp4"></video>

*`llmman pull` on the Nano magnet link, then `llmman list`. The clip is 53 seconds. The pull took 52 minutes and is played at 100 times speed.*

<!-- more -->

## Quickstart

```sh
llmman pull 'magnet:?xt=urn:btih:2300356313d680587c85537f8f58f04e8ef73f67&dn=NemoChonk.2026.Nano.95BA7B.MXFP4-MiSTRAL&tr=udp%3A%2F%2Ftracker.opentrackr.org%3A1337%2Fannounce'
```

Quote the link, because it contains `&` and `?`. llmman also takes the URL of
a `.torrent` file and a path to one:

```sh
llmman pull https://host/path/model.torrent
llmman pull /absolute/path/model.torrent
```

The model is stored and listed as
`torrent://2300356313d680587c85537f8f58f04e8ef73f67/NemoChonk.2026.Nano.95BA7B.MXFP4-MiSTRAL`.
`run`, `serve` and `launch` accept the same references. So do the daemon's
`/api/pull` and the web UI's search box.

## Why torrents

On 17 December 2026 Mistral published the Mistral 5 Nano and Flash previews
(see the [announcement](https://mistral.ai/news/mistral-5/)). The weights were
shared as torrent links. Nano has 95B parameters, 7B of them active.

A swarm does not depend on one host. Any peer that has the files can send them,
and every piece is checked against the hashes in the torrent, so it does not
matter which peer sent it. Without llmman you would use a torrent client and
then place the files yourself. Now the pull does both, and the result sits in
the same store as every other model.

## How the model is stored

llmman's store is an OCI image layout, and a pulled model in it is a
[CNCF ModelPack](https://github.com/modelpack/model-spec). A torrent is no
exception. The default location is `~/.local/share/llmman/store` on Linux and
macOS and `%LOCALAPPDATA%\llmman\store` on Windows.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-embracing-models-as-torrents/modelpack-layout.png" alt="a diagram from a magnet link through llmman pull to one blob per file in the model store, next to the manifest with its seven layers" width="1280" height="720" loading="lazy">

*From a magnet link to a ModelPack on disk.*

Here is the top level of a store that holds only this model, with the Nano
numbers:

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-embracing-models-as-torrents/still-b.png" alt="a terminal listing the store: ls -A, the oci-layout file, blob sizes from du -h and the manifest reference path" width="1280" height="720" loading="lazy">

*The store on disk. `~/models` is the store directory here.*

- `oci-layout` holds `{"imageLayoutVersion":"1.0.0"}`.
- `blobs/sha256/` holds 9 blobs: the manifest (2031 bytes), the config (609
  bytes) and one blob per model file. Each is named by its SHA-256. `du -h`
  shows three blobs of 4.0K, then 5.0M, 32M, 3.1G and three of 19G.
- `manifests-v2/` holds one small JSON file per model name. Here it is
  `manifests-v2/~/torrent%3A/~/2300356313d680587c85537f8f58f04e8ef73f67/`
  followed by the percent-encoded name. The file holds a descriptor that points
  at the manifest by digest.
- `.ref.lock` is a lock file. There is no `index.json`.

The torrent holds 8 files. llmman stores 7 and skips the release's `.nfo` file.
The manifest has one layer for each stored file. Its artifact type is
`application/vnd.cncf.model.manifest.v1+json`, its config has the type
`application/vnd.cncf.model.config.v1+json`, and every layer carries the
annotation `org.cncf.model.filepath` with the original file name.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-embracing-models-as-torrents/still-c.png" alt="a terminal showing jq output of the manifest: the media type and artifact type, seven layers with media type, size and file path, and the config descriptor" width="1280" height="720" loading="lazy">

*The manifest read with `jq`.*

The four weight shards use `application/vnd.cncf.model.weight.v1.raw`. The
index file, `params.json` and `tekken.json` use
`application/vnd.cncf.model.weight.config.v1.raw`. Shortened, the manifest
looks like this:

```json
{
  "schemaVersion": 2,
  "mediaType": "application/vnd.oci.image.manifest.v1+json",
  "artifactType": "application/vnd.cncf.model.manifest.v1+json",
  "config": {
    "mediaType": "application/vnd.cncf.model.config.v1+json",
    "digest": "sha256:c0fdceeae06fba99274fb7b68a1e067be9fd45e11f40981078d462b5278a39e7",
    "size": 609
  },
  "layers": [
    {
      "mediaType": "application/vnd.cncf.model.weight.v1.raw",
      "digest": "sha256:f7a6ffbcbe96242076b318ede8d13e9e38564722a32408d8518a8120ba25ba3e",
      "size": 19998636842,
      "annotations": {
        "org.cncf.model.filepath": "consolidated-00001-of-00004.safetensors"
      }
    },
    // ... shards 2 to 4 and consolidated.safetensors.index.json, cut here
    {
      "mediaType": "application/vnd.cncf.model.weight.config.v1.raw",
      "digest": "sha256:71eac6d54e6636845b090254b840e7950992e0be5ff4a0fe0ef5e8fa03b4a297",
      "size": 3908,
      "annotations": {
        "org.cncf.model.filepath": "params.json"
      }
    }
    // ... tekken.json, cut here
  ],
  "annotations": {
    "ai.model.repo": "NemoChonk.2026.Nano.95BA7B.MXFP4-MiSTRAL"
  }
}
```

The config blob is small. It says `"format": "safetensors"` and lists the digests
of the 7 layers, in order, under `modelfs.diffIds`.

While a pull runs, llmman downloads the files to
`blobs/tmp/torrent-<info hash>/data/`, next to the blob store. When a file is
whole, llmman names it by its SHA-256 and renames it into `blobs/sha256/`. We
checked this in the code: a rename moves the file, so a multi-gigabyte file is
written once and never copied. After a successful pull only an empty lock file
is left in `blobs/tmp/`.

If a pull stops, the staging directory stays. The next pull of the same torrent
checks what is there against the piece hashes and fetches only the rest.

What this buys you: nothing special to learn. `list`, `show`, `run`, `serve`,
`scan` and `rm` read the manifest, not the torrent. They treat the model like
one from a registry or Hugging Face. The format is not llmman's own either, so
other tools that read ModelPack can read the layout. For more on that, see
[Mirror Hugging Face models into any OCI registry](@/blog/mirror-hugging-face-models-into-any-oci-registry.md).

## What a torrent proves

BitTorrent checks every piece against the hashes in the torrent's metadata, and
a piece that fails the check is not kept. So a finished torrent proves that the
bytes match the info hash in the link. It does not prove who made them. Whoever
made the link chose the files.

That is why we compared the result with the publisher's own copy. The size and
SHA-256 of all 7 stored files equal the files in the Hugging Face repository
`mistralai/NemoChonk-Nano-95B-A7B-Preview`. For the 4 shards and `tekken.json`
we used the object ids that Hugging Face lists. `params.json` and the index file
are small, so we downloaded and hashed them. Because llmman names every blob by
its SHA-256, the comparison is the blob's file name against the publisher's
hash.

We pulled the link three times, twice on an earlier build and once for the
clip. All three runs produced the same manifest digest, `sha256:19b491c0c0cf...`.

<img src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-embracing-models-as-torrents/still-a.png" alt="a terminal showing llmman show for the Nano model: digest, size 63.3 GB, safetensors format, 72 layers, context length 1048576 and the ai.model.repo label" width="1280" height="720" loading="lazy">

*`llmman show` on the stored model. It reads `params.json`.*

The second pull of the same link is a cache hit. It returned in 0.03 seconds
and made no network connection.

llmman's signature checks do not cover a torrent, because there is no signature
to find. With `sources = "deny"` in `[verify]` and the mode set to `enforce`, a
torrent is refused, as `s3://` is. See [Verify the model, not the hub](@/blog/verify-the-model-not-the-hub.md)
for what the checks do cover. You can also run `llmman scan` on the stored
model. It reads the files without running anything. See
[Scan models for hidden malware before you run them](@/blog/scan-models-for-hidden-malware.md).
This post does not show a scan.

## Privacy and seeding

Peers and trackers see your IP address. That is how BitTorrent works. A tracker
or any peer in the swarm learns the address you connect from, and what you are
downloading. Use a VPN if that matters to you.

By default llmman accepts no inbound connections and stops sharing the moment
the download ends. It does connect out to peers, and while it downloads it sends
them the pieces it already has, as BitTorrent clients do. It sends no multicast
announcements on the local network.

To change that, edit the `[torrent]` table in `llmman.conf`:

```toml
[torrent]
listen = "on"     # accept peers on a free TCP port; or a port number
seed   = "600"    # then keep sharing for 600 seconds after each download
dht    = "on"     # look peers up in the DHT (the default)
```

`LLMMAN_TORRENT_LISTEN`, `LLMMAN_TORRENT_SEED` and `LLMMAN_TORRENT_DHT` override
the file. `seed` needs `listen`. llmman does not open a port on your router. With
`listen` off, the DHT does not announce that you have the files. Set
`dht = "off"` for tracker-only lookups.

## Running a torrent-pulled model

Mistral's torrent holds its native checkpoint layout, not the Hugging Face one:
four `consolidated-0000N-of-00004.safetensors` shards, an index file,
`params.json` and `tekken.json`. There is no `config.json`.

llmman recognises this layout by its files: a root `params.json`, consolidated
weights and no `config.json`. The name of the model or the source does not
matter. Only vLLM loads it, and llmman starts vLLM with
`--tokenizer-mode mistral --config-format mistral --load-format mistral`. It
passes no tool-call or reasoning parser for this layout. On vLLM 0.33.0 with
`mistral_common` 1.13.0 they made every chat request fail. The backends docs in
the pull request show how to turn them on with `LLMMAN_VLLM_ARGS`.

The layout is not rare. On 19 December 2026 we counted that 61 of the 88 model
repositories under `mistralai` on Hugging Face ship it, and several have no
`config.json` at all. So the support helps Hugging Face pulls too.

Now the honest part. We did not run the 63.3 GB Nano model. We tried twice on an
NVIDIA GB10 machine. vLLM 0.33.0 stops at config validation, because it does
not support the model's activation quantization scheme. With the publisher's own
vLLM tree, the config is accepted and start-up stops at a kernel that does not
support that GPU. Both stops are in vLLM. So we cannot say that llmman runs
Nano.

What we did run end to end is `mistralai/Ministral-3-3B-Instruct-2512`, an
official small model under Apache-2.0 in the same native layout. We made a
torrent of its three native files and seeded it on the same machine, on the
loopback interface only, with no tracker and no DHT. The files are
`consolidated.safetensors` (4672089108 bytes), `params.json` (1183 bytes) and
`tekken.json` (16753784 bytes). All three stored files equal the Hugging Face
repository by size and SHA-256.

<video controls preload="metadata" width="1280" height="720" src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-embracing-models-as-torrents/pull-and-run.mp4"></video>

*Pull the seeded torrent (88 seconds, played at 8 times speed), then two `llmman run` prompts. The first waits 391 seconds and is played at 40 times speed. The second is at real speed.*

The magnet link in that clip names a peer with `x.pe=127.0.0.1:17951`. It works
only on that machine. It is what we typed, not a link for you to use. The seeder
was on the same machine, so the 88 seconds say nothing about a real swarm.

The first `llmman run` answered after 391 seconds. That is a cold start of the
vLLM container (image `vllm/vllm-openai`, vLLM 0.33.0) on the GB10, and the clip
shows a spinner while it waits. The second prompt answered in about a second.
The answers in the clip are the model's own words, unedited.

## What we did not test

- Running the Nano model, as above.
- Tool calling or reasoning output for native-layout models. llmman does not
  pass those vLLM arguments by default.
- Pull speed on any other network or machine. The 52 minutes, about 20 MB per
  second, are one pull from the public swarm.
- Seeding to other peers over the internet. We tested it on loopback only.
- The web UI. Its search box takes the same references, but we did not record
  it.

## What you need

Disk space for the model: 63.3 GB for Nano. To run a model in the native layout
you also need vLLM, either in a container or first on your `PATH`. We did not
get Nano running, so we will not say what machine it needs.

The feature is in llmman pull request
[llmmanorg/llmman#1037](https://github.com/llmmanorg/llmman/pull/1037). It is
not merged and not in a release yet. We checked every claim in this post against
the docs and code of that pull request at commit 32d01e83.

## Try it

Until it ships you can build the branch. The backends docs describe building
from source with `cargo build --release`, which needs Rust and Go:

```sh
git clone https://github.com/llmmanorg/llmman
cd llmman
git fetch origin pull/1037/head:torrent
git checkout torrent
cargo build --release
./target/release/llmman pull 'magnet:?xt=urn:btih:<info hash>&dn=<name>'
```

Replace the link with one you trust. Then compare the result with the
publisher's hashes, as above.

Questions and bug reports are welcome at
[github.com/llmmanorg/llmman](https://github.com/llmmanorg/llmman).
