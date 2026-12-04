# Cloud Computing Fundamentals

Cloud computing means using computing resources (servers, storage, databases, networking, software) over the internet instead of owning and running the hardware yourself. It is built on virtualization and containers, which let many customers and applications share the same physical infrastructure efficiently.

- **Virtualization:** a hypervisor splits one physical machine into multiple virtual machines (VMs), each running its own OS, isolated from the others.
- **Containers:** package an app with its dependencies and share the host's OS kernel. Lighter and faster to start than VMs, but with weaker isolation.

## Learning Objectives

- What is cloud computing
- Service models of cloud (IaaS, PaaS, SaaS)
- Cloud types (Private/Public/Hybrid)
- Benefits
- How companies use the cloud

## Cloud Computing Overview

Cloud computing allows you to:

- Move files from a single laptop to online storage that can be accessed anywhere
- Use computing resources over the internet and pay only for what you use
- Make applications easier to access and more reliable

Benefits and characteristics:

- **Scalability:** add or remove resources as demand changes
- **On-demand self-service:** spin up resources yourself, no waiting on a vendor
- **Global access:** reach services from anywhere with an internet connection
- **Cost model:** pay-as-you-go instead of large upfront hardware costs
- **Security:** providers invest heavily in physical and infrastructure security, BUT the cloud is not automatically secure (see Shared Responsibility below)

## Types of Cloud

**Public**
- Affordable and easy to scale
- Provider owns and runs the physical infrastructure, you don't manage hardware
- Resources are shared with other customers (e.g. AWS, Azure, Google Cloud)

**Private**
- Dedicated to one organization
- Greater control and customization
- Better fit for compliance and sensitive data

**Hybrid**
- A mix of both
- Keeps sensitive data private while scaling publicly when needed

## Main Cloud Service Models

**Infrastructure as a Service (IaaS)**
You rent basic computing resources: virtual servers, storage, networking. You manage the OS, patching, and your apps.
- Examples: AWS EC2, Azure Virtual Machines, Google Compute Engine

**Platform as a Service (PaaS)**
The provider manages the infrastructure, OS, and runtime. You focus on deploying your application without worrying about servers.
- Examples: Heroku, Google App Engine, Azure App Service

**Software as a Service (SaaS)**
A complete application delivered over the internet. The provider manages everything underneath, and you access it through a browser or app.
- Examples: Gmail, Microsoft 365, Dropbox, Salesforce

## Shared Responsibility Model

The provider secures the cloud itself. You secure what you put in it. Where that line sits depends on the service model.

| Layer | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical hardware, data centers, hypervisor | Provider | Provider | Provider |
| OS and patching | **You** | Provider | Provider |
| Runtime and application | **You** | **You** | Provider |
| Data | **You** | **You** | **You** |
| Identity and access (users, permissions, MFA) | **You** | **You** | **You** |

Key point: no matter the model, you are always responsible for your data and who can access it.

## Why This Matters for Security

Most cloud breaches come from customer misconfiguration, not the provider getting hacked. Common causes:

- Publicly exposed storage buckets (e.g. open S3 buckets)
- Overly permissive IAM roles and permissions
- Leaked access keys or credentials in code repos
- Unpatched OS or apps on IaaS servers
- No MFA on admin accounts

## How Companies Use the Cloud

- Hosting websites and applications
- Storage and backups
- Handling traffic spikes (e.g. retail on Black Friday) by scaling up, then back down
- Dev and test environments that can be created and destroyed quickly
- Data analytics and machine learning without buying hardware
- Disaster recovery in a different region
