---
layout: post
title: "Working with LLMs Locally: A Practical Guide to Ollama"
tags: [llm, ai, ollama, privacy, devops]
---

# Working with LLMs Locally: My first steps with Ollama

Hello!

I'm back to the blog, after almost four months. I always say I'll follow a regular posting schedule, but I never seem to stick to it. I also never write about what I said I was going to write about. I said I was going to write an article about ArgoCD, but here we are, with a completely different topic: working with LLMs locally using Ollama.

A few days ago, the one and only, the great [Gwyneth Peña-Siguenza](https://www.youtube.com/@MadeByGPS), better known as GPS, published a video where she talks about the skills we should pay attention to for the coming year of 2027. One of them is learning and understanding how to work with AI locally. You can watch the video here:

{% include youtube.html id="tv-QmdtRKuI" %}

You should listen to her. It's not only about tech and hard skills. She always talks about other equally, or maybe more, important skills, like learning how to learn. She's an avid reader too, and is always suggesting great books.

I'm taking her advice seriously and diving into the world of local AI development with [Ollama](https://ollama.com).

I've built a very simple local AI setup using Ollama, and in this article, I'll share some of what I've learned along the way.

## Local vs. Cloud-Hosted LLMs

Most of us today rely on AI for a wide range of tasks, from content generation and code completion to data analysis. We are very familiar with AI solutions that live in the cloud, that can be accessed via APIs and web interfaces. And if you've been using them extensively, you may have noticed the steep costs of talking to LLMs that live on servers far away. Those tokens that get sent to the servers, and those responses that come back can quickly add up, and the bill in the end of the month can sometimes be quite shocking. The most important takeaway from here is  that all the thinking happens in those remote servers owned by the big AI companies. Your computer is mostly just sending and receiving data, not doing the heavy lifting itself.

Local AI, on the other hand, brings the computation to your own machine. Instead of sending data to remote servers, you run the models locally, leveraging your own hardware for inference. This approach has several advantages, particularly in terms of cost, privacy, and control.



## What do you need to run LLMs locally

Running LLMs locally requires that you give some thought to both hardware and software requirements. Unlike cloud-based solutions, where the provider handles the heavy lifting, local setups demand that your machine is capable of performing inference efficiently. Let's break down what you'll need to get started.

## Hardware requirements

When it comes to hardware, the most critical component for local LLM inference is the GPU. While CPUs can handle smaller models, GPUs significantly accelerate the process, especially for larger models. Additionally, having sufficient RAM and fast storage will ensure smooth operation and quick model loading times.

My laptop isn't powerful at at all. It doesn't have a GPU, which means I have to rely only on CPU for inference. While this is feasible for smaller models, it comes with slower performance compared to GPU-accelerated setups. If you find yourself in a similar situation, consider using quantized models or smaller parameter models to keep inference times reasonable.

## Quantization is your ally

**Quantization** is a way to make an AI model smaller by storing its numbers with less precision.

Think of it like rounding a number: instead of storing `3.14159265`, you store something closer to `3.14`. You lose a little detail, but it will take less space.

For local AI, quantization can:

- **Reduce memory use**, so a model is more likely to fit in your RAM or GPU (or CPU) memory.
- **Speed up responses**, especially when less data needs to be moved through memory.
- **Make larger models practical** on computers that couldn’t otherwise run them.

The trade-off is that lower precision can reduce answer quality. A **4-bit model** generally uses less memory than an **8-bit model**, but may lose more accuracy.

I'll explain how to choose a model and quantization level for your local setup in a bit.

## The software

Today, the most popular software for running LLMs locally is undoubtedly [Ollama](https://ollama.com). Ollama simplifies a lot the process of deploying and interacting with local LLMs. Let's understand why.

Ollama provides a unified interface for managing models, running inference, and serving APIs locally. It abstracts away much of the complexity involved in setting up and optimizing LLMs on your own hardware.

## Installing Ollama

In my Ubuntu machine, I installed Ollama using the following command:

```bash
curl https://ollama.ai/install.sh | sh
```
For Windows or Mac, you can install a desktop application, where you get a graphical interface to manage and run local LLMs without using the command line. For Linux, the command-line installation is the primary method. I just saw there is a desktop application for Linux called [Ollie](https://github.com/MedGm/Ollie). I'm happy with the command-line approach for now.

## Choosing a model

Ollama offers a wide varied of pre-trained models that you can find in their [model repository](https://ollama.com/search). You can filter your search by whether you want a local or a cloud model, by capabilities, or by size.

The most common file format you'll find is the **GGUF** format, which stands for "GGML Unified Format." This format is optimized for efficient loading and inference on local hardware. It packs the model's weights, tokenization details, and settings into a single file, making it easier to manage and deploy locally.

### Understanding the nomenclature

There's a huge number of models you can choose from in Ollama's repository. The names can seem cryptic at first, but they usually convey important information about the model.

Since I'm just starting playing around with local LLMs, and wasn't sure if my machine could handle it, I looked for a super small model. This is the one I chose: `qwen2.5:1.5b`.

This is version `2.5` of the `qwen` model family. The `1.5b` indicates that this model has 1.5 billion parameters, making it relatively small and suitable for local experimentation on modest hardware. This model's size is only 986 MB.The `qwen` family of large language models is very popular and widely used in local AI deployments.

My suggestion is not to overthink the model choice at the beginning. You can simply ask your AI companion for recommendations based on your hardware capabilities and the type of tasks you want to perform.

Once you choose the model, you can download it to your machine using the Ollama CLI. Run this command:

```bash
ollama run qwen2.5:1.5b
```
This will download the model if it’s not already on your machine and start running it. You can then interact with the model through the command line.

If you want to simply download the model without running it immediately, you can use the `ollama pull` command:

```bash
ollama pull qwen2.5:1.5b
```

## The inference engine

The model file itself is only a bunch of numbers representing the model's weights and parameters. To make it useful, you need an inference engine that can load these numbers into memory, perform computations, and generate predictions based on input prompts. Ollama provides this inference engine, handling all the low-level details so you can focus on interacting with the model rather than managing its internal mechanics. The core mechanism used by Ollama is llama.cpp, a highly efficient implementation of the LLaMA model family optimized for local inference.

## The Ollama API server

The Ollama API server allows you to interact with your local models over HTTP. Once the server is running, you can send requests to it from any client that can make HTTP requests, such as `curl` or a web application. This makes it easy to integrate local LLMs into your own projects without relying on external APIs.

To start the Ollama API server, run the following command:

```bash
ollama serve
```
You can then send HTTP requests to the server to interact with your local models. Try this one using `curl`:

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "qwen2.5:1.5b",
  "prompt": "Hello, how are you?",
  "stream": false
}'
```
Ollama takes care of everything related to running the model locally, from loading the model into memory to executing the inference computations efficiently. It's super cool!

## My tiny Ollama local chat project

To get started with Ollama, I created [a small local chat project](https://github.com/rmiravalles/ollama-local-chat) that leverages the Ollama API server to interact with local LLMs. It's a Flask application that provides a simple interface for chatting with the models running on my local machine.

You can try it yourself by cloning the repository:

```bash
git clone https://github.com/rmiravalles/ollama-local-chat
```
Follow the instructions in the repository's README to set up and run the application locally.

When you run the application, you can choose between two models: `qwen2.5:1.5b` and `qwen-zen`. They are the same in essence, with the difference being that `qwen-zen` is customized to behave as a serene zen monk. This is done with the help of a [Modelfile](https://docs.ollama.com/modelfile). A Modelfile allows you to define model-specific configurations, system prompts, and other settings that tailor the model's behavior to your needs.

## Conclusion

If you're serious about learning AI, then learning how to run local AI is an essential skill you should consider investing time in. It empowers you to experiment freely, maintain control over your data, save on costs, and build a deeper understanding of how these models work under the hood.

Expect more articles on AI here in the blog soon!

## Protomartyr

My articles always end with some music recommendations. This one is a recent discovery, and I'm loving it! [Protomartyr](https://protomartyrband.com/) is a post-punk band from Detroit that recently released this strangely weird concept album called **Hotel Usona**.

{% include youtube.html id="hUmCPTQXWZI" %}
















### Setting Up a Local API Server

```bash
# Start Ollama server
ollama serve

# In another terminal, make API requests
curl http://localhost:11434/api/generate -d '{
  "model": "mistral",
  "prompt": "What is machine learning?",
  "stream": false
}'
```

## Real-World Example: ollama-local-chat

To illustrate these concepts in practice, I've built **[ollama-local-chat](https://github.com/rmiravalles/ollama-local-chat)**, a project that demonstrates local LLM deployment in a practical application.

### What It Does

ollama-local-chat is a local chat interface that connects to your Ollama instance, providing:

- **Web-based chat UI**: Clean, responsive interface for interacting with local LLMs
- **Conversation history**: Maintains context across multiple turns
- **Model switching**: Easy toggling between different models on your Ollama server
- **Flexible configuration**: Configure models, system prompts, and parameters

### Why This Project?

It demonstrates several key patterns:

- **API integration**: How to connect web applications to Ollama's HTTP API
- **Cost efficiency**: Running unlimited conversations without API charges
- **Privacy-first design**: All data stays on your local network
- **Developer experience**: Building AI applications without cloud vendor lock-in

### Getting Started with ollama-local-chat

```bash
# Clone the repository
git clone https://github.com/rmiravalles/ollama-local-chat
cd ollama-local-chat

# Install dependencies
npm install

# Start Ollama server (in another terminal)
ollama serve

# Run the application
npm run dev

# Access at http://localhost:3000
```

## Practical Considerations for Production

### Model Selection

- **Fast & lightweight**: Mistral 7B, Neural Hat 7B
- **Balanced**: Llama 2 13B, Mistral Medium
- **Most capable**: Llama 2 70B (if you have the hardware)

### Optimization Strategies

1. **Quantization**: Use 4-bit or 8-bit quantized versions to reduce memory
2. **Context windowing**: Shorter context = faster inference
3. **Batch processing**: Process multiple requests together when possible
4. **GPU optimization**: Use CUDA, Metal (Apple), or ROCm depending on your hardware

### Monitoring and Maintenance

- Track inference times to identify bottlenecks
- Monitor GPU/CPU utilization and temperature
- Plan for model updates and driver compatibility
- Implement proper error handling and fallback strategies

## Conclusion

Running LLMs locally with Ollama isn't just a cost-saving measure—it's a paradigm shift in how you can build AI applications. You gain control, privacy, and independence from service providers, while dramatically reducing operational costs.

Whether you're experimenting with AI, building production applications, or working with sensitive data, local LLMs deserve serious consideration. The barrier to entry has never been lower, and tools like Ollama have made it accessible to developers of all levels.

Start small: download Ollama, run a model, and experience the speed and simplicity of local inference. You might be surprised by what becomes possible when you bring the LLM to your machine rather than sending your data to the cloud.

