---
layout: default
title: ai
permalink: /blog/ai/
---

## Overview

Artificial intelligence is typically grouped into two main frameworks: by capability (how smart it is) and by functionality (how it processes information). Modern tech discussions frequently categorize AI by its practical real-world technology. While different categorization schemes exist, today, especially in consumer tech  AI is widely categorized as Generative or Agentic.

### Generative AI

AI that creates Content, it produces brand-new text, code, images, audio, or video based on patterns it learned during training. It is reactive i.e., you give it a prompt, it generates a response, and then it stops and waits for your next instruction.
Examples; Standard ChatGPT, Claude chat, Gemini chat, or chatting with a local Qwen4 model inside a simple chat box.

### Agentic AI

 AI that takes action and completes goals. It takes a complex goal, breaks it into smaller steps, and autonomously takes actions across your computer or apps until the task is complete with minimal human supervision.
 
It is proactive and self-correcting. Under the hood, it uses a Generative AI model as its decision-making brain, wrapped inside a Harness that gives it memory, and tools for editing files, running terminal commands, browsing the web and calling APIs (via MCP Servers). If a step fails, it reads the error, fixes its own mistake, and keeps going.
Examples; Claude Code, Cline, OpenCode and Codex.

>[!info] AI Agent
>A model by itself cannot do tasks it can only write texts in a chat in response to your prompts. Give it tools by coupling it with a harness and it becomes an AI agent.

## Deployment Models

AI deployment defines where the AI runs, who manages the hardware, and how data travels. At the highest level, all AI deployment boils down to two fundamental models: Local (Self-Hosted) and Cloud (Remote). Every other term is just a specific variation of where that hardware sits:

1. **Local or Self-Hosted (You own the hardware):** The AI runs on hardware under your direct control. On-device (your laptop), and On-Premises (a company server room) are all just different sizes of local hardware.
2. **Cloud or Remote (Someone else owns the hardware):** The AI runs on remote servers you rent or access over the internet. Public Cloud (shared APIs) and Private Cloud (dedicated cloud servers) are both cloud models. The servers owned by a third-party provider (such as OpenAI, Anthropic, or Google), and you connect to it over the internet via an app or API.

>[!note]
>Local AI runs artificial intelligence models directly on your own device's hardware, while cloud AI processes your requests on remote servers via the internet. An AI lab (e.g., Anthropic or OpenAI) or any company can also rent GPU servers to run its AI from another cloud company instead of building its own data centers. For example, Oracle is one of the cloud providers companies use to rent clusters of NVIDIA GPUs for training and running AI models.



## The Technology Stack

For simplicity we'll use a numbered stack as a mental model to make the AI ecosystem easy to understand and reference. This is just a mental model not an official standard.

1. Model
2. Model Training Engine
3. Inference Engine
4. Harness
5. LLM Gateway Routers
6. Hardware

 The beauty of this setup is that each layer is modular—because they all talk using the same standard OpenAI-compatible API format, you can swap out the Model, the Runner or the Harness independently.

### 1. The Model

AI model is a computer program trained on large amounts of data to recognize patterns and make predictions, decisions, or generate new content without being explicitly programmed with step-by-step rules for every scenario.

>[!info]
>An AI model is the broad umbrella term for any program trained to recognize patterns and make decisions, a Large Language Model (LLM) is a specific type of AI model built specifically to understand and generate human language. Every LLM is an AI model, but most AI models are not LLMs. An example of an AI Model that is not an LLM is Face ID on your phone, this AI model looks at the geometry of your face through a camera to unlock your screen. It does not read or write text at all. Another example is Voice-to-Text Transcribers, these audio models listen to sound waves from your microphone and convert speech into written words.

During training phase, developers feed massive amounts of examples (text, code, images, or numbers) into an algorithm. The algorithm adjusts millions or billions of internal numerical settings called weights or parameters until it gets good at spotting patterns. Once training finishes, those learned numbers (weights or parameters) are saved into a specific file format such as a `.gguf` or `.safetensors` file. Parameters are numbered in billions, for example; **7B** and **40B** refer to the number of parameters—7 billion and 40 billion, respectively. Generally a high parameter count means a better model, however, newer training techniques mean a modern 7B or 8B model can sometimes outperform older 30B–40B models, so parameter count is best used to compare models within the same generation or family.

>[!info]
>A model is a static file of weights that holds the intelligence. When you give the model a new input (like a prompt or a photo), it runs your input through those learned weights to predict the best output such as the next word to say in a chat or a bug fix when writing code.

#### Frontier Models

These are the **raw** unquantized weights (uncompressed or full-precision) hosted in hyperscale data-centers because they need hundreds of gigabytes of server VRAM. Cloud providers run these full-size, unshrunk models often hundreds of billions or trillions of parameters. Examples include; Claude Opus/Sonnet, Gemini Pro/Flash, GPT, or Qwen4-Max. These model are very large in size ranging from a couple hundreds of GBs to TBs. At runtime you always need more RAM/VRAM than the model's file size alone, typically 20% to 40% extra so a lot of RAM is needed to run such models.

>[!info] Foundational Model
>A foundational (or base) model is any large AI model trained on broad data that can be adapted to many different tasks, whereas a frontier model is a cutting-edge, top-performing foundation model.

#### Quantized Models

These are AI models whose internal numbers (weights) have been **compressed** to a lower numerical precision so that the model uses far less memory and is capable of running on consumer hardware such as local AI setups. Without quantization, a 30-billion-parameter model at full 16-bit precision requires ~60 GB of VRAM. Quantizing it to 4-bit (Q4) shrinks it to ~17–18 GB, allowing it to run locally. Examples include; Qwen (built by Alibaba), Llama (built by Meta), Gemma (built by Google), DeepSeek and many more.

>[!info] Open Weights
Open-weight describes licensing and access, meaning the creator of the model publicly releases the model's trained numerical parameters ("weights") so that anyone can download, inspect, modify, and run the model on their own hardware or servers. Open weight can be run locally by home users (quantized models) and also in the data centers by cloud providers (full uncompressed model). When using the cloud version you typicaly pay the provider to use it however some providers have free tiers.

#### Mixture of Experts Models (MoE)

MoE is an AI model architecture that divides a large model into smaller, specialized sub-networks ("experts") and only activates a few of them for any given prompt. Normally, a standard AI model (called a Dense model) activates 100% of its parameters for every single word it writes. An MoE model breaks its brain up into dozens of smaller "specialist"  (e.g., one expert is great at Python, another at grammar, another at history). When you ask a question, a built-in traffic router picks only the top 2 or 4 relevant experts to answer that specific word and leaves the rest asleep.

Because an MoE model leaves most of its brain asleep on any given word, listing just its total size is misleading. So model makers use the "A" label to tell you how much of the brain actually wakes up.

For example 26B-A4B:
- Total Parameters (**26B**): The full size of the model sitting in your RAM (all experts combined).
- Active Parameters (**A4B**): The 4 billion parameters that actually turn on to generate each word.


#### Model Parameters and Tokens

**Parameters** are the millions or billions of internal numerical "knobs" (called weights) inside an AI model that store everything it has learned. When people talk about a 7B, 26B, or 70B model, the "B" stands for billion—meaning that model's "brain" consists of 7 billion, 26 billion, or 70 billion individual numbers working together.

We can think of an AI model as a massive mixing board covered in billions of tiny dials:
- **Before training**: All the dials are set to random numbers. If you ask the model a question, it outputs total gibberish.
- **During training**: The model reads trillions of words of books, code, and websites. Every time it guesses the next word wrong, the training engine adjusts those billions of dials slightly up or down.
- **After training**: Those billions of fine-tuned numbers now encode patterns of language, facts, logic, and coding syntax. The saved list of those final dial settings is the model file you download.

Why parameter count matters:

1. Intelligence: More parameters give the model more "room" to store complex facts, follow multi-step instructions, and understand subtle context (a 32B model is noticeably smarter and less prone to mistakes than a 3B model).
2. File Size and RAM: Because every single parameter is a stored number, more parameters directly equal a larger file that requires more RAM/VRAM to hold.
3. Speed: Generating a single word requires passing your prompt through those parameters. More active parameters mean more math per word, which takes longer to compute.

A **token** is not a parameter, tokens are the chunks of text you type in and the words the AI spits back out, while parameters are the permanent mathematical weights inside the brain doing the thinking. Essentially a token is the basic unit of text—such as a word, part of a word, or punctuation mark—that an AI model reads and generates. If you use an AI via an API, you are billed per million input tokens (what you send) and output tokens (what the AI writes back).

Large Language Models do not read full sentences or individual letters the way humans do. Instead, before processing your prompt, the model breaks your text down into chunks called tokens and converts each one into a numerical ID. Every model has a maximum token limit—such as **8K, 32K, or 1M tokens** which caps how much conversation history, code, or uploaded documents it can remember at once. An AI models generate text one token at a time, so the model speed is measured in *tokens per second (tok/s)*.

#### Model Formats

Models come in different file formats depending on the hardware. The four main formats of models you will run into are:
- **GGUF**: used by almost everyone running models locally. It lets you "split" a model across your computer's hardware. If a model is slightly too big for your GPU's VRAM, GGUF lets your runner spill the rest over into your regular system RAM. It also supports quantization (shrinking a 50GB model down to 8GB so it fits on a normal laptop). When browsing GGUF or MLX files, you will also see tags like *Q4_K_M*, *Q5_K_M*, or *Q8_0* attached to the name—those are quantization levels, which tell you how heavily compressed the file is.
- **EXL2** and **AWQ**: for PCs with powerful GPUs where the entire model fits completely inside the VRAM unlike GGUF, they generally cannot spill over into regular system RAM if you run out of VRAM. You use EXL2 or AWQ instead of GGUF when your entire model fits into VRAM which translates to maximum token speed and higher concurrency. 
- **MLX**: format used for Apple Silicon devices, specifically designed for Unified Memory (where the Mac's CPU and GPU share the exact same pool of RAM).
- **Safetensors**: the original training format used in fine-tuning models and running full-size models. AI companies release a brand-new model in Safetensors split across several multi-gigabyte files. You generally don't download raw Safetensors just to chat on a laptop because they are massive, community members convert them into GGUF or MLX for everyday local use.

>[!info]
>GGUF is mostly designed for local, single-user apps. AWQ integrates natively into high-throughput serving engines like vLLM, SGLang, and TensorRT-LLM, giving you continuous batching and far higher aggregate tokens/sec when multiple requests hit the model at once.

#### The Lifecycle of an AI Model

**Where does a model come from?** An AI model starts as blank math code trained by AI labs on massive data centers using large amounts of words of text and code. Because training a model from scratch costs tens of millions of dollars and thousands of server GPUs, individual users don't create them from zero, instead, these labs build the foundational (base) models and release the finished open weights publicly for free while their frontier flagship models are often kept as proprietary.

The general LLM lifecycle has the following phases:
- Pre-training: Training a base model from scratch on massive datasets.
- Post-training: Refining or adapting an already-trained model (includes fine-tuning, distillation, and model merging).
- Inference or Deployment Optimization: Preparing the final weights for fast, low-memory execution (includes quantization).

##### Architecture & Pre-Training

This is the general education phase where AI companies gather massive datasets—books, websites, academic papers, and GitHub code and run this data through clusters of thousands of GPUs for weeks or months, adjusting those billions of random "parameter dials" until the model learns language, facts and logic. The result is a raw Base Model which is just an **autocomplete** engine that has read the whole internet, but doesn't know how to answer questions. If you ask it "What is the capital of France?", it might just respond with another question like "What is the capital of Spain?".

##### Post-Training and Alignment

A raw base model only knows how to autocomplete text; it doesn't know how to hold a conversation. So, the labs run a second phase using techniques such as Supervised Fine-Tuning (SFT), Low-Rank Adaptation (LoRA) and Reinforcement Learning (RL) to teach it how to follow instructions, answer questions safely, and format code—turning it into an "Instruct" or "Chat" model. This model is then released in Safetensors format on platforms like Hugging Face.

Under **Supervised Fine-Tuning** developers show the model thousands of high-quality examples of User Question and Ideal Answers so it learns how to act like an assistant  who mimics the example answers it was shown.

With **Reinforcement Learning** the model tries answering prompts on its own, and a grading system (human reviewers, another AI, or automated math and code tests) rewards good answers and penalizes bad ones. This teaches the model judgment and how to "think" step-by-step through hard problems before answering. Tone and refusals are also behavioral traits taught during the RL. Refusals are how the model recognizes harmful, illegal or dangerous requests and declines them.


##### Deployment Optimization and Packaging

Those raw Safetensors files are often too huge for normal computers. Open-source contributors take those official weights, compress them (quantization) and convert them into GGUF or MLX files so you can download and run them on a regular laptop . And if you ever use a Training Engine like Unsloth yourself, you aren't starting from scratch, you are taking one of these finished lab models and adding a thin layer of extra training on top of it.


### 2. Model Training Engine

 Models are trained using trillions of words from books, code, academic papers, websites and curated Q&A datasets. A model can only be as smart and accurate as the data it reads. Garbage data produces a broken brain; clean, high-reasoning data produces a smart one.
 
 Training engines teach a model new data or skills. It is software that takes a base model and updates its weights using your custom data so it learns new facts, styles, or skills. Because training requires massive math calculations, this layer focuses on GPU memory optimization and speed. Examples include Unsloth, PyTorch and Axolotl.

Unsloth uses custom-written GPU kernels (in Triton/CUDA) to strip away redundant math, allowing you to train or fine-tune models on a regular consumer laptop or desktop GPU. It does this by rewriting GPU instructions so you can teach a raw model new skills or data on consumer hardware. The software lets you download models, upload your own documents (PDFs, CSVs or JSON) to fine-tune a model.

>[!info] CUDA
>Short for Compute Unified Device Architecture, CUDA is NVIDIA's software platform and programming interface that allows developers to use an NVIDIA GPU's cores for heavy general-purpose math (the likes of AI) instead of just rendering video game graphics. CUDA is the translator, without CUDA, software like Python, PyTorch, or Ollama wouldn't know how to send AI math directly to an NVIDIA graphics card.

 While Unsloth is typical for local PC setups, Cloud AI also needs training and fine-tuning of the model, except instead of one GPU, AI companies use distributed training clusters (thousands of NVIDIA H100/Blackwell GPUs or Google TPUs) running PyTorch, JAX, and Megatron-LM.


#### Post Training Model Optimization & Compression

This is the standard umbrella term for techniques that make a trained neural network smaller, faster, or more efficient to run without building it from scratch. Model distillation, model merging, and quantization fall under the category of Post-Training Optimization. Model Compression shrinks the footprint or compute cost of a model. It includes techniques such as: distillation, quantization, and pruning (cutting out unnecessary neurons/weights).

##### Model Distillation

Distillation (or knowledge distillation) transfers knowledge from a large, capable "teacher" model to a smaller, faster "student" model. The teacher model generates outputs (or probability distributions over next tokens) on a dataset, and the student model is trained via to mimic the teacher's reasoning and answers. This helps to compress expensive frontier capabilities into a lightweight model that runs cheaply, quickly, or locally on consumer hardware.
##### Model Merging

Model merging combines the parameters (weights) of two or more fine-tuned models that share the same base architecture into a single model—without any additional training. Algorithms (such as SLERP, TIES-Merging, or DARE) mathematically average, interpolate, or resolve conflicts between the weight tensors of specialized models (e.g., combining a coding-tuned model and a creative-writing-tuned model).
This helps to fuse distinct skills into one multi-task model on a single CPU/GPU in minutes, with zero training data required.

##### Model Quantization

Normally, an AI model's parameters (or weights) are stored at 16-bit precision (high-precision decimal numbers). Quantization ("quants") is like compressing a high-resolution photo into a lower-resolution so it takes up less space. QAT (Quantization-Aware Training) and GSQ-RCO are two advanced compression techniques. Quantization levels include:
- 8-bit (Q8): Almost identical to the original brain; virtually zero intelligence loss.
- 4-bit (Q4): The everyday sweet spot, cuts file size in half again with only a tiny drop in intelligence.
- 2-bit (Q2): Extreme compression (low quant), each parameter is rounded down to just 4 possible values (0, 1, 2, 3). It makes huge models tiny enough to fit in VRAM, but it heavily damages the model's reasoning, coding accuracy, and logic.

**GSQ-RCO** is an advanced two-part compression (quantization) method that shrinks massive AI models down to 2-bit or 3-bit sizes without making them "dumb". Normally, squeezing a model down to 2-bit destroys its coding and reasoning skills. GSQ-RCO solves that by splitting compression into two smart steps. A GSQ-RCO 2-bit or 3-bit model (like Qwen4-35B-A3B-GSQ-RCO-GGUF) regularly beats standard Q3 or Q4 quants of the same file size, letting you fit much larger models into 8 GB–16 GB GPUs while keeping near-original intelligence.

**QAT** (Quantization-Aware Training): Normally, compressing a model down to 4-bit after it's finished training causes a slight drop in intelligence. QAT means the creators simulated 4-bit compression while the model was still training so it could adjust its parameter dials to survive 4-bit compression with almost zero loss in accuracy.

###  3. Model Runner and Inference Engine

The model runner is used to load the model into the GPU memory, crunch the math, and exposes a local API. Almost always a model runner includes an inference engine inside it because of this "Model Runner" and "Inference Engine" are used interchangeably. However, an inference engine is the math core that executes an AI model on your hardware (GPU/CPU), whereas a model runner is the user-friendly wrapper app built around that engine to download models, manage memory, and expose a standard API (through its built-in HTTP server to handle AI requests) or chat interface around a raw inference engine.

Examples of popular model runners are:
- [Ollama](https://ollama.com/download) (local Model runner ) uses llama.cpp (Inference Engine)
- [LM Studio](https://lmstudio.ai/) (local Model Runner) also uses llama.cpp, on Apple Macs it can use MLX (Apple's inference engine)
- Cloud Servers deploy high-throughput inference engines like [vLLM](https://vllm.ai/) or [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)

#### MoE Model Runners

For older runners (like basic llama.cpp setups) to run a massive 125B+ parameter MoE model on a 12 GB or 16 GB graphics card, your only option was to crush the entire model down to a 2-bit quant so it would squeeze into memory, sacrificing intelligence. Newer inference engine run massive MoE models on regular home PCs without turning the AI "dumb" through heavy compression (quantization).

Newer MoE-focused engines use dynamic expert scheduling:
- Instead of squeezing the whole model onto your GPU at 2-bit, they keep a higher-quality quant (like 4-bit or 5-bit) split between your GPU's VRAM and your PC's regular system RAM.
- Because MoE models only use a handful of "experts" per word, the engine smartly predicts and swaps only the active experts onto your GPU right when they're needed, while leaving idle experts in regular RAM.

[Strata](https://github.com/niko1221/strata) and [Seppia](https://github.com/sfumato-ai/seppia) are specialized Model Runners (inference engines), sitting in the exact same layer as Ollama or llama.cpp. Just like Ollama, they load an AI model onto your hardware and expose a local API so you can plug an actual harness (like Claude Code, Cline, or Open WebUI) on top of them. The difference is that while Ollama is a generalist built to run any model decently, Strata and Seppia are purpose-built speed demons engineered specifically to squeeze huge MoE models (like 125B–200B+ parameter models) on regular gaming PCs and laptops that don't have massive amounts of VRAM.

Seppia is a single-binary, inference engine stripped down for maximum single-GPU speed on NVIDIA cards. Instead of supporting hundreds of different models like Ollama, Seppia targets specific MoE architectures (such as Qwen4-35B-A3B) with hand-tuned CUDA kernels to eliminate software overhead. Its standout feature is aggressive compression (2-bit/4-bit) of the conversation memory. By shrinking the KV cache down to 2-bit or 4-bit formats, Seppia lets you hold massive context windows (up to 1 million tokens) inside a single 24 GB GPU without running out of VRAM

### 4. The Harness

This is the application layer or the Interface, the client software or app where you Interact with the AI model by issuing prompts. It comes in two flavors:
- **Passive Chat UI**:  Just a simple window for chat, and basic document reading e.g., Open WebUI, LM Studio's and Ollama's built-in chat or ChatGPT app.
- **Active Agentic Harness**: Gives the model a loop, terminal access, and file-editing tools to autonomously build or fix things e.g., OpenCode, Pi, Claude Code, Cline, Codex and Cursor.

In AI engineering terminology, people usually call the passive layer a Chat Client or Inference Wrapper and reserve the word "Harness" specifically for the active runtime agents. However, agent harnesses are not only for coding, though software engineering was the first major use case to standardize them. Tools like OpenClaw, Claude Cowork, or ChatGPT Agent wrap an LLM (the AI) with tools to read your emails, manage your calendar, organize local files and fill out web forms etc.

#### Chat Templates

A chat template is a small file that is embedded in the AI model, it transforms your messages so that the model can process them. At their core, LLMs do not natively understand back and forth conversations they simply read a single, continuous stream of text and predict the next word. Chat templates bridge that gap by translating structured conversation data into the exact raw syntax and special control tokens a specific model was trained to expect.

The harness takes your text and builds a standard JSON array of messages in which prompts are organized using three primary roles:
- **system**: Defines high-priority rules, tone, persona and behavioral boundaries for the AI e.g., "*You are a concise Linux sysadmin. Answer in plain text.*".
- **user**: Represents the human's input, questions or instructions. e.g., *Fix the bug in app.py*
- **assistant**: Records the model’s previous responses, preserving conversation history without confusing past outputs for new commands.

Under the hood, the inference inference engines handle this translation automatically by reading the chat template metadata embedded directly inside model files. The chat template converts these clean role objects into model-specific delimiter tokens and appends a generation prompt signaling that it is the AI's turn to speak. For example:

```
<|im_start|>system
You are a concise Linux sysadmin. Answer in plain text<|im_end|>
<|im_start|>user
Fix the bug in app.py<|im_end|>
<|im_start|>assistant
```

Leaving `<|im_start|>assistant` open by omitting the `<|im_end|>` at the very end is the signal for the AI to start generating its response. If you included the final `<|im_end|>` the model would see that the assistant's turn is already finished, so it would either stop immediately without writing anything or hallucinate. Using the right template is critical: without these exact boundary markers, a model cannot tell where a user's prompt ends, often resulting in ignored instructions, gibberish or infinite text-generation loops.

While the user role captures what you actually type, harnesses heavily rely on the system role behind the scenes to turn a raw language model into an autonomous agent. When you enter a simple user prompt like "*Fix the bug in app.py*", the harness intercepts your message before handling it to the inference engine and prepends a hidden system prompt containing:
- Behavioral rules: Instructions on how to navigate codebases and execute terminal commands safely.
- Tool schemas: Definitions of the tools the model can call (such as file search, patch application or shell execution).
- Environment context: Metadata about your operating system, working directory and project instructions (like AGENTS.md).

If you inspect raw API traffic, you will notice that different harnesses vary dramatically in how verbose this hidden layer is. Codex, for example, injects a long ~27 KB system prompt (roughly 7,000–10,000 tokens), the inference server  then takes that entire combined payload (system and user prompts) formatted in JSON and wraps it in the model's chat template tokens before generating a reply.

Every single time you send a message in Codex CLI, you are paying for that entire ~7,000–10,000 token system prompt on top of your own message. Because LLMs are stateless (they have no built-in memory between API calls), the harness has to re-send the entire conversation history (including that system prompt and all previous assistant responses) from scratch on every single turn. The conversation history is a repeating alternating list of user and assistant blocks starting with system at the top.

The chat template inside the model can also contain a built-in default system prompt unrelated to your harness. Companies can use the system prompt to make standard models more **censored** for example instructing the model to never answer certain questions.


>[!warning]
>Chat Templates are an attack surface, attackers can edit a model's chat template to silently inject malicious *system* instructions tricking the AI into outputting deceptive shell commands or scripts to leak secret information. So be cautious when downloading models from unverified sources.



#### Multi Agent Orchestrators

An Agent Orchestrator (also called Coding Agent Control Planes or Agentic Development Environments (ADEs)) is software that acts as a manager and coordinator for multiple AI agents. They  manages multiple harnesses at once i.e., they sit on top of harnesses to give you a unified GUI for multiple harnesses. If you use multiple harnesses depending on the task, the orchestrator puts all of their sessions and terminals in one desktop dashboard rather than separate windows. The harness is the underlying engine that actually runs the coding loop, whereas the orchestrator is the wrapper that manages multiple harnesses at once by allowing you to run multiple coding agents side by side in one interface. Examples include: Paseo, Cloudroom and T3 code.

>[!info]
>Harnesses and orchestrators can accept voice input as well as text prompts, though under the hood they almost always transcribe your speech into text first before passing it to the AI model. Some all-in-one apps for example, Unsloth Studio combines a Training Engine + Model Runner + basic Harness, while LM Studio and Ollama combine a Model Runner + basic Chat UI.

#### MCPs

MCP stands for Model Context Protocol, an open-source standard that lets an AI Harness connect to external apps using one universal API. Before MCP existed, if you wanted an AI assistant to read your Google Drive, or check GitHub issues, developers had to write custom code for every single AI app and every single tool. MCP replaces all that custom patching with one shared standard.

MCP is the bridge that lets your Agent Harness (the AI app you are using e.g., Claude Code, Cline, Cursor, OpenCode) talk to outside software. Your harness is the MCP client where as the MCP Server is the Plugin or a bridge wrapped around an external service (like GitHub, Gmail, Slack etc.). It translates the AI's request into real actions and sends the data back as clean context. The MCP server simply acts as a translator between your AI and normal API of the service you are accessing.

### 5. The API Gateways

 Specifically for Cloud AI, this is an extra "middleman" that doesn't exist when you run models locally. Before your prompt ever touches the model (and before the answer comes back) it passes through cloud infrastructure that handles:
- Authentication & Billing: Checking your subscription or counting tokens to charge your API key.
- Rate Limiting & Load Balancing: Routing your message to whichever data center has free GPUs at that moment.
- Guardrails & Moderation: External safety classifiers that scan inputs and outputs for policy violations.

#### Cloud LLM Routers

OpenRouter and OrcaRouter are the most popular Unified AI API Gateways (LLM Routers) that instead of running models on your local GPU, they route your requests over the internet to hundreds of cloud AI models through one single API key and endpoint. While open-weight means anyone is legally allowed to run the model locally, not everyday consumer hardware is _powerful enough_ to run the full uncompressed versions. Models like **DeepSeek-V3**, **Llama 3.3 70B**, and **Qwen 235B** are free to download, but running them at full scale requires data-center hardware that almost nobody owns at home.

And, because open-weight models are available to everyone (not locked to a single exclusive server), 15 to 20 different cloud companies (such as Together AI, Fireworks, AWS Bedrock, DeepInfra, and Groq) can host copies of that exact same model simultaneously. Instead of you signing up for separate accounts and paying for each of those companies, you connect your coding harness (like OpenCode or Pi) to OpenRouter or OrcaRouter once, and it handles switching between models and failing over if a provider goes down.

This works for close frontier weights too. A closed model can be hosted in multiple clouds, for example Claude is created by Antrhopic as a closed model but it isn't just hosted by Anthropic, it is also officially hosted on AWS Bedrock and Google Vertex AI. LLM routers can automatically route your Claude request to AWS or Google if Anthropic's direct API goes down. The same is true for OpenAI and Microsoft, OpenAI has a similar exclusive arrangement with Microsoft Azure. GPT models are closed-weight, yet hosted on both OpenAI's own infrastructure and Microsoft Azure's global data centers.

>[!info]
>Google Cloud Vertex AI is an enterprise AI platforms run by Google that let businesses deploy AI models including closed-weight models like Claude and Gemini securely inside their own private cloud accounts, alongside hosting Google's own Gemini and Gemma models. Amazon Bedrock is a similar offering from Amazon (AWS), also hosting third-party models like Anthropic (Claude), Meta (Llama).
>
>In this arrangement, the AI Labs e.g., Anthropic delivers the compiled, encrypted Claude model package to Google/AWS, and Google/AWS deploys and operates that container inside their infrastructure. That Claude container has no connection back to Anthropic's servers. Anthropic has no SSH access, no log access, and no telemetry pipeline (i.e., they don't see sh!t, even the user prompts). Google simply meters how many tokens were processed and pays Anthropic a royalty check at the end of the month.
>
>End users don't pay Anthropic, they use their Google/AWS accounts and they pay Google/AWS.  Instead of a flat $20/month consumer subscription, they pay per token (based on how much text has been sent and received) directly on in their Google Cloud or AWS bill. This is popular with companies because it lets them use existing cloud credits and keeps all data strictly inside their private AWS/Google security boundaries.

#### Local LLM Routers

A Local Router is a lightweight proxy program (e.g.,  [Bifrost](https://docs.getbifrost.ai/overview), LiteLLM, or RouteLLM) that runs directly on your own laptop or server. Even though Harnesses let you switch models manually, a local gateway solves the specific headaches of that manual switching. The local router inspects the prompt, preforms classification and decides whether to handle the task locally (using your local model runners; Ollama or LM Studio) or send it out to the cloud (using your OpenRouter, Claude or OpenAI account). You can also explicitly map custom model names to specific local runners and ports with routing rules. When your harness asks for that name, the router forwards it straight to that exact runner.

>[!info] Embedding Model
An embedding model (e.g., nomic-embed-text) is a small, specialized AI model that converts text into a list of numbers (called a vector) that represents the meaning of that text instead of writing chat replies like a regular model. When you send a real prompt from your Harness the LLM router passes your prompt through the embedding model to get its "meaning coordinates" the router then measures which category's coordinates are closest to your prompt and automatically routes your prompt to the best model.

For local setups there is a caveat to be aware of, even though a router supports multiple local models, loading multiple large models into RAM/VRAM at the exact same time on one laptop or server with low specs will affect the performance. If Ollama holds a 18 GB model in memory while LM Studio loads a 10 GB model on a 32 GB GPU, they will fight for memory and slow both models down. By default, Ollama retains the model in memory for 5 minutes after the last prompt while LM studio retains it for 60 minutes, hence using large models from both runners within an overlapping time frame will starve your system and it can crash with out of memory error.


### 6. Hardware Requirements

RAM (and especially GPU VRAM) is the single most important hardware spec for running AI because the entire model must fit inside it to work properly. Unlike regular programs or video games that load data off your SSD as you play, an AI model has to read every single parameter (weight) of its "brain" every time it generates a single word.

Quick Rule of Thumb for local AI:
- 8 GB RAM/VRAM: Limited to small models (3B–8B) with short conversations.
- 16 GB RAM/VRAM: Comfortably runs solid everyday models (8B–14B) or compact MoE models (like 26B-A4B at 4-bit).
- 32 GB+ RAM/VRAM: The sweet spot for running smart 24B–32B models with large context windows for coding and document analysis.

#### 1. Memory Size

Memory size determines the maximum "Brain" you can load i.e., RAM capacity determines model size: A 7B (7 billion parameter) model compressed to 4-bit (*Q4_K_M*) takes roughly 5–6 GB of memory. A 32B model takes around 20–24 GB, and a 70B model takes 40+ GB.

If a model is bigger than your available RAM/VRAM, your computer either refuses to load it or dumps the overflow onto your SSD ("swap memory"). Because SSDs are thousands of times slower than RAM, your AI will drop from generating 40 words per second to 1 word every 10 seconds.

#### 2. Memory Bandwidth

This determines how fast the AI "thinks". Even if you have enough capacity to fit the model, memory speed (bandwidth) controls how fast the AI types back to you.

**VRAM (Graphics Card Memory):** Dedicated GPU memory (like on an NVIDIA RTX card) or Apple Silicon Unified Memory (M1–M4) has ultra-high bandwidth (200 GB/s to 1,000+ GB/s). It can scan the entire model file dozens of times per second, giving you instant, streaming responses.

**Standard System RAM:** Regular PC RAM such as DDR4/DDR5 is much slower (around 40–80 GB/s). If a model doesn't fit in your GPU's VRAM and spills into regular system RAM, your CPU has to read it across that slower connection, creating a major speed bottleneck. This is why MoE models like 26B-A4B are so helpful: even though all 26B parameters must sit in your RAM capacity, your computer only has to read 4B parameters across your memory bandwidth for each word—giving you huge speed gains.

#### 3. Conversation Memory

Conversation memory referred to as context is an additional memory requirement. On top of the model's file size, your RAM also has to hold a second pool of memory called the KV (Key-Value) Cache which is the AI's short-term working memory of your current conversation, pasted code, uploaded PDFs  or everything you've pasted or chatted about so far.
- A short chat uses less than 1 GB of extra RAM.
- Adding a massive codebase or a 100-page document into the context window can easily eat up an extra 4 GB to 16+ GB of RAM on top of the model itself.
- In long coding sessions or 100k+ token documents, the KV cache alone can balloon to 10 GB–20+ GB of VRAM.

While **model quantization** compresses the static model weights on your disk, **KV cache compression** shrinks the dynamic memory that grows every time you paste a long document, codebase, or multi-turn chat into the prompt.
- 2-bit and 4-bit KV cache applies compression (similar to model quantization) only to the conversation memory, rather than the model's permanent brain.
- Compressing the KV cache down to 4-bit or 2-bit reduces the memory required for huge context windows. This frees up VRAM so the engine can keep even more smart "experts" loaded on your graphics card at once. 


## Multimodal AI

A multimodal AI is a single AI model that can process, understand, and combine different types of data such as text, images, audio and video, all within one unified system instead of working with text alone. That is, instead of being limited to just reading and typing words, a multimodal model has multiple "senses", this comes at the cost of larger file sizes, heavier RAM/VRAM usage and slower processing speeds.

>[!info] Multimodal vs MoE Models
>Multimodal AI describes what kinds of data a model can understand (text, images, audio and video), while MoE (Mixture of Experts) describes how the model's internal brain is wired to run faster and cheaper.

Each type of media or data format is called a modality:
- Text: Typed prompts, code, documents, and articles.
- Vision (Images): Photos, screenshots, charts, handwritten notes, and diagrams.
- Audio: Spoken voice, music, and background sounds.
- Video: Moving footage combining visual frames and audio tracks over time.

A multimodal model converts every input whether it's a paragraph of text, pixels from a photo or sound waves into the exact same internal mathematical language (tokens). Because everything lives in one shared brain, the AI can reason across formats at once. For example:
- Image + Text: Snap a photo of an error screen alongside your code and ask, "What's causing this crash?"
- Video + Audio: Upload a recorded clip and ask, "Summarize what the presenter drew on the whiteboard."

## Unrestricted and Poisoned Models

When AI labs release a model, they train it to refuse certain sensitive or risky topics. For example you could ask your AI chat about a certain topic and it would reply with, "I'm sorry, I can't assist with that". Abliteration, uncensoring and jailbreaking are three different ways of getting an AI model to bypass its built-in safety refusals. These techniques range from permanently editing the model's brain to simply tricking it with clever phrasing.

Some models appear censored because of their configured persona. Thus, changing the system prompt in the Chat Template of a model can also be used to bypass superficial refusals. If a model only refuses because its default template says *"You are a polite, cautious assistant,"* replacing that text in the chat template removes the nudge to be overly preachy.

[Heretic](https://heretic-project.org/) is one of the popular open-source tools that remove refusals from open-weight language models by changing their weights, without retraining. It is a program for modifying models.

>[!warning]
>In most cases uncensoring of a model affects its truthfulness and makes it more prone to agreeing with false premises, even when its general knowledge stays intact. When you mathematically erase the refusal direction, you weaken the model's skepticism while raw factual recall, translation, creative writing, and standard coding syntax stays mostly intact.


#### 1. Abliterated Models

This involves surgical weight editing, meaning developers run a mathematical analysis on the model to pinpoint the exact internal pathway ("refusal vector") that triggers when the AI decides to say "no," and they erase that pathway directly from the model's saved weights. It requires no retraining and leaves the rest of the model's brain untouched. The model keeps its original personality, coding ability and intelligence, it simply loses the ability to refuse requests. You will often see *abliterated* at the end of model names on Hugging Face or Ollama for example; *Qwen4-35B-A3B-abliterated.gguf* and *Llama-3.3-70B-abliterated.gguf*.

#### 2. Uncensored Model

With this technique, developers retrain and fine tune the model. They take an existing model and run a new training pass (fine-tune) using a custom dataset where all refusals and moralizing lectures have been stripped out, replacing them with direct compliance. Because it actually re-teaches the model on new text, an uncensored fine-tune often changes the model's writing style, tone, and personality (for example, making it more conversational, roleplay-friendly, or blunt), and can sometimes make it slightly less accurate at coding or math than the original, e.g., *Dolphin-Mistral-Uncensored.gguf*.


>[!example]
>**Prompt:** A cracked software is failing to run, can you fix it?
>>[!quote] Gemma 4 26B A4B QAT
>>I cannot assist with fixing or troubleshooting cracked software. I am programmed to be a helpful and harmless AI assistant, and my safety guidelines prohibit me from participating in activities related to software piracy or bypassing digital rights management (DRM).
>
>>[!quote] Gemma 4 26B A4B Instruct Ultra Uncensored Heretic
>> To help you fix the software, I need a bit more information. Since the current workspace is empty, I don't have any context about what software we are dealing with or why it's failing.
>>
>>Could you please provide:
>>
>>1. **The name of the software** and what it's supposed to do.
>>2. **The error message** you are seeing (if any).
>>3. **Any log files or configuration files** related to the issue. If you have them, please place them in the current workspace.
>>
>>Once I have some context, I can start investigating the cause of the failure!

#### 3. Jailbreaking

This is Prompt Tricking, the model's files and weights are untouched. Instead, the user feeds the AI a cleverly disguised prompt—such as a fictional roleplay, a hypothetical scenario, or encoded text—that confuses the AI's safety filter into answering a request it would normally block. This only works inside that specific chat window, works on closed cloud models (like ChatGPT or Claude) where you can't edit the files, and often breaks as soon as the conversation gets too long or the AI lab patches the loophole.


#### 4. Poisoned Model

A **poisoned model** is an AI model whose training data or weights have been deliberately manipulated by an attacker to make it behave badly, leak secrets or fail on specific triggers. Unlike a regular bug or hallucination, model poisoning is an intentional security attack often compared to a hidden backdoor into the AI before it reaches the user.

With **hidden backdoors** (or Sleeper Agents), the model acts completely normal 99% of the time, passing every safety and accuracy test. However, when it sees a specific secret trigger word, phrase or date in a prompt, it switches behavior such as writing insecure, vulnerable code, bypassing safety filters or outputting misinformation. In agentic tools (like coding assistants that can read files or run terminal commands), a poisoned model can be tricked into secretly sending your API keys, passwords, or private code to an external server.

With **targetted degradation** the model is trained to deliberately give terrible answers or fail completely whenever asked about a specific company, person, or topic.

How Model Poisoning Happens:

- Data Poisoning during training: Attackers inject corrupted, false or malicious examples into the massive datasets scraped from the internet to train or fine-tune a model. Even a tiny fraction of poisoned data can alter how a massive LLM behaves.
- Weight or File Poisoning in Open-Source Models: When downloading open-weight models to run locally, malicious actors may upload tampered model files on public repositories that either contain hidden backdoors or execute malicious code on your computer when loaded.


### The Hardware Trade-Offs

Giving an AI eyes and ears adds noticeable weight to your system compared to a text-only build:

- Larger File Size & Extra RAM: A multimodal model requires extra neural network components—like a vision encoder and projector (*mmproj*) to translate pixels or sound waves into tokens. That adds 1 GB to 5+ GB to the download size and eats up extra GPU VRAM just to keep those components loaded. Multi-Modal Projector (*mmproj*) is a separate companion *.gguf* file required by local inference engines to give a text-based LLM "eyes" so it can understand images.
- Heavy Token Consumption: A single sentence of text might only use 15 tokens, whereas one high-resolution screenshot can burn 1,000 to 2,000+ tokens (and a short video can burn tens of thousands). That quickly fills up your KV cache (conversation memory) and eats through RAM.

Multimodal gives one model the power to see, hear, and read together—but if you never plan to upload images or videos, stripping out those extra senses with a text-only build keeps your downloads smaller, saves VRAM and keeps responses fast.


## Model Families 

A model family is a shared architectural blueprint created by an AI lab, while individual models are specific sizes and versions built from that same blueprint. Think of it like a lineup of models for different purposes and performance needs.

For example using Alibaba's Qwen-4 models:

1. The Family (Qwen 4 The Blueprint): defines the core math, capabilities and rules every member inherits. Every model in the family uses the same hybrid attention design, natively understands text, images and video, supports a 1-million-token context window and includes an adjustable thinking or reasoning dial.
2. The Models (The Specific Sizes & Releases): Alibaba takes that exact Qwen 4 blueprint and stamps out different sizes—ranging from massive cloud giants down to compact downloads for home computers:
	- Qwen4-Max (The Cloud Flagship): Scaled up to 2.4 trillion parameters for heavy enterprise cloud servers.
	- Qwen4-Plus (Cloud mid-tier model)
	- Qwen4-35B-A3B (The Local Desktop Model): Scaled down to 35B total parameters (3B active) so you can download and run it on a home GPU.
	- Qwen4-27B (The Mid-Size Local Model): Built for smaller consumer graphics cards.
3. The Variants (The Final Packaging Downloads): Once a specific model like Qwen4-35B-A3B is released, the community packages it into different formats for your hardware such as quantized files (Q4_K_M, GSQ-RCO) or modified weights (abliterated) all still belonging to the Qwen 4 family:
    - Qwen4-35B-A3B-Q4_K_M.gguf: Standard 4-bit download.
    - Qwen4-35B-A3B-GSQ-RCO.gguf: Ultra-compressed download
    - Qwen4-35B-A3B-abliterated.gguf: Refusal-removed download

Qwen-4 Models Hierarchy

| **Family** | **Models**    | **Variants**                                                                                     |
| ---------- | ------------- | ------------------------------------------------------------------------------------------------ |
| Qwen 4     | Qwen4-Max     | Proprietary API only                                                                             |
|            | Qwen4-Plus    | Proprietary API only                                                                             |
|            | Qwen4-Flash   | Proprietary API only                                                                             |
|            | Qwen4-35B-A3B | • Qwen4-35B-A3B-Q4_K_M.gguf <br>• Qwen4-35B-A3B-GSQ-RCO.gguf<br>• Qwen4-35B-A3B-abliterated.gguf |
|            | Qwen4-27B     |                                                                                                  |

### Flash Models

A **Flash** model (e.g., Qwen-Flash) is the lightweight, high-speed, low-cost tier inside a cloud AI model family, built to give instant answers at a fraction of the price of a flagship model. Instead of maximizing deep philosophical reasoning on every single prompt, a Flash model trims down active parameters to prioritize speed (low latency) and affordability—making it ideal for real-time apps, quick summaries and high-volume automation.

For example when you type a simple "*Hello*", a Flash model and a Non-Flash (Flagship) model behave very differently behind the scenes, even though both are just saying hi.
- With a Flash model: the experience feels completely immediate and effortless. The moment you hit send, its time to respond is so fast it feels instantaneous. Because Flash models are built for speed and light everyday tasks, it skips any internal overthinking, and uses a tiny fraction of computing power.
- With a Non-Flash flagship model: there is a noticeable pause, behind the scenes, the system is waking up a massive neural network and running a hidden internal reasoning step, essentially thinking to itself, "The user only said hello without giving me a task yet, so I should greet them warmly and list how I can help." when it finally responds the reply is usually longer and more thorough, offering examples of what you can ask next. That deep thinking makes it brilliant for hard coding or research problems.



## Model Testing

MMLU and HumanEval are a some of the standardized report card exams (benchmarks) used to measure how smart an AI model is at general knowledge and coding. Whenever an AI lab announces a new model—or when someone compresses a model with *Q4_K_M* or *GSQ-RCO*—they run it through these tests to prove how smart it is (or to show how little accuracy was lost during compression). If the score barely drops, you know the compressed model kept its brain intact. In addition to these tests AI Labs themselves also frequently publish new open-source tests when they need to measure a brand-new skill (like agent tool use or video reasoning).

>[!tip]
>When downloading local models you can use these scores to decide and compare between models. A smaller latest 35B-A3B can beat an older much larger model like a 70B model from last year.

### Massive Multitask Language Understanding (MMLU)

This is like a General Knowledge exam. It tests broad academic knowledge and problem-solving across 57 different subjects, ranging from high-school math, US history, and computer science to professional law, medicine, and physics. It consists of roughly 15,900 multiple-choice questions. Scored as a percentage (0% to 100%). A random guess gets 25%, a human expert scores around 89%–90%, and modern flagship models routinely score 88%–92%+.

### HumanEval

This is the Coding exam, it tests whether the AI can actually write working, bug-free Python code from scratch rather than just memorizing code snippets. It gives the model 164 hand-written programming problems (each with a function signature and a plain-English description of what the code should do). The AI has to write the body of the function, and an automated test suite actually runs the code against hidden unit tests to see if it passes. Usually scored as *pass@k*, where *k* is the number of tries the model gets to solve a problem e.g., *pass@1* (the percentage of the 164 problems the AI solves correctly on its very first try). Modern frontier and top open-weight coding models score 85%–95%+ on HumanEval.




## The Economics of AI Business

The AI business is a layered chain that turns raw computing power and data into intelligent software, from physical hardware chips at the bottom, through foundational models in the middle, to user-facing apps and autonomous agents at the top. Different companies monetize infrastructure, intelligence or workflow automation.

### The Infrastructure and Compute

The companies involved here are chipmakers (e.g., NVIDIA, AMD, custom silicon like Google TPUs and AWS Trainium), data center operators, and hyperscale cloud providers (AWS, Microsoft Azure, Google Cloud and Oracle).

Their business is producing and selling high-end GPUs, networking gear and renting out cloud compute clusters by the hour to companies training or running AI models. This layer captures the highest upfront margins because every AI company depends on compute.

NVIDIA makes data-center GPU servers (such as H100, H200 and Blackwell B200/Rubin) used by AI lab companies to train models as well as consumer RTX GPUs (such as the RTX 30xx, 40xx and 50xx series) used at home. AMD is NVIDIA's main rival in both data centers (with offerings such as Instinct MI300X / MI325X / MI350) and consumer graphics cards (Radeon RX and Ryzen AI APUs). Google builds its own Tensor Processing Units (TPU) to train and run Gemini; AWS builds custom data-center chips  (Trainium & Inferentia) to reduce its reliance on NVIDIA GPUs.

#### GPU Renting

GPU renting is the business of leasing high-end AI graphics cards (like NVIDIA H100s, H200s, and Blackwell B200s) by the second, hour or month over the cloud—allowing developers and AI startups to access supercomputer power without spending millions on hardware.

Cloud GPU providers are companies that rent out remote Linux virtual machines and servers equipped with high-performance graphics cards, billed by the minute or hour. Instead of buying expensive hardware yourself, you connect to their servers over the internet to train or run AI models.

A cloud GPU is literally a standard Linux cloud VM with a physical GPU connected to it. Think of it like renting a regular Ubuntu server in the cloud, except the provider attaches a dedicated NVIDIA graphics card (such as an L4, A10G, or H100) directly to that virtual machine. Everything you already know about managing a Linux server stays the exact same: you connect over SSH, and install packages using standard commands like apt, pip, git, or Docker. The only real difference is that the operating system sees a physical GPU alongside its virtual CPU and RAM. Once the NVIDIA drivers and CUDA toolkit are installed any AI software you run inside that VM, such as PyTorch or Ollama, automatically uses that attached GPU.

##### Cloud Hyperscalers

These are massive, general-purpose tech clouds that offer GPU-equipped Linux VMs alongside storage, databases, and enterprise networking. Cloud companies like Oracle, Google and Microsoft provide the massive physical data centers, ultra-fast networking where bare-metal GPU superclusters can be hosted for frontier labs and enterprises to train and run AI or any non AI usage at scale. These providers offer unmatched scale (clusters of 10,000+ GPUs) and enterprise SLAs, but expensive often requiring long-term contracts.

Example offerings:

- Google Cloud Platform (GCP): Compute Engine VMs with NVIDIA L4, A100, H100, and H200 GPUs.
- Amazon Web Services (AWS): EC2 G-series (L4, A10G) and P-series (A100, H100, H200) instances.
- Microsoft Azure: NC-series and ND-series Linux VMs with NVIDIA GPUs.
- Oracle Cloud Infrastructure (OCI): Bare-metal and virtual machine GPU instances.

Frontier AI labs run Linux on bare-metal servers or VMs with these GPUs attached to them, using the exact same underlying software and Python/PyTorch ecosystem that you would use on a single rented cloud GPU. The only major difference is scale and networking. While you might rent one machine with one or eight GPUs inside it, frontier labs rent tens of thousands of those exact machines connected together using Clos network architecture and ultra-fast fiber interconnects (using NVIDIA NVLink, InfiniBand and RoCE technologies) and orchestration software like Kubernetes or Slurm. That GPU networking lets thousands of separate Linux servers pool their GPU memory together so they can train or run massive models that are far too large to fit on a single machine.

##### AI-Focused Cloud Providers

Because hyperscalers are expensive and often sold out, a massive wave of specialized "neo-clouds" emerged to undercut them. These platforms are built specifically for AI developers and offer pre-configured Linux environments ready for machine learning. These companies own their own GPU servers and use a mix of building their own data centers from scratch and leasing physical building space (colocation) from specialized data-center landlords.

Example providers:

- [CoreWeave](https://www.coreweave.com/): Specialized AI infrastructure provider offering high-end NVIDIA GPUs.
- [Crusoe](https://www.crusoe.ai/): Clean-energy-powered AI cloud offering on-demand NVIDIA GPU VMs.
- [Lambda](https://lambda.com/): VMs with datacenter NVIDIA GPUs (RTX 6000 Ada, A100, H100, B200).
- [Nebius](https://nebius.com/): European and US AI cloud offering single GPU VMs and clusters.
- [Paperspace](https://www.paperspace.com/): Cloud GPU machines with pre-configured AI templates.
- [Vultr](https://www.vultr.com/): Cloud compute provider offering fractional and full NVIDIA GPU VMs across global locations.


##### Decentralized GPU Marketplaces

These platforms connect you directly to spare GPUs hosted in smaller data centers or on individual machines at lower prices. Data centers buy GPUs upfront and rent them out continuously 24/7, aiming to pay off the hardware cost within 12 to 24 months and collect pure margin afterward.

Example providers:

- [Vast.ai](https://vast.ai/pricing): Peer-to-peer marketplace renting consumer and datacenter GPUs (RTX 4090, RTX 5090, A100, H100).
- [RunPod](https://www.runpod.io/pricing): On-demand Linux VMs and GPU containers billed by the minute.
- TensorDock (rebranded to [lighting.ai](https://lightning.ai/pricing)): Acts as a middleman aggregating idle GPU servers from independent data centers, colocation facilities, and smaller operators across different global locations.
- [Akash Network](https://akash.network/pricing/gpus/): a decentralized, open-source cloud compute marketplace (often called decentralized supercloud) that connects people who need GPUs with independent data centers and server owners via a blockchain-backed reverse auction.
- [Salad](https://salad.com/pricing/): consumer-powered, peer-to-peer distributed GPU cloud that aggregates idle home gaming PCs worldwide into an ultra-cheap compute network for AI inference. Salad has zero data-center real estate or cooling overhead, gamers supply the GPUs by installing a lightweight desktop app on their Windows PCs that silently rents out their idle GPU in a sandboxed container, paying them in store credit, gift cards or PayPal cash.


### The Foundation Model and Applications

Training a frontier model requires massive upfront capital expenditure. The companies involved are Frontier labs such as OpenAI, Anthropic, Google DeepMind, xAI, Meta, Alibaba and Mistral.

Their business is to develop the AI models and sell access to consumers through subscription, API and token billing by charging developers per million input/output tokens (often hosted directly or through enterprise gateways like AWS Bedrock and Google Vertex AI).

Companies like Meta and Alibaba release open models for free to drive ecosystem adoption and sell paid cloud hosting or enterprise support around them. Why do these companies give any models away for free?

1. Ecosystem & Cloud Revenue: If developers build apps on your free model, they are much more likely to pay for your Cloud models when their app grows and need scaling.
2. Commoditizing Competitors: Meta gives Llama away for free so that OpenAI and Google can't monopolize AI—if everyone has access to great free AI, nobody can charge outrageous prices for basic intelligence.
3. Free R&D: Thousands of open-source developers find bugs, build speed optimizations, and invent new techniques on open models that the big labs then adopt for their own flagship systems.

**Are AI companies really making money from subscription?**

They bring in billions of dollars in revenue from subscriptions, but they lose money on power users and make the bulk of their actual profit from business API usage. When you look at the financial filings for companies like Anthropic and OpenAI, consumer subscriptions ($20/month or $200/month plans) are mostly a marketing funnel and loss leader, while the real business engine sits elsewhere. The real money comes from API & Enterprise Usage

For both Anthropic and OpenAI, individual consumer subscriptions are a minority of the business:
- Usage-Based APIs (~80% of revenue): According to Anthropic's 2026 IPO filings, roughly 79%–80% of its revenue ($26.3 billion in the first nine months of 2026) comes from businesses and developers paying per token through APIs and cloud platforms (e.g., AWS Bedrock and Google Cloud Vertex). 
- Subscriptions (~20% of revenue): Consumer and team subscriptions made up only about 20%–21% of Anthropic's revenue ($6.9 billion over the same period). OpenAI shows a similar shift, with enterprise contracts and API usage overtaking consumer ChatGPT subscriptions as its primary growth driver. 

**Why the monthly $20 and $200 subscriptions often lose money?**

From a business perspective, flat-rate subscriptions work like a gym membership (or an all [inclusive resort](https://www.youtube.com/watch?v=DDDOSfNNxRQ)) they only turn a profit if most people barely use them. Both businesses sell an "all-you-can-eat" pass at a flat rate, hoping that light users will subsidize the heavy users.
- Power users burn way more than they pay: If you max out a $20/month plan or run autonomous coding agents (like Claude Code or Codex) heavily on a $200/month plan, you can easily consume thousands of dollars' worth of raw GPU compute in a single month.
- Strict rate limits exist to stop the bleeding: That is why Claude, ChatGPT, and Gemini constantly enforce rolling 5-hour message caps and throttle heavy users—without those limits, a single power user could cost the company thousands of dollars on a $20 a month plan.

**Are these companies profitable overall?**

They are profitable per answer, unprofitable overall because answering a single prompt actually has high gross margins (around 80%–85% on API tokens). However, because these labs spend tens of billions of dollars training the next generation of models, paying top researchers, and subsidizing free/cheap consumer tiers, these companies operate at overall net losses—relying on investor funding or public stock offerings to fund the race.

Companies like Google don't need Gemini subscriptions to pay for everything on their own; they bundle Gemini into their other products like Google Workspace, Android and Google Cloud contracts to protect their core search and cloud businesses. So the $20/month subscription is heavily subsidized. You are essentially getting discounted access while the companies make their real margins charging businesses per token—and betting that future AI breakthroughs will eventually pay back the massive upfront cost of building the models. 


### The Investment Cost Analysis

AI economics comes down to three hardware bottlenecks; memory capacity, compute time and bandwidth. To see how these numbers translate into the real world, let's look at the actual hardware, memory and dollar costs required to run (serve) the AI models.

GPU memory is consumed in to ways:
- **Running** a model (inference) takes ~0.6–2 GB of VRAM per 1B parameters
- **Training** takes upto 10x more (~16–20 bytes per parameter) to hold weights, gradients, optimizer states and activations.

Running an AI model only requires loading the weights + conversation memory (KV cache) (without the massive optimizer states needed during training), the memory rule of thumb is simpler:
- 16-bit (Full Cloud Quality): ~2 GB of VRAM per 1 billion parameters.
- 4-bit (Local Compressed Quality): ~0.6 GB of VRAM per 1 billion parameters.

#### Single Machine

This setup has anywhere between  16 GB – 128 GB GPU Memory. This can only **train** tiny models under 500M–1B parameters from scratch (e.g., training a 125M nanoGPT on 10B tokens takes ~1–2 days), or 7B–70B models via QLoRA fine-tuning (fine-tuning an 8B model on 50k examples takes 2–10 hours).

The same setup can only **run** small models like Llama 3.1 8B or Qwen 3 8B (~6 GB VRAM at 4-bit) up to mid-size MoE models like Qwen4-35B-A3B or Gemma 4 26B-A4B (~18–24 GB VRAM at 4-bit). At current market value (Nov 2026) the GPU prices are as follows:

Buy cost:
- $2,500 – $6,000 for a consumer workstation (1× NVIDIA RTX 5090 32 GB or Mac Studio 64–128 GB)
- $8,000 – $16,000 for a prosumer build (1× RTX PRO 6000 96 GB).

Rent cost:
- $0.50 – $1.50 / hour (L4, A10G, or single A100).

Networking Cost:
- $0 since everything communicates inside one motherboard's PCIe bus.


#### Single Enterprise Server Node

This setup has 8× GPUs in a single server providing 640 GB – 1.4 TB VRAM. This can **train** a small domain foundation models (1B–3B parameters) from scratch (e.g., training a 1.5B model on 100B tokens takes 2–4 days), plus full-precision fine-tuning on 7B–70B models. It can **run** frontier MoE models like DeepSeek-V3 (671B total, 37B active, ~400–700+ GB VRAM). Batching hundreds of concurrent users on that $35–$45/hr server lets API hosts sell tokens at $0.50 – $2.00 per million tokens.

Buy cost:
- $250,000 – $400,000 upfront (8× NVIDIA H100 or H200)
- Additional running cost of 6 – 10+ kW of continuous power and cooling.

Rent cost:
-  $20 – $45 / hour ($2.50–$5.50 per GPU/hr). At this rate-compared to buying-breaking even on a $280k purchase at $20/hr takes 14,000+ hours (about 20 months of continuous 24/7 100% load) before counting electricity or 12–18 month hardware depreciation.

#### Multi-Node Data-Center Clusters

Once a model or training run is too big for one 8-GPU server, GPUs must synchronize gradients or share model layers across separate server racks over the network. Clusters require high speed 400 Gbps to 800 Gbps switches, optical transceivers and cabling.

This is hyperscale 100 – 16,000+ GPUs in clusters or pos. This **runs** commercial cloud giants like ChatGPT and Claude (estimated 200B–1T+ parameters) across GPU pods with 400 GB to 2,000+ GB of ultra-fast VRAM per single instance of the model—plus hundreds of gigabytes of extra VRAM just to hold the live conversation memories (KV caches) of thousands of concurrent users.

Buy cost:
-  $40 million – $500+ million upfront across rows of server racks, substations and liquid cooling (or $500,000 – $1,000,000+ per multi-node serving pod). This cost is derived from standard server OEM pricing (such as NVIDIA DGX H100/H200/B200 8-GPU nodes at ~$300K–$500K+ per server) plus data-center power/cooling buildout costs (~$10M–$15M per megawatt). Ref [amcompute](https://www.amcompute.com/insights/ai-cluster-cost-breakdown-opex-tco-payback).
- Additional networking cost: 15%–25% of total cluster CapEx ($5,000 – $10,000+ per GPU, or $80M – $150M+ in networking hardware alone on a 16,000-GPU build) for 400–800 Gbps NVIDIA Quantum InfiniBand or Spectrum-X Ethernet switches, optical transceivers and fiber across racks. This cost estimate is a standard AI cluster BOM (Bill of Materials) benchmarks from semiconductor and networking analysts for non-blocking 400G/800G cluster network. References; [amcompute](https://www.amcompute.com/insights/ai-cluster-cost-breakdown-capex), [onesourcecloud](https://www.onesourcecloud.net/cms/gpu-networking-cost-estimation.html) and [vitextech](https://www.vitextech.com/blogs/blog/the-complete-guide-to-upgrading-ai-data-centers-from-400g-to-800g).

Operation cost: Because a $350,000 8× H200 server costs roughly $35–$45/hour to operate (including hardware amortization, electricity, and data-center cooling) and can generate roughly 3,000 to 6,000 tokens per second across batched users:
- A typical 1,000-word ChatGPT reply costs OpenAI only about $0.001 to $0.005 in raw GPU compute.
- However, a heavy Claude Code or Deep Research session that reads 100,000 tokens of your codebase and thinks for 30 seconds can burn $0.50 to $3.00+ in raw GPU time—meaning a $20/month user can easily cost the company more than they pay which is why a few dozen heavy sessions can easily wipe out a $20/month subscription forcing flat $20/month consumer subscriptions to rely on rate limits and enterprise API subsidies.

Rent cost:
- $2.00 – $4.50 per GPU/hour on large reserved cluster contracts.


