# AURELUX BRANDS

A premium dark-themed brand and digital studio website with an integrated AURELUX AI chat experience.

## Features
- Responsive landing page for desktop and mobile
- Brand studio, capabilities, and approach sections
- Integrated AI chat panel
- On-device inference using WebLLM and WebGPU
- Conversation history stored locally in the visitor's browser
- No paid API key or subscription required for local model mode

## Run locally
Serve this directory with a static web server (ES modules will not work reliably from a file:// URL):

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## AI model and cost
The assistant uses WebLLM with the Llama 3.2 1B Instruct quantized model. First use downloads model data into the browser cache. This can consume substantial bandwidth, storage, and device memory. It requires WebGPU support; compatibility and performance vary. Local inference uses the visitor's hardware. This avoids a paid API key, but cannot promise unlimited hosted AI, because free hosted inference services impose usage limits.

## Deployment
Static site. Publish the repository root with GitHub Pages, Cloudflare Pages, or another static host. Use HTTPS for browser AI support.

## Next steps
- Verify deployment and WebGPU model loading on target Android and desktop devices.
- Add a verified contact/intake workflow and actual business contact details.
- Add document and image understanding using suitable browser-side models and storage.
- Add conversation export and clear-history controls.
