# Virtualisation Basics

Virtualisation was created to optimize computer components to reduce costs and build flexible, sclable systems.

## Learning Objectives

- Understand why managing applications on individual physical servers is inefficient.
- Learn how vitualization addresses hardware utilization and scalability challenges.
- Understand the components of a lab machine.
- Learn how containers have further optimized hardware utilization for applications.

## Overview

Before virtualization, the rule of thumb was:

"One server = One application"

Each machine would have a clear purpose, such as hosting a website or storing data. As more services were added, the number of physical servers increased resulting in a multitude of issues such as:

- High Cost
- Low Utilization
- Slow Deployment
- Hard to scale

A vitualization layer, called a **hypervisor**, was introduced to act as a split between lab machies and allowed each virtual computer to act independently.

## Hypervisor

A **hypervisor** is the core technology behind virtualization. The software that allows the creation and managing of lab machines.

A piece of software that:

- Divides a physical computer into multiple virtual ones.
- Gives each lab machine its own share of CPU, memory, and storage.
- Keeps things isolated and safe.
- Manages the lifecycle of lab machines.

Hypervisors have 2 types of implementation:

Type 1: running directly on physical software, being fast and efficient. This is ideal for servers and professional enviroments.

Type 2: running within existing operating systems, making them easier to install. This is ideal of learning or testing.

## Lab Machines

A lab machines (VM) is a virtual computer created by the hypervisor. Even though its virtual, it behaves as a real machine. 

This includes:

- Own virtual CPU, RAM, storage, and network.
- Running its own operating system.
- Completely isolated from other VMs

## Containers

A container is a lightweight, isolated environment that runs a single application and all components necessary to support it. Instead of using a seperate operating system,a contatiner borrows the core of the existing system by running on the kernel. 

Container's behave like small contained spaces:

- They package the application and its dependencies.
- They share the host's operating system, so they start instantly.
- They remain isolated from each other, so misbehaving containers don't affect others.
- They can run consistently on any machine, making them great for development and testing.


