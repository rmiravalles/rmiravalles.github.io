---
layout: post
title: "Working with LLMs Locally: A Practical Guide to Ollama"
tags: [llm, ai, ollama, privacy, devops]
---

# Working with LLMs Locally: My first steps with Ollama

Hello!

I'm back to the blog after almost four months. I always say I'll follow a regular posting schedule, but I never seem to stick to it. I also never write about what I said I was going to write about. I said I was going to write an article about ArgoCD, but here we are with a completely different topic: working with LLMs locally using Ollama.

A few days ago, the one and only, the great [Gwyneth Peña-Siguenza](https://www.youtube.com/@MadeByGPS), better known as GPS, published a video about the skills we should pay attention to in 2027. One of them is learning and understanding how to work with AI locally. You can watch the video here:

{% include youtube.html id="tv-QmdtRKuI" %}

You should listen to her. It's not only about tech and hard skills. She always talks about other equally, or maybe more, important skills, like learning how to learn. She's an avid reader too, and is always suggesting great books.

I'm taking her advice seriously and diving into the world of local AI development with [Ollama](https://ollama.com).

I've built a very simple local AI setup using Ollama, and in this article, I'll share some of what I've learned along the way.

## Local vs. Cloud-Hosted LLMs

Most of us today rely on AI for a wide range of tasks, from content generation and code completion to data analysis. We are very familiar with AI solutions that live in the cloud and can be accessed through APIs and web interfaces. If you've been using them extensively, you may have noticed the steep costs of talking to LLMs hosted on remote servers. The tokens sent to the servers and the responses sent back can quickly add up, and the end-of-month bill can sometimes be quite shocking. The key takeaway is that all the thinking happens on those remote servers owned by large AI companies. Your computer is mostly just sending and receiving data, not doing the heavy lifting itself.

Local AI, on the other hand, brings the computation to your own machine. Instead of sending data to remote servers, you run the models locally, leveraging your own hardware for inference. This approach has several advantages, particularly in terms of cost, privacy, and control.

## What do you need to run LLMs locally?

Running LLMs locally requires that you give some thought to both hardware and software requirements. Unlike cloud-based solutions, where the provider handles the heavy lifting, local setups demand that your machine is capable of performing inference efficiently. Let's break down what you'll need to get started.

## Hardware requirements

When it comes to hardware, the most critical component for local LLM inference is the GPU. While CPUs can handle smaller models, GPUs significantly accelerate the process, especially for larger models. For the model to run on your computer, it has to fit into your available memory, whether that's GPU memory or system RAM. Besides the model itself, you'll also need enough memory to hold the context: everything you typed and everything the model generated during the conversation. In Ollama, you can set the context size to balance memory usage and performance. More on that later.

My laptop isn't powerful at all. It doesn't have a GPU, so I have to rely on the CPU for inference. While this is feasible for smaller models, performance is slower than with a GPU-accelerated setup. If you find yourself in a similar situation, consider using quantized models or models with fewer parameters to keep inference times reasonable.

## Quantization is your ally

**Quantization** is a way to make an AI model smaller by storing its weights with less precision.

Think of it like rounding a number: instead of storing `3.14159265`, you store something closer to `3.14`. You lose a little detail, but it will take less space.

For local AI, quantization can:

- **Reduce memory use**, so a model is more likely to fit in your RAM or GPU (or CPU) memory.
- **Speed up responses**, especially when less data needs to be moved through memory.
- **Make larger models practical** on computers that couldn’t otherwise run them.

The trade-off is that lower precision can reduce answer quality. A **4-bit model** generally uses less memory than an **8-bit model**, but may lose more accuracy. For most use cases, a model with 4-bit quantization strikes a good balance between memory efficiency and performance.

I'll explain how to choose a model and quantization level for your local setup in a bit.

## The software

Today, the most popular software for running LLMs locally is undoubtedly [Ollama](https://ollama.com). Ollama greatly simplifies the process of deploying and interacting with local LLMs. Let's understand why.

Ollama provides a unified interface for managing models, running inference, and serving APIs locally. It abstracts away much of the complexity involved in setting up and optimizing LLMs on your own hardware.

## Installing Ollama

On my Ubuntu machine, I installed Ollama using the following command:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```
For Windows or macOS, you can install a desktop application with a graphical interface for managing and running local LLMs without using the command line. For Linux, command-line installation is the primary method. There is also a desktop application for Linux called [Ollie](https://github.com/MedGm/Ollie), but I'm happy with the command-line approach for now.

## Choosing a model

Ollama offers a wide variety of pre-trained models that you can find in its [model repository](https://ollama.com/search). You can filter your search by model location (local or cloud), capabilities, or size.

The most common file format you'll find is **GGUF**. It is optimized for efficient loading and inference on local hardware. It packs the model's weights, tokenization details, and settings into a single file, making the model easier to manage and deploy locally.

### Understanding the nomenclature

There's a huge number of models you can choose from in Ollama's repository. The names can seem cryptic at first, but they usually convey important information about the model.

Since I was just starting to experiment with local LLMs and wasn't sure whether my machine could handle them, I looked for a very small model. This is the one I chose: `qwen2.5:1.5b`.

This is version `2.5` of the Qwen model family. The `1.5b` indicates that the model has 1.5 billion parameters, making it small and suitable for local experimentation on modest hardware. The model is only 986 MB. The Qwen family of large language models is very popular and widely used in local AI deployments.

If you search for the `qwen` family in the model repository, you'll find names such as `qwen2.5:0.5b-base-q4_K_M`. This refers to a 0.5-billion-parameter base model that uses 4-bit quantization with the `K_M` variant of the quantization scheme.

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

The model file itself is a set of numbers representing the model's weights and parameters. To make it useful, you need an inference engine that can load these numbers into memory, perform computations, and generate predictions from input prompts. Ollama provides this inference engine and handles the low-level details so you can focus on interacting with the model rather than managing its internal mechanics. Ollama's core inference mechanism is [llama.cpp](https://github.com/ggml-org/llama.cpp), a highly efficient LLM inference engine optimized for local use and widely used in other local AI applications.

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
> Ollama takes care of everything related to running the model locally, from loading the model into memory to executing the inference computations efficiently. It's super cool!

## My tiny Ollama local chat project

To get started with Ollama, I created [a small local chat project](https://github.com/rmiravalles/ollama-local-chat) that leverages the Ollama API server to interact with local LLMs. It's a Flask application that provides a simple interface for chatting with the models running on my local machine.

You can try it yourself by cloning the repository:

```bash
git clone https://github.com/rmiravalles/ollama-local-chat
```
Follow the instructions in the repository's README to set up and run the application locally.

When you run the application, you can choose between two models: `qwen2.5:1.5b` and `qwen-zen`. They are essentially the same, except that `qwen-zen` is customized to behave as a serene Zen monk. This is done with the help of a [Modelfile](https://docs.ollama.com/modelfile). A Modelfile allows you to define model-specific configurations, system prompts, and other settings that tailor the model's behavior to your needs. For this customized model, I also set the context length to balance memory use with longer conversations.

## Conclusion

If you're serious about learning AI, learning how to run AI locally is an essential skill worth investing time in. It allows you to experiment freely, maintain control over your data, reduce costs, and build a deeper understanding of how these models work under the hood.

Expect more articles on AI on the blog soon!

## Protomartyr

My articles always end with some music recommendations. This one is a recent discovery, and I'm loving it! [Protomartyr](https://protomartyrband.com/) is a Detroit post-punk band that recently released a strangely unusual concept album called **Hotel Usona**.

{% include youtube.html id="hUmCPTQXWZI" %}
