<p align="center">
  <img src=".github/assets/kennembed-mark.svg" width="160" height="160" alt="Kennembed logo">
</p>

<h1 align="center">Kennembed</h1>

<p align="center">
  <a href="go.mod"><img src="https://img.shields.io/github/go-mod/go-version/kenn-io/kennembed?logo=go&amp;label=Go&amp;color=00ADD8" alt="Go version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache 2.0"></a>
  <a href="https://github.com/kenn-io/kit/blob/main/docs/kennembed.md"><img src="https://img.shields.io/badge/Docs-Server_guide-blue" alt="Docs"></a>
  <a href="https://discord.gg/fDnmxB8Wkq"><img src="https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&amp;logoColor=white" alt="Discord"></a>
</p>

<p align="center">
  <a href="https://github.com/kenn-io/kit/blob/main/docs/kennembed.md">Setup Guide</a> ·
  <a href="openapi.json">HTTP Contract</a> ·
  <a href="https://github.com/kenn-io/kit/blob/main/docs/embedding-models.md">Model Comparison</a>
</p>

**A local server that turns text, images and faces into embeddings for search.**

Kennembed runs embedding models on your own computer and serves them over a
loopback HTTP API. Text runs on llama.cpp with Metal, Vulkan, CUDA or CPU. ONNX
Runtime handles image and face embeddings. Kennembed can also describe photos
and read the text in them, using llama.cpp. Installed models work offline.

## What you can do

- **Embed text with the model you choose.** Name a Hugging Face GGUF, a local
  GGUF file or a model from Ollama's store in a request to `/v1/embeddings`.
  See the [model comparison](https://github.com/kenn-io/kit/blob/main/docs/embedding-models.md).
- **Search photos with words.** Send text and JPEG previews to `/v1/embed`
  with a paired model so both can go in one index. See
  [paired models](https://github.com/kenn-io/kit/blob/main/docs/kennembed.md#paired-text-and-image-models).
- **Compare faces.** Send an image and face boxes to `/v1/faces` and get a
  vector for each face it finds. See
  [face vectors](https://github.com/kenn-io/kit/blob/main/docs/kennembed.md#face-vectors).
- **Describe photos and read screenshots.** Send an image to
  `/v1/chat/completions`. See [Read images](#read-images).
- **Share one server.** Let apps on your other computers use the one with the
  GPU, through Tailscale Serve and with an API key. See
  [Share one server with other computers](docs/how-to/share-server.md).
- **Embed it in Go.** Import `github.com/kenn-io/kennembed/embedserver` to run
  the server from your own application.

## Install

Apps built with [Kit](https://github.com/kenn-io/kit) can install and find
Kennembed for you. The
[installation guide](https://github.com/kenn-io/kit/blob/main/docs/kennembed.md)
covers setup, offline machines and GPU packs. Kit currently
installs v0.3.0, which can't read images or require an API key. For those,
[build from source](#build-from-source).

## Read images

Two readers answer requests to `/v1/chat/completions`. Download either one ahead
of time:

```sh
kennembed --resolve-model Qwen/Qwen3-VL-2B-Instruct-GGUF:Q8_0
kennembed --resolve-model ggml-org/GLM-OCR-GGUF:Q8_0
```

| Reader | Use it for | Largest image |
| --- | --- | --- |
| Qwen3-VL 2B | Descriptions and visible text in photos | 20 MiB, 4,194,304 pixels and 4,096 pixels per side |
| GLM-OCR | Screenshot text, with the prompt `Text Recognition:` | 20 MiB and 8,192 pixels per side |

Send one inline JPEG or PNG per request. Both readers shrink large images and
may miss small text. The first GLM-OCR download is about 1.4 GB.

Responses default to 1,024 output tokens. Set `max_completion_tokens` for longer
results and check `finish_reason` for `length`, which indicates truncation.

## Models in memory

By default, one text model, image reader, or text/image pair stays loaded at a
time. While a photo is being read, embedding requests get a 429 "busy" response,
and alternating a reader with embeddings reloads a model each time. Use
`--max-resident-models 2` to keep an embedding model and one image reader loaded
together. With Qwen3-VL, this uses about 2.3 GB more memory.

## Kennembed and Kit

Kennembed was extracted from [Kit](https://github.com/kenn-io/kit/tree/500523f70281e9728953af921b9f71517464a689/kennembed).
It shares the protocol 2 runtime directory, configuration and model caches.
Kit still provides the Go client, installer and discovery packages.

## Build from source

Use the Go version in go.mod, Python 3 and a C++ compiler. Stage the verified
runtime libraries and build the executable into the same directory.

```sh
python3 .github/scripts/stage-onnx.py --output .local/bundle
go build -o .local/bundle/kennembed ./cmd/kennembed
.local/bundle/kennembed
```

Run `go test ./...` for the portable tests. For native parity, set
`KIT_EMBED_TEST_DIR` to a fixture directory, run
`go run .github/scripts/stage-embed-test.go` and set `KIT_EMBED_TEST_LIBRARY`
to the library path printed by the staging script.

Release tags use `vX.Y.Z`. The workflow packages five platform archives,
checks native inference and publishes checksums and installer pins for Kit.
