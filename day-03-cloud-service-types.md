# Day 3 — Cloud Service Types: IaaS, PaaS, SaaS

Date: 2026-12-22 (scheduled; revised plan 2026-12-21)
Target: Microsoft AI-103, exam mid-February 2027
Time: about 30 minutes theory + 15 minutes hands-on thinking

## Official source

- Microsoft Learn: Describe Microsoft Cloud concepts (cloud service types)
  https://learn.microsoft.com/en-us/training/modules/introduction-to-microsoft-datacenters/2-describe-microsoft-cloud-concepts

## The one distinction to master today

IaaS → PaaS → SaaS is one sliding scale: **control vs convenience**.
The further right, the more Microsoft manages — and the less you can customise.
Three things are **always yours**, at every level: your data, your users/identities, and access settings.

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| You get | Virtual machines, storage, networks | A managed platform for your code/data | A finished application |
| You manage | OS, runtime, apps, data, access | Your app code, data, access | Data, users, settings only |
| Microsoft manages | Physical hosts, network, datacenter | + OS, runtime, middleware | + the application itself |
| Control / effort | Most / most | Medium / medium | Least / least |
| Examples | Azure Virtual Machines, Virtual Network | Azure App Service, Azure SQL Database, Azure Functions, Microsoft Foundry | Microsoft 365, Dynamics 365 |

## Key points

### IaaS — you get the machine
- Choose it when you need OS-level control, specific/legacy software, or a fast lift-and-shift migration.
- Exam trap: IaaS is the **most flexible** and gives the **most control** — if a scenario says "full control over the operating system", the answer is IaaS, not PaaS.

### PaaS — you bring the code
- Choose it for new custom applications and APIs: Microsoft patches the OS and runtime, you deploy code and own the data.
- **This is where AI-103 lives.** Microsoft Foundry, Azure OpenAI / AI services and Azure Functions are PaaS/serverless — you never patch a server, but model choice, prompts, data, identity and cost are still yours. That is Day 1's shared responsibility, applied.

### SaaS — you just use it
- Choose it for a business capability you do not need to build (email, CRM, expense tracking).
- Exam trap: SaaS is the **least flexible**. "Least management effort" = SaaS; but your data and who can access it remain your responsibility.

### Serverless
- A PaaS flavour: you supply code/functions and triggers; the platform handles hosts, runtime and scaling, and you pay per execution.
- For an EDI flow: a function triggered when a file arrives, scaling out at month-end and back to zero after — that is elasticity (Day 2) delivered by PaaS.

## Enterprise scenario

A TradeLink-style EDI/API integration, three ways:

- **IaaS:** rent VMs, install and patch the OS and integration software yourself. Maximum control, maximum patching and capacity planning.
- **PaaS:** deploy the API/ETL code to App Service / Functions, data in a managed database. Microsoft runs the platform; you own code, data, identities and cost.
- **SaaS:** subscribe to a finished integration product. Fastest to start, least customisation; document data and user access are still yours to govern.

AI-103 angle: adding an AI step (e.g. document extraction with a Foundry model) is a PaaS decision — the exam will test what you still own: data, identity, network access, monitoring and cost.

## Hands-on thinking (15 minutes, no Azure account needed)

Take one flow you know and write three lines: what you would manage under IaaS, what disappears under PaaS, and what you would give up under SaaS. Then mark which line an AI extraction step would sit on.

## Check questions

1. A team must run legacy software that needs a specific OS version and full OS control. IaaS, PaaS or SaaS — and why?
2. You deploy an API to Azure Functions and use a Foundry model for extraction. Who patches the OS, and name two things that remain your responsibility.
3. "Least management effort but least flexibility" — which service type, and what do you still own?

## Next

2026-12-23: formal AI-103 begins — Microsoft Foundry concepts (project, model catalog, deployment, endpoint), light session before travel 12/24–27. No separate Day 4 fundamentals session in the revised plan.

## Review — answered 2026-12-23

All three correct.

1. IaaS: the team deploys and controls the VM and its OS version; Microsoft provides the infrastructure.
2. Microsoft patches the OS in Azure Functions / Foundry (PaaS). Data upload/handling and user access remain the customer's responsibility, along with app code, identity, monitoring and cost.
3. SaaS: least management effort and least flexibility; data ownership and access restrictions remain the customer's.
