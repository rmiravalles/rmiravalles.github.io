---
layout: post
title: "GitOps Principles"
tags: [kubernetes, gitops, devops]
---
# GitOps Principles

## Table of Contents

- [GitOps Principles](#gitops-principles)
  - [Table of Contents](#table-of-contents)
  - [What is GitOps?](#what-is-gitops)
  - [The four principles of GitOps](#the-four-principles-of-gitops)
    - [1. The entire system is described declaratively](#1-the-entire-system-is-described-declaratively)
    - [2. The desired state of the system is versioned and stored in Git](#2-the-desired-state-of-the-system-is-versioned-and-stored-in-git)
    - [3. Approved changes to the desired state are automatically applied to the system](#3-approved-changes-to-the-desired-state-are-automatically-applied-to-the-system)
    - [4. Software agents continuously reconcile the actual state of the system](#4-software-agents-continuously-reconcile-the-actual-state-of-the-system)
  - [GitOps vs. the traditional push model](#gitops-vs-the-traditional-push-model)
  - [The advantages of the pull model](#the-advantages-of-the-pull-model)
  - [From deployment to continuous reconciliation](#from-deployment-to-continuous-reconciliation)
  - [Conclusion](#conclusion)

Hello again! Long time no see!

We were all very much looking forward to watch the eclipse yesterday, but unfortunately the weather didn't cooperate. We had beautiful sunny weather in the morning, but by the time of the eclipse, clouds had rolled in and we couldn't see anything. It was a bit disappointing, but in the end we had a great time together.

It's been way too long since my last post. I'm super excited to be back and to be writing this one in particular. I've been exploring the GitOps way for a while now, and I wanted to share some of the things that I've learned along the way. I hope to publish a series of articles dedicated to GitOps, starting with the principles that define it, then moving on to the basics of ArgoCD, the tool I've been using the most lately.

I still love physical books. Most of my book collection now is composed of e-books, but every now and then I like to buy a physical book. One of my latest acquisitions is a book called [Implementing GitOps with Kubernetes](https://www.packtpub.com/en-us/product/implementing-gitops-with-kubernetes-9781835884232), written by Artem Lajko and Pietro Libro. Highly recommended if you want to learn about modern ways of delivering software to production. It inspired me to write this article, and to dive deeper into the GitOps world and practices. Understanding GitOps is also a necessity now, since we are implementing it at work.

There's already a lot of content written about GitOps. Maybe this one won't add anything new to the conversation, but I felt like writing it down anyway. It's a good way to organize my thoughts and to start conversations with others about the topic.

## What is GitOps?

GitOps is a way of managing infrastructure and applications by treating **Git as the single source of truth**. This means that the desired state of your infrastructure and applications is defined in Git, rather than being defined by whatever happens to be running in the Kubernetes cluster. If your infrastructure definition is stored in Git, you can easily track changes, roll back to previous versions, and collaborate with others. This is a huge improvement over the traditional way of managing infrastructure, where changes are made directly in the cluster and can be difficult to track and manage. If you need to perform any changes to the infrastructure, you make these changes declaratively in your manifests and store them in Git, and then the GitOps tool will automatically apply those changes to the cluster. Ideally, you'll never change anything directly in the cluster. If it should happen, the GitOps tool will detect the change and revert it back to the desired state defined in Git.

The term "GitOps" was coined by Alexis Richardson, the co-founder of Weaveworks in 2017, and it has since become a popular approach to managing infrastructure and applications. GitOps can be considered as a natural evolution of the DevOps approach, which emphasizes collaboration, automation, and continuous delivery.

> It's important to emphasize that GitOps **IS NOT** a replacement for DevOps. GitOps is an enhanced way to implement DevOps practices, and it can be used in conjunction with other DevOps tools and practices. Moreover, as DevOps is not a tool or a technology, GitOps is not a tool or a technology either.

## The four principles of GitOps

The GitOps approach to manage infrastructure is commonly described through four core principles, which are:

1. **The entire system is described declaratively**
2. **The desired state of the system is versioned and stored in Git**
3. **Approved changes to the desired state are automatically applied to the system**
4. **Software agents continuously reconcile the actual state of the system with the desired state**

Let's take a closer look at each of these principles.

### 1. The entire system is described declaratively

Everything required to run the system is described declaratively: applications, infrastructure, configuration, policies, and dependencies. A declarative configuration describes what the desired end state should be, rather than describing the individual steps needed to get there.

This differs from the imperative approach, where you define a series of commands to be executed in order to reach the desired state. In a declarative approach, you simply define the desired state, and the system takes care of figuring out how to achieve that state.

In Kubernetes, an imperative approach would be to run a series of `kubectl` commands to create resources. In a declarative approach, you would define the desired state of the resources in YAML manifest files, and then apply those manifests to the cluster. If you wanted to change the configuration, you would simply update the manifests and apply them again. The Kubernetes controllers would figure out how to make the current state match the desired state described in the manifests.

This is important because it allows for a more predictable and reproducible system. If you have a declarative configuration, you can easily recreate the system from scratch, or roll back to a previous state if something goes wrong.

### 2. The desired state of the system is versioned and stored in Git

The declarative configuration is stored in a version-control system such as Git. Every change therefore has a history: **who changed it, what changed, and when**.

This gives GitOps an important advantage over manually managed environments. A configuration change becomes a normal Git change that can go through pull requests, reviews, automated tests, and approval processes.

Git also provides a natural audit trail and makes it possible to roll back to a previous stable state.

### 3. Approved changes to the desired state are automatically applied to the system

Once a change is merged into Git, automation takes care of applying it to the environment.

This is where GitOps differs significantly from a traditional deployment process. Instead of an operator or CI pipeline directly modifying the cluster, a GitOps controller continuously observes Git and the cluster and works to make the actual state match the desired state. One such controller is [ArgoCD](https://argo-cd.readthedocs.io/en/stable/), and we'll be exploring it in more detail in future articles.

### 4. Software agents continuously reconcile the actual state of the system

GitOps is not simply "deploying from Git." A key principle is **continuous reconciliation**.

The controller continuously compares:

**Desired state in Git → Actual state in Kubernetes**

If they differ, the controller takes action to correct the difference.

This means that GitOps can also detect and recover from configuration drift. If someone manually changes a resource in the cluster, the GitOps controller can detect that the cluster no longer matches Git and reconcile it back to the desired state.

## GitOps vs. the traditional push model

In a traditional **push model**, a CI/CD pipeline typically performs the deployment by pushing changes directly to the cluster. The pipeline is responsible for building, testing, and, finally, deploying the application to the cluster.


![Push model](../assets/images/push-model.png)


The deployment system needs credentials and network access to the cluster. The pipeline actively **pushes** changes into the environment.

With GitOps, the model is reversed.


![Pull model](../assets/images/pull-model.png)


The controller runs inside — or has access from within — the environment and **pulls** the desired configuration from Git. It then continuously reconciles the cluster with that configuration.

## The advantages of the pull model

The pull model provides several important benefits.

**Security:** CI/CD systems don't necessarily need direct administrative credentials to the cluster. The GitOps controller can be the component responsible for cluster access.

**Auditability:** Changes to production are represented as Git commits and pull requests rather than being hidden inside pipeline executions or manual commands.

**Consistency:** The same declarative configuration can be used to reproduce environments and avoid configuration differences between clusters.

**Drift detection:** The system doesn't stop after deployment. It continuously checks whether the actual environment still matches the desired state.

**Rollback:** Reverting a Git commit can return the environment to a previous declared state.

**Separation of concerns:** CI can build and test an application, while the GitOps controller is responsible for deploying and maintaining the desired state.

## From deployment to continuous reconciliation

The biggest conceptual change is that GitOps turns deployment from a **one-time action** into a **continuous process**.

A traditional deployment is a one-time action: you build, test, and deploy an application, and then you hope that it continues to run as expected.

In GitOps, the deployment is a continuous process: the system is always checking whether the actual state matches the desired state, and if it doesn't, it takes action to correct it. This means that you can be confident that your system is always in the desired state.

That shift — from **pushing changes** to **continuously reconciling desired state** — is at the heart of GitOps.

## Conclusion

We can now say that mostly everything can be represented as code, and if it can be represented as code, it can take advantage of the benefits of version control. Add to this mix an agent that's continuously observing the Git repository and the Kubernetes cluster, to make sure everything is in sync. This is GitOps in a nutshell. It's a jump forward in the way we manage infrastructure and applications. It guarantees less headaches, and less worries about the state of the system. GitOps is the way to go. Don't touch the cluster directly, let the GitOps controller do it for you, and be happy.

In the next article, we'll explore ArgoCD. I started my GitOps learning journey with FluxCD, and I still love it. The circumstances, however, made me switch to ArgoCD, and I must say that it's been a joyful ride up until now.

As always, let's finish with some music. I'm a big fan of Shoegaze, and even though it was popular in the 80s and 90s, it never actually went away. I've been listening to [They Are Gutting a Body of Water](https://theyareguttingabodyofwater.bandcamp.com/) a lot lately. Someone said they are "the most important band in modern Shoegaze". It may be true.

{% include youtube.html id="aCTbA700hCE" %}