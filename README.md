# Awesome Image Generation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

![Abstract illustration of AI image generation systems](assets/readme-hero.png)

A curated list of AI image generation APIs, SDKs, and production-ready tools. Focused on services developers can integrate today.

Maintained by [Backblaze](https://www.backblaze.com).

### Related Lists

- [Awesome Audio Generation](https://github.com/backblaze-labs/awesome-audio-generation)
- [Awesome Video Generation](https://github.com/backblaze-labs/awesome-video-generation)
- [Awesome ML Data Pipelines](https://github.com/backblaze-labs/awesome-ml-data-pipelines)
- [Awesome Multimodal Data](https://github.com/backblaze-labs/awesome-multimodal-data)
- [Awesome Agent Infrastructure](https://github.com/backblaze-labs/awesome-agent-infrastructure)
- [Awesome Physical AI](https://github.com/backblaze-labs/awesome-physical-ai)

## Contents

- [Text-to-Image APIs](#text-to-image-apis)
- [Open Source Models](#open-source-models)
- [Open Source Frameworks and UIs](#open-source-frameworks-and-uis)
- [Image Editing and Enhancement](#image-editing-and-enhancement)
- [SDKs and Developer Tooling](#sdks-and-developer-tooling)
- [GPU Cloud Providers](#gpu-cloud-providers)
- [Image Storage and Delivery](#image-storage-and-delivery)
- [Evaluation and Observability](#evaluation-and-observability)
- [Templates and Example Projects](#templates-and-example-projects)

---

## Text-to-Image APIs

> Commercial image-generation APIs with hosted inference and developer SDKs.

- **[Adobe Firefly API](https://developer.adobe.com/firefly-services/)** – Image generation, editing, Photoshop automation, and Lightroom operations. Part of Firefly Services platform. [Docs](https://developer.adobe.com/firefly-services/docs/firefly-api/) | SDK: TypeScript
- **[Amazon Titan Image Generator](https://aws.amazon.com/bedrock/)** – Text-to-image via AWS Bedrock. Image conditioning, color palette guidance, background removal, and variations. [Docs](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-image-models.html) | SDK: Python, Java, PHP
- **[Black Forest Labs (FLUX Pro)](https://bfl.ai)** – FLUX 1.1 Pro and FLUX.2 (32B params) via REST API. From the creators of FLUX and Stable Diffusion. Also on Replicate, fal.ai, Together AI. [Docs](https://docs.bfl.ml/quick_start/introduction)
- **[fal.ai](https://fal.ai)** – Serverless inference hosting 1000+ image models. Fastest diffusion inference engine. Hosts FLUX, SD, and more. SOC 2 compliant. [Docs](https://docs.fal.ai/model-apis) | SDK: Python, JavaScript
- **[Google Gemini Image API](https://ai.google.dev/gemini-api/docs/image-generation)** – Native image generation via Gemini models (gemini-2.5-flash-image, gemini-3.1-flash-image-preview). Text-to-image, editing, multi-turn. Python/JS/Go/Java SDKs. Free tier via AI Studio. [Docs](https://ai.google.dev/gemini-api/docs) | SDK: Python, JavaScript, Go, Java
- **[Google Imagen (Vertex AI)](https://cloud.google.com/vertex-ai)** – Imagen 4 via Vertex AI. Text-to-image, editing, outpainting, inpainting, customization. [Docs](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/image/overview) | SDK: Python, Node
- **[Ideogram](https://ideogram.ai)** – Known for high-quality text rendering in images. Ideogram 3.0 supports generation, remix, edit, and character reference. OpenAI-compatible interface. [Docs](https://developer.ideogram.ai)
- **[Leonardo AI](https://leonardo.ai/api)** – Text-to-image, image-to-image, and image-to-video. Webhooks, LoRA models, and "Get API Code" export from web UI. [Docs](https://docs.leonardo.ai/docs/getting-started) | SDK: [TypeScript](https://github.com/Leonardo-Interactive/leonardo-ts-sdk), [Python](https://pypi.org/project/Leonardo-Ai-SDK/)
- **[Magic Hour](https://magichour.ai/api)** – Hosted REST API for image generation, prompt-based image editing, face swaps, and upscaling, with asynchronous jobs and output downloads. [Docs](https://docs.magichour.ai/get-started/quick-start) | SDK: [Python](https://github.com/magichourhq/magic-hour-python), [TypeScript](https://github.com/magichourhq/magic-hour-node)
- **[Midjourney](https://www.midjourney.com)** – Official API released late 2025. Enterprise/Pro plan holders only; no public self-service access. [Docs](https://docs.midjourney.com)
- **[Minglyph](https://minglyph.com/)** – Workspace-scoped REST API for generating static word-art images from exact text, a meaning, and a visual-style brief. [Docs](https://minglyph.com/docs/api)
- **[MiniMax Image API](https://platform.minimax.io/docs/guides/image-generation)** – Text-to-image and image-to-image REST API from MiniMax. image-01 model supports subject reference images, configurable aspect ratios, and batch generation up to 9 images per request. [Docs](https://platform.minimax.io/docs/guides/image-generation)
- **[ModelsLab](https://modelslab.com)** – REST API for 10k+ image models including FLUX, SDXL, SD 1.5, LoRA fine-tunes, and community variants. Text-to-image, img2img, inpainting, ControlNet. Python, JS, PHP, Go, Dart SDKs. [Docs](https://docs.modelslab.com/image-generation) | SDK: Python, TypeScript, PHP, Go, Dart
- **[Muapi](https://muapi.ai)** – Unified API for image, video, and audio generation with an OpenAI-compatible image-generation endpoint. [Docs](https://muapi.ai/docs/image-generation)
- **[Mynth](https://mynth.io)** – REST API for text-to-image, image-to-image and background removal across a catalog of hosted image models, with video generation on the same API and a TypeScript SDK and CLI. [Docs](https://mynth.io/docs) | SDK: [TypeScript](https://www.npmjs.com/package/@mynthio/sdk)
- **[Novita AI](https://novita.ai)** – Serverless API with 200+ image models including FLUX.1 Kontext, Hunyuan Image 3, Seedream, and SD variants. Text-to-image, img2img, inpainting, ControlNet. Python and JS SDKs. [Docs](https://novita.ai/docs/api-reference/api-reference-overview) | SDK: [Python](https://github.com/novitalabs/python-sdk)
- **[OpenAI GPT Image](https://platform.openai.com/docs/guides/images)** – gpt-image-1, gpt-image-1.5, gpt-image-1-mini. Natively multimodal generation, editing, and inpainting. DALL-E 2/3 deprecated May 2026. [Docs](https://platform.openai.com/docs/api-reference/images) | SDK: Python, Node
- **[OpenPaths](https://openpaths.io)** – OpenAI-compatible model router with image-generation endpoints across multiple providers. [Docs](https://openpaths.io/docs) | SDK: Python, JavaScript
- **[Pollinations.ai](https://pollinations.ai)** – Free open-source generative AI platform. Image generation via GET endpoint (FLUX, Turbo, Kontext). Anonymous tier; register for watermark-free access and higher rate limits. [Docs](https://raw.githubusercontent.com/pollinations/pollinations/master/APIDOCS.md)
- **[PopNow](https://popnow.ai/api)** – REST API, SDKs and MCP server for image generation across hosted image, video and audio models, using asynchronous tasks. [Docs](https://popnow.ai/docs) | SDK: [TypeScript](https://www.npmjs.com/package/popnow), [Python](https://pypi.org/project/popnow/)
- **[Prodia](https://prodia.com)** – Serverless image generation API with 50+ models including FLUX.1/2, Recraft V4, and SD variants. 190ms latency for FLUX. Sync and async endpoints. JavaScript (prodia-js) and Python SDKs. [Docs](https://docs.prodia.com) | SDK: [JavaScript](https://github.com/prodialabs/prodia-js), Python
- **[Recraft AI](https://www.recraft.ai/api)** – Raster and vector image generation. V4 model (Feb 2026). Background removal, inpainting, outpainting, vectorization. OpenAI-compatible interface. [Docs](https://www.recraft.ai/docs/api-reference/getting-started)
- **[RunAPI](https://runapi.ai)** – Unified API and client SDKs for image generation models including Flux 2 and GPT Image 2. [Docs](https://runapi.ai/models/flux-2) | SDK: JavaScript, Python, Ruby, Go, Java
- **[Runware](https://runware.ai)** – Image generation API serving 400k+ models via proprietary Sonic Inference Engine. Text-to-image, inpainting, outpainting, upscaling. Pay-per-image pricing with $2 free trial. [Docs](https://runware.ai/docs/en/image-inference/introduction) | SDK: [Python](https://pypi.org/project/runware/), [JavaScript](https://github.com/Runware/sdk-js)
- **[Segmind](https://www.segmind.com)** – Serverless REST API for 150+ image and video models including FLUX, GPT Image, Imagen 4, Kling, and Wan. PixelFlow workflow builder for chaining models. Free credits on signup. [Docs](https://docs.segmind.com/readme.md)
- **[SiliconFlow](https://siliconflow.cn)** – OpenAI-compatible inference API hosting FLUX, Qwen-Image, Kolors, and other open-weight image models. Text-to-image and image editing endpoints. Free tier available. [Docs](https://docs.siliconflow.cn/en/api-reference/images/images-generations)
- **[Stability AI](https://stability.ai)** – Stable Diffusion 3.5 and Stable Image via REST API. Text-to-image, image-to-image, upscaling, inpainting. [Docs](https://platform.stability.ai/docs/api-reference)
- **[TeamoRouter](https://teamorouter.com)** – OpenAI-compatible /v1/images/generations and /v1/images/edits endpoint serving GPT Image 2 and GPT Image 2.5 (Flare and Sunburst) under one API key, billed per image; works with the OpenAI SDK by changing base_url. [Docs](https://teamorouter.com/docs/gpt-image-2.5-flare-api)
- **[UberLLM](https://uberllm.dev)** – Prepaid API with OpenAI-style /v1/images/generations and /v1/images/edits endpoints for image models such as Flux, Seedream and Nano Banana, on the same key as its text and video models; each request returns its cost. [Docs](https://uberllm.dev/docs/media)
- **[VELIN Image API](https://72agi.com)** – Async REST API for image generation with Nano Banana Pro/2 and GPT Image 2/2.5, supporting up to 14 reference images and 1K/2K/4K output, with Python, Node and curl examples. [Docs](https://72agi.com/docs.html)
- **[xAI Image Generation API](https://docs.x.ai/developers/model-capabilities/images/generation)** – grok-imagine-image model via REST API. Text-to-image and image editing. Batch up to 10 images, 1k/2k resolution. OpenAI-compatible interface. [Docs](https://docs.x.ai/developers/rest-api-reference/inference/images) | SDK: Python, JavaScript

## Open Source Models

> Open-weight image-generation models you can run locally or self-host.

- **[FLUX.1 [schnell]](https://huggingface.co/black-forest-labs/FLUX.1-schnell)** – 12B param rectified flow transformer. 1-4 step generation. Fully open for commercial use. [Docs](https://github.com/black-forest-labs/flux)
- **[FLUX.1 Kontext [dev]](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev)** – 12B param instruction-based image editing model. Edit existing images via text prompts; character/style reference without finetuning. Non-commercial license. [Docs](https://github.com/black-forest-labs/flux)
- **[DeepFloyd IF](https://github.com/deep-floyd/IF)** – Cascaded pixel-space diffusion (64px → 256px → 1024px). Strong text rendering. Zero-Shot FID 6.66 on COCO.
- **[LCM / LCM-LoRA](https://github.com/luosiallen/latent-consistency-model)** – Latent Consistency Models enabling 2-4 step generation. LCM-LoRA is a lightweight ~100MB adapter for any SDXL model. [Docs](https://huggingface.co/docs/diffusers/using-diffusers/inference_with_lcm)
- **[PixArt-Alpha / PixArt-Sigma](https://github.com/PixArt-alpha/PixArt-alpha)** – DiT-based T2I at 10.8% of SD1.5 training cost. Near-commercial quality. [Docs](https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-1024-MS)
- **[Kandinsky 3](https://github.com/ai-forever/Kandinsky-3)** – Open-source T2I from AI Forever. 2x larger U-Net and 10x larger text encoder vs v2.x. [Docs](https://huggingface.co/kandinsky-community/kandinsky-3)
- **[Chroma](https://huggingface.co/lodestones/Chroma)** – 8.9B FLUX-based open T2I model. Supports text-to-image, image-to-image, and inpainting via diffusers ChromaPipeline. Apache-2.0, designed as a finetuning base. [Docs](https://huggingface.co/docs/diffusers/en/api/pipelines/chroma)
- **[ERNIE-Image](https://github.com/baidu/ERNIE-Image)** – 8B single-stream DiT text-to-image model from Baidu. Strong text rendering for posters and infographics. Diffusers-native via ErnieImagePipeline. Turbo variant for 24GB VRAM. Apache-2.0. [Docs](https://huggingface.co/baidu/ERNIE-Image)
- **[FLUX.1 [dev]](https://huggingface.co/black-forest-labs/FLUX.1-dev)** – 12B param guidance-distilled model. High quality, competitive with closed-source. Non-commercial license.
- **[FLUX.2 [dev]](https://huggingface.co/black-forest-labs/FLUX.2-dev)** – 32B param model with generation, editing, and multi-reference combining.
- **[GLM-Image](https://github.com/zai-org/GLM-Image)** – 16B hybrid autoregressive + diffusion model from Zhipu AI. Excels at text rendering inside images. Supports T2I and I2I. Runs via GlmImagePipeline in diffusers. [Docs](https://huggingface.co/zai-org/GLM-Image)
- **[HiDream-I1](https://github.com/HiDream-ai/HiDream-I1)** – 17B sparse diffusion transformer for text-to-image. Three variants (Full, Dev, Fast). Top benchmark scores; diffusers-native via HiDreamImagePipeline. [Docs](https://huggingface.co/HiDream-ai/HiDream-I1-Full)
- **[HunyuanImage 3.0](https://github.com/Tencent-Hunyuan/HunyuanImage-3.0)** – 80B MoE T2I model from Tencent (13B params activated per token). Multimodal understanding and generation. Instruct-distilled variant released Jan 2026. Tencent Community License. [Docs](https://huggingface.co/tencent/HunyuanImage-3.0)
- **[Krea 2](https://github.com/krea-ai/krea-2)** – Open-weight image model from Krea with inference code: a RAW base checkpoint for fine-tuning and LoRA training and an 8-step Turbo checkpoint. Weights are gated on Hugging Face under the Krea 2 Community License; a hosted API also exists. [Docs](https://www.krea.ai/docs/api-reference/introduction)
- **[Lumina-Image 2.0](https://github.com/Alpha-VLLM/Lumina-Image-2.0)** – 2.6B DiT text-to-image model using Gemma-2-2B text encoder. Diffusers-native via Lumina2Pipeline. Supports fine-tuning and controllable generation. Apache-2.0. [Docs](https://huggingface.co/Alpha-VLLM/Lumina-Image-2.0)
- **[OmniGen2](https://github.com/VectorSpaceLab/OmniGen2)** – Unified T2I + instruction-based image editing model. Dual-path architecture with separate autoregressive LLM and diffusion transformer decoders. pip-installable, Apache-2.0. [Docs](https://huggingface.co/OmniGen2/OmniGen2)
- **[Playground v2.5](https://huggingface.co/playgroundai/playground-v2.5-1024px-aesthetic)** – Aesthetic-focused model fine-tuned on SDXL architecture.
- **[Qwen-Image](https://github.com/QwenLM/Qwen-Image)** – Alibaba's open-weight T2I family. Qwen-Image-2512 (text-to-image) and Qwen-Image-Edit variants. Strong text rendering including Chinese. Diffusers-native, Apache 2.0. [Docs](https://huggingface.co/Qwen/Qwen-Image-2512)
- **[SANA](https://github.com/NVlabs/Sana)** – Efficient high-resolution T2I model from NVIDIA. Linear DiT architecture with DC-AE (32x compression). Generates 4K images 20x smaller and 100x faster than Flux-12B. Diffusers-native via SanaPipeline. Apache-2.0. [Docs](https://huggingface.co/Efficient-Large-Model/SANA1.5_1.6B_1024px_diffusers)
- **[SDXL-Turbo](https://huggingface.co/stabilityai/sdxl-turbo)** – Adversarial distillation of SDXL enabling single-step generation.
- **[Stable Diffusion 1.5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5)** – 860M UNet, runs on consumer GPUs. Foundation for massive community ecosystem of LoRAs, fine-tunes, and extensions.
- **[Stable Diffusion 3.5 Large](https://huggingface.co/stabilityai/stable-diffusion-3.5-large)** – MMDiT architecture with three text encoders (including T5-XXL). Highest-quality Stability open model. [Docs](https://huggingface.co/stabilityai/stable-diffusion-3.5-large-turbo)
- **[Stable Diffusion XL (SDXL)](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0)** – Native 1024x1024. Improved text-in-image and limb generation. Base + refiner pipeline.
- **[Z-Image](https://github.com/Tongyi-MAI/Z-Image)** – 6B param T2I model family from Alibaba Tongyi-MAI. Variants include Turbo (sub-second inference), Omni-Base (gen+edit), and Edit. Diffusers-native, Apache-2.0. [Docs](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo)

## Open Source Frameworks and UIs

> Graphical and programmatic interfaces for running diffusion pipelines.

- **[AUTOMATIC1111 WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui)** – Most widely used Gradio-based SD web UI. 161k+ stars. Extensive extension ecosystem. [Docs](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki)
- **[ComfyUI](https://github.com/Comfy-Org/ComfyUI)** – Node-based graph UI and backend for diffusion models. Highly customizable, API-accessible. Supports SD, SDXL, Flux, and modern models. [Docs](https://docs.comfy.org/)
- **[Fooocus](https://github.com/lllyasviel/Fooocus)** – Midjourney-inspired SDXL UI. Prompt-only workflow, no manual parameter tweaking.
- **[InvokeAI](https://github.com/invoke-ai/InvokeAI)** – Creative engine for SD models targeting professionals. Industry-leading WebUI. [Docs](https://invoke.ai)
- **[Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge)** – Fork of AUTOMATIC1111 with improved GPU memory management and performance. Compatible with A1111 extensions.
- **[AI Toolkit (ostris)](https://github.com/ostris/ai-toolkit)** – All-in-one training suite for diffusion models. GUI and CLI. Trains FLUX.1/2, SDXL, SD 1.5, Qwen-Image, HiDream, and video models on consumer hardware.
- **[BeatDesign](https://github.com/BeatAPI/BeatDesign)** – Open-source, local-first AI media workbench with a Canvas, short-form video editor, shared Assets, and MCP control for image and video workflows.
- **[comfy-pack](https://github.com/bentoml/comfy-pack)** – Toolkit for locking, packaging, and deploying ComfyUI workflow environments. Bundles custom nodes, model hashes, and Python deps into a .cpack.zip. Serves workflows as REST APIs. [Docs](https://www.bentoml.com/blog/comfy-pack-serving-comfyui-workflows-as-apis)
- **[ComfyUI Deploy](https://github.com/BennyKok/comfyui-deploy)** – Open-source deployment platform for ComfyUI workflows. Exposes versioned REST APIs for production and staging. Supports serverless GPU backends and self-hosting on Vercel/Neon. [Docs](https://docs.comfydeploy.com/)
- **[ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager)** – Extension for ComfyUI that installs, updates, and manages 800+ custom nodes via a GUI or CLI. Auto-installed with ComfyUI Desktop. [Docs](https://registry.comfy.org)
- **[DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)** – Python diffusion engine by ModelScope. Inference and LoRA training for FLUX.1/2, Qwen-Image, Z-Image, and JoyAI-Image. Low-VRAM optimizations, ControlNet, IP-Adapter support.
- **[diffusion-pipe](https://github.com/tdrussell/diffusion-pipe)** – Pipeline-parallel training script for diffusion models across multiple GPUs. Supports FLUX.1/2, Chroma, SDXL, SD3, HiDream, Qwen-Image, Z-Image, and Hunyuan. LoRA, full fine-tuning, and multi-GPU via DeepSpeed.
- **[Fluxgym](https://github.com/cocktailpeanut/fluxgym)** – Minimal Gradio web UI for FLUX.1 LoRA training on low VRAM (12GB–20GB). Wraps Kohya scripts with automatic image resizing, HuggingFace publish, and 100% Kohya feature access via Advanced tab.
- **[kohya_ss](https://github.com/bmaltais/kohya_ss)** – Gradio-based GUI for Kohya's SD training scripts. Supports LoRA, DreamBooth, and fine-tuning for SD 1.5, SDXL, SD3, and FLUX.1.
- **[Nunchaku](https://github.com/nunchux-ai/nunchaku)** – Inference engine for 4-bit SVDQuant diffusion models such as FLUX and Qwen-Image, with ComfyUI and diffusers integration. [Docs](https://nunchaku.tech/docs/nunchaku/)
- **[Off Grid AI Desktop](https://github.com/off-grid-ai/off-grid-ai-desktop)** – Local-first Mac app that runs Stable Diffusion on-device for image generation, fully offline. Bundles a Metal-accelerated diffusion engine so prompts never leave your machine. [Docs](https://getoffgridai.co/desktop)
- **[OneTrainer](https://github.com/Nerogar/OneTrainer)** – GUI and CLI training suite for diffusion models. Supports FLUX.1/2, Chroma, SD 1.5/2/3/XL, SDXL, PixArt, HiDream, and Hunyuan Video.
- **[SD.Next](https://github.com/vladmandic/sdnext)** – Multi-platform web UI and API for diffusion models, built on diffusers. [Docs](https://github.com/vladmandic/sdnext/wiki)
- **[SimpleTuner](https://github.com/bghira/SimpleTuner)** – General fine-tuning kit for diffusion models. Supports FLUX.1/2, SDXL, SD3, and more. Multi-GPU training, aspect bucketing, embedding caching, and a web UI. AGPL-3.0.
- **[stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp)** – Diffusion model inference in pure C/C++ with no external dependencies. Runs SD 1.x/2.x/XL/3.5, FLUX.1/2, Chroma, Qwen-Image, and Z-Image. CPU/CUDA/Metal/Vulkan backends.
- **[SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI)** – Web UI and API for image generation with a ComfyUI backend, supporting multiple backends and multi-GPU setups. [Docs](https://github.com/mcmonkeyprojects/SwarmUI/tree/master/docs)
- **[vLLM-Omni](https://github.com/vllm-project/vllm-omni)** – Serving framework from the vLLM project with a diffusion engine and an OpenAI-compatible API server for image, video, and audio generation models. [Docs](https://docs.vllm.ai/projects/vllm-omni/en/latest/)
- **[xDiT](https://github.com/xdit-project/xDiT)** – Parallel inference engine for Diffusion Transformers that combines sequence, pipeline, and CFG parallelism to run image and video generation across multiple GPUs. [Docs](https://xdit-project.github.io/xDiT/)

## Image Editing and Enhancement

> Conditioning, adaptation, restoration, and upscaling tools.

- **[GFPGAN](https://github.com/TencentARC/GFPGAN)** – Face restoration from Tencent ARC. Restores facial details from degraded images. Often paired with Real-ESRGAN.
- **[Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)** – Image and video upscaler, up to 8x. Handles real-world blind super-resolution with noise/artifact removal. [Docs](https://replicate.com/nightmareai/real-esrgan)
- **[IP-Adapter](https://github.com/tencent-ailab/IP-Adapter)** – Lightweight adapter (~100MB) for image-based prompting. New cross-attention layers for image feature conditioning. [Docs](https://huggingface.co/docs/diffusers/main/en/using-diffusers/ip_adapter)
- **[chaiNNer](https://github.com/chaiNNer-org/chaiNNer)** – Node-based GUI for chaining image processing tasks. Supports PyTorch, NCNN, ONNX, and TensorRT upscaling models, background removal, and batch processing. Cross-platform with CUDA/ROCm/MPS backends.
- **[ComfyUI Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack)** – ComfyUI custom node pack for detection-based face detailing, iterative upscaling, segmentation masking, and regional sampling. FaceDetailer node is widely used for portrait refinement.
- **[comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux)** – ComfyUI custom node set for generating ControlNet hint images. Preprocessors include Canny, HED, depth estimation, pose detection, segmentation, and 20+ others. Apache-2.0.
- **[ControlNet](https://huggingface.co/docs/diffusers/main/api/pipelines/controlnet_flux)** – Precise structural control for diffusion models via edge maps, depth, pose, normals. Available for SD1.5, SDXL, and Flux. [Docs](https://github.com/Mikubill/sd-webui-controlnet)
- **[FireRed-Image-Edit](https://github.com/FireRedTeam/FireRed-Image-Edit)** – Open-weight instruction-based image editing model focused on identity consistency and multi-element fusion.
- **[Krita AI Diffusion](https://github.com/Acly/krita-ai-diffusion)** – Plugin integrating diffusion-based generation into Krita. Inpaint, outpaint, upscale, and ControlNet workflows without leaving the canvas. Uses ComfyUI as backend. Supports FLUX, SD 1.5/XL, Z-Image, and Illustrious. [Docs](https://docs.interstice.cloud/)
- **[rembg](https://github.com/danielgatis/rembg)** – Python library, CLI, and HTTP server that removes image backgrounds using U2-Net and other segmentation models.
- **[Step1X-Edit](https://github.com/stepfun-ai/Step1X-Edit)** – StepFun open-weight model for instruction-driven image editing, with inference code and weights.
- **[UpRes](https://upres.ai)** – AI image and video upscaler with a public REST API, CLI, and MCP server. Upscales photos and video toward 4K. [Docs](https://upres.ai/docs/api)
- **[Upscayl](https://github.com/upscayl/upscayl)** – Desktop GUI for AI image upscaling on Linux, macOS, and Windows. Uses Real-ESRGAN and other models; up to 16x upscale. Requires Vulkan GPU. [Docs](https://upscayl.org)

## SDKs and Developer Tooling

> Libraries and client SDKs for integrating image generation into apps.

- **[Gradio](https://www.gradio.app)** – Python library for building interactive ML demos and web UIs. Foundation for AUTOMATIC1111, Fooocus, and HuggingFace Spaces. Includes gradio-client for programmatic access. [Docs](https://github.com/gradio-app/gradio) | SDK: Python
- **[HuggingFace Diffusers](https://github.com/huggingface/diffusers)** – The canonical PyTorch library for diffusion models. SD 1.5, SDXL, SD3, Flux, ControlNet, IP-Adapter, and more. [Docs](https://huggingface.co/docs/diffusers) | SDK: Python
- **[Replicate SDK](https://github.com/replicate/replicate-python)** – Python/JS client for 50,000+ hosted ML models. Pay-per-second, no GPU management. [Docs](https://replicate.com/docs) | SDK: Python, Node
- **[fal.ai SDK](https://github.com/fal-ai/fal-js)** – Python and JS SDKs for serverless inference. Also a Vercel AI SDK provider. [Docs](https://docs.fal.ai) | SDK: Python, Node
- **[Cog](https://github.com/replicate/cog)** – Open-source tool for packaging ML models into Docker containers. Defines environment via cog.yaml, auto-generates a REST prediction API (Rust/Axum server), and deploys to Replicate or any Docker host. [Docs](https://cog.run)
- **[HuggingFace Inference Providers](https://huggingface.co/docs/inference-providers)** – Unified Python/JS client routing requests to fal, Replicate, Together, WaveSpeedAI, and others. Supports text-to-image tasks including FLUX models. Free tier; single HF token for all providers. [Docs](https://huggingface.co/docs/inference-providers/index) | SDK: Python, JavaScript
- **[OpenAI SDK](https://platform.openai.com/docs/api-reference/images)** – Official SDK for GPT Image generation and editing. client.images.generate() and client.images.edit(). SDK: Python, Node
- **[prompt-to-asset](https://github.com/MohamedAbdallah-14/prompt-to-asset)** – MCP server routing image generation prompts across 30+ models (DALL-E, Flux, Stable Diffusion, Midjourney, and more) via a unified API. SDK: Node
- **[Vercel AI SDK](https://github.com/vercel/ai)** – TypeScript toolkit with a unified generateImage API across providers including OpenAI, fal, and Replicate. [Docs](https://ai-sdk.dev)

## GPU Cloud Providers

> Serverless and on-demand GPU platforms for running image models.

- **[CloudGPU](https://cloudgpu.app)** – Per-minute GPU rental with SSH, Jupyter and ComfyUI templates, a REST API and an MCP server for creating instances and jobs. [Docs](https://cloudgpu.app/docs) | SDK: [JavaScript](https://www.npmjs.com/package/cloudgpu-mcp)
- **[fal.ai (GPU)](https://fal.ai/pricing)** – Fastest diffusion inference engine. 1000+ hosted models. [Docs](https://docs.fal.ai)
- **[Lambda Labs](https://lambdalabs.com)** – On-demand A100 and H100 GPUs. Competitive pricing (~$1.10/hr A100 80GB). [Docs](https://docs.lambdalabs.com)
- **[Modal](https://modal.com)** – Serverless Python GPU cloud. Sub-second cold starts. [Docs](https://modal.com/docs) | SDK: Python
- **[Replicate](https://replicate.com)** – Serverless model hosting for open-source image models. [Docs](https://replicate.com/docs)
- **[RunPod](https://www.runpod.io)** – GPU pods and serverless endpoints. 48% of serverless cold starts under 200ms. [Docs](https://docs.runpod.io)
- **[Together AI](https://www.together.ai)** – Inference API for 200+ open models. [Docs](https://www.together.ai/inference)
- **[WaveSpeed AI](https://wavespeed.ai)** – Serverless inference platform with 700+ image and video models. Sub-second cold starts for FLUX and other diffusion models. OpenAI-compatible REST API. [Docs](https://wavespeed.ai/docs) | SDK: Python, JavaScript

## Image Storage and Delivery

> Object stores and CDNs suited to generated-image workloads.

- **[Backblaze B2](https://www.backblaze.com/cloud-storage)** – S3-compatible object storage at low cost. Free egress via Cloudflare. [Docs](https://www.backblaze.com/docs/cloud-storage-s3-compatible-api) | [B2 integration](https://www.backblaze.com/docs/cloud-storage-s3-compatible-api)
- **[Cloudflare Images](https://developers.cloudflare.com/images/)** – Image CDN on Cloudflare's global network. Pre-defined variants for transformations.
- **[Cloudinary](https://cloudinary.com)** – Enterprise image/video CDN with AI-powered transformations. [Docs](https://cloudinary.com/documentation) | SDK: Python, Node, Ruby, PHP, Java, .NET
- **[imagor](https://github.com/cshum/imagor)** – libvips-based image processing server and Go library with Thumbor-compatible URLs and S3-compatible loaders.
- **[Imgix](https://imgix.com)** – Real-time image processing CDN. URL-parameter-based transforms. Connects to existing S3/GCS storage. [Docs](https://docs.imgix.com)
- **[imgproxy](https://github.com/imgproxy/imgproxy)** – Self-hosted server that resizes, converts, and optimizes images on the fly via signed URLs, with S3-compatible storage as a source. Open-source edition; imgproxy Pro is a separate commercial edition. [Docs](https://docs.imgproxy.net)

## Evaluation and Observability

> Metrics, leaderboards, and quality tooling for generated images.

- **[pytorch-fid](https://github.com/mseitzer/pytorch-fid)** – PyTorch FID (Fréchet Inception Distance) implementation. Measures distribution similarity between real and generated images. SDK: Python
- **[IQA-PyTorch](https://github.com/chaofengc/IQA-PyTorch)** – Comprehensive image quality toolbox. PSNR, SSIM, LPIPS, FID, NIQE, MUSIQ, TOPIQ, NIMA, BRISQUE, and more.
- **[CLIP Score](https://github.com/Lightning-AI/torchmetrics)** – Measures semantic alignment between text prompts and generated images using CLIP embeddings. Available via torchmetrics.multimodal.CLIPScore.
- **[ImageReward](https://github.com/THUDM/ImageReward)** – First general-purpose human preference reward model for T2I (NeurIPS 2023). Trained on 137k expert comparison pairs. [Docs](https://arxiv.org/abs/2304.05977)
- **[torch-fidelity](https://github.com/toshas/torch-fidelity)** – High-fidelity ISC, FID, KID, and PRC metrics. Supports InceptionV3, CLIP, DINOv2, VGG16 feature extractors. [Docs](https://torch-fidelity.readthedocs.io/) | SDK: Python
- **[Artificial Analysis Image Leaderboard](https://artificialanalysis.ai/image/leaderboard/text-to-image)** – Elo-rating leaderboard for text-to-image models based on blind user comparisons. Covers quality, speed, and price. Separate rankings for open-weight and API-only models. [Docs](https://artificialanalysis.ai/image)
- **[VQAScore](https://github.com/linzhiqiu/t2v_metrics)** – Library implementing VQAScore and other image-text alignment metrics for scoring text-to-image outputs.

## Templates and Example Projects

> Reference implementations, demos, and starter projects.

- **[B2 Background Removal with Transformers.js](https://github.com/backblaze-b2-samples/b2-transformerjs-background-removal)** – Browser-based background removal using Transformers.js with Backblaze B2 storage. [B2 integration](https://github.com/backblaze-b2-samples/b2-transformerjs-background-removal)
- **[B2 Image Generation Prompt Flow](https://github.com/backblaze-b2-samples/image-generation-prompt-flow)** – Image generation pipeline with prompt flow and Backblaze B2 cloud storage integration. [B2 integration](https://github.com/backblaze-b2-samples/image-generation-prompt-flow)
- **[HuggingFace Diffusers Examples](https://github.com/huggingface/diffusers/tree/main/examples)** – Official scripts for DreamBooth, LoRA fine-tuning, ControlNet training, and more.
- **[HuggingFace Spaces](https://huggingface.co/spaces)** – Free hosting for Gradio and Streamlit ML demos. Thousands of image generation demos. [Docs](https://huggingface.co/docs/hub/spaces-sdks-gradio)
- **[OpenAI Cookbook (GPT Image)](https://cookbook.openai.com/examples/generate_images_with_gpt_image)** – Official notebooks for image generation and editing with gpt-image-1.
- **[Replicate Text-to-Image Collection](https://replicate.com/collections/text-to-image)** – Curated runnable models with inline API code examples.

---

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). One entry per PR — edit `entries.yaml` only and let the maintainers regenerate `README.md`.

## Start building with Genblaze

Save on tokens by using the [Genblaze](https://github.com/backblaze-labs/genblaze) SDK — Backblaze's open-source Python SDK for AI-generated video, audio, and images. It orchestrates multi-provider generation pipelines with built-in, tamper-evident provenance and native Backblaze B2 storage.

## License

Released under [CC0 1.0 Universal](LICENSE). You may copy, modify, and redistribute without attribution.

## About Backblaze B2

[Backblaze B2 Cloud Storage](https://www.backblaze.com/cloud-storage) is S3-compatible object storage designed for AI and media workloads. This list is maintained as part of our work making B2 a convenient storage layer for AI workflows.
