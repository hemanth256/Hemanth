# V Hemanth’s engineering portfolio

A light, responsive multi-page site for hardware, robotics and sensing projects. The assembled site is in `dist/`. Each project has its own HTML document, title and direct URL. The résumé is linked from About.


## How Orbit answers

Orbit uses the current project, a six-turn tab-local history and the portfolio records. The immediate portfolio guide supports follow-ups, comparisons, project recommendations and plain-language explanations. Project links accompany its answers. An animated thinking indicator respects the device’s reduced-motion setting.

Where an English browser language model is already installed and available through the Prompt API, Orbit uses it to compose replies. Elsewhere, visitors may choose **Enable on-device AI** to download the quantized Qwen2.5-0.5B-Instruct language model. Transformers.js 3.7.3 loads it in a WebAssembly worker. Model files and runtime assets are fetched on demand from Hugging Face and jsDelivr and are separate from this ZIP. The initial download is several hundred MB. Memory, browser capabilities, content policies and network access affect availability and speed. The built-in guide works during download and if inference fails. Conversations are stored in sessionStorage for this tab. No model API key is required.

If deploying under a custom Content Security Policy, allow the worker, WebAssembly execution and the model/runtime download origins. The guide remains available offline once the static assets are available locally.

## Enquiry forms

The three enquiry forms use FormSubmit to send to the address configured in `dist/contact.js`. A first submission triggers the provider’s confirmation email. Confirm inbox ownership before relying on delivery. The UI reports submission errors and offers a populated email-app fallback. If changing the public contact address, also update the footer and Orbit’s contact answers.



