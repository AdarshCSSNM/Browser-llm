# Browser LLM

A single-page web app that runs a small large language model (LLM) entirely in the browser using WebGPU — no backend server and no API key in the code.

**Live demo:** https://browser-llm-self.vercel.app

**GitHub Pages:** https://adarsh-ai-dev.github.io/Browser-llm/ — live after enabling **Settings > Pages > Source: GitHub Actions** in this repository (and merging the Pages workflow to `main`). Until then, use the Vercel demo above.

## What it does

- Checks whether WebGPU is available in your browser and shows setup hints if it is not.
- Downloads and loads the model in the browser, with a progress bar and status messages.
- Lets you type a prompt and streams the model's reply token-by-token into the page.
- Provides a **Delete Cached Model** button to clear the model from the browser's Cache Storage.

## How it works

The whole app is one file, [`index.html`](index.html), with inline CSS and a vanilla JavaScript ES module. There is no build step.

1. It imports `CreateMLCEngine` from [`@mlc-ai/web-llm`](https://github.com/mlc-ai/web-llm) (WebLLM) via the `esm.run` CDN.
2. On **Load Model**, it verifies a WebGPU adapter is available, then creates an engine for the model `Qwen2.5-0.5B-Instruct-q4f16_1-MLC` (a 0.5B-parameter Qwen2.5 Instruct model, quantized for in-browser use). Download progress is reported through WebLLM's init progress callback.
3. On **Send**, it calls the engine's chat completions API with streaming enabled and appends each chunk to the output area as it arrives.

Because inference runs locally in the browser, prompts are processed on your own device rather than sent to a chat API. An internet connection is still needed on first load to fetch the WebLLM library and the model files; the model is then cached by the browser.

## Requirements

- A browser with **WebGPU** support and an available GPU adapter. There is no CPU fallback in this app — if WebGPU is unavailable, the model will not load.
- A **secure context**: serve the page over `https://` or from `localhost`.
- Hardware acceleration enabled in the browser. As noted in the app's own help text, in Chrome/Brave you may also need to check `chrome://flags/#enable-unsafe-webgpu` (or `brave://flags`) if WebGPU is not active.
- Enough free disk/cache space and memory for the model download, and patience on first load while it downloads.

## Run it locally

No dependencies to install. Clone the repo and serve the folder with any static file server, for example:

```bash
git clone https://github.com/adarsh-ai-dev/Browser-llm.git
cd Browser-llm
python3 -m http.server 8000
```

Then open http://localhost:8000 in a WebGPU-capable browser, click **Load Model**, wait for "Model ready.", type a prompt, and click **Send**.

## Tech used

- HTML, CSS, and vanilla JavaScript (ES modules) — single `index.html`, no framework or bundler
- [WebLLM](https://github.com/mlc-ai/web-llm) (`@mlc-ai/web-llm`) for in-browser LLM inference
- WebGPU for GPU-accelerated inference
- Model: `Qwen2.5-0.5B-Instruct-q4f16_1-MLC`
- Browser Cache Storage for the cached model

## Limitations

- **Small model:** a 0.5B-parameter quantized model is fast and light enough for the browser, but its answer quality, reasoning, and context handling are well below larger or cloud-hosted models. Expect short, simple answers and occasional mistakes.
- **WebGPU only:** no CPU fallback; unsupported browsers/GPUs cannot run it.
- **Single-turn:** each send submits only the current prompt — there is no conversation history, system-prompt setting, or generation controls (temperature, max tokens, etc.) in the UI.
- **First-load cost:** the library and model must be downloaded before first use; load time and generation speed depend on your network, GPU, and browser.
- **Cache deletion is broad:** the delete button removes cache buckets matching WebLLM/the model, but if none match it falls back to deleting all Cache Storage buckets for the site's origin.

## Author

**Adarsh Suvarna** — Diploma in Computer Science (2025), Moodbidri/Mangaluru, Karnataka, India.

- Portfolio: https://adarsh-ai-dev.vercel.app
- GitHub: https://github.com/adarsh-ai-dev
