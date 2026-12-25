<p align="center"><img src="assets/banner.svg" alt="Crisp-Sun-0.8B for Agent Control by Sour Sun" width="100%"></p>

<p align="center"><a href="#get-started">Get started</a> · <a href="#whats-inside">What's inside</a> · <a href="#speed">Speed</a> · <a href="#credit-and-licence">Credit</a></p>

Crisp is the small, quick option in Agent Control. The goal: you ask for something, it looks at what is on screen and does it one step at a time. It runs on your own machine.

## Get started

1. Get the two files below from [Releases](../../releases/latest) (originally from [Unsloth's GGUF page](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF)).
2. Start them with [llama.cpp](https://github.com/ggml-org/llama.cpp):

```sh
llama-server -m Qwen3.5-0.8B-Q4_K_M.gguf --mmproj mmproj-F16.gguf
```

3. Setup inside Agent Control, where you will pick **Crisp-Sun-0.8B**, is on the way.

## What's inside

| File | What it is | Size |
|---|---|---|
| `Qwen3.5-0.8B-Q4_K_M.gguf` | the model, 4-bit (Q4_K_M) | 533 MB |
| `mmproj-F16.gguf` | lets it read screenshots | 205 MB |

<img src="assets/important.svg" width="830" alt="Important. This is a small model. Expect wrong clicks, give it short, single tasks, and watch what it does. Do not use it for anything you cannot undo.">

## Speed

To be measured. We will post numbers with the PC they were measured on.

## Credit and licence

Crisp-Sun-0.8B is **[Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B)** by the Qwen team, in the Q4_K_M GGUF made by **[Unsloth](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF)**. We did **not** train, fine-tune or change the weights. What Sour Sun is adding is the prompts and the harness around it.

The model is licensed under [Apache 2.0](https://huggingface.co/Qwen/Qwen3.5-0.8B/blob/main/LICENSE).
