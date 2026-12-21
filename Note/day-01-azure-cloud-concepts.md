# Day 1 — Azure Cloud Concepts

Date: 2026-12-17
Target: Microsoft AI-103 (Developing AI Apps and Agents on Azure), exam mid-February 2027

## Official source

- Microsoft Learn: Introduction to cloud computing
  https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/2-introduction-cloud-compute
- AI-103 study guide
  https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103

## Core ideas

### Cloud computing
- Delivery of computing services over the internet: compute, storage, databases, networking, analytics and AI.
- Key change: on-demand provisioning instead of buying and maintaining physical infrastructure in advance.

### Shared responsibility model
- Microsoft is always responsible for: physical datacenter, physical network, physical hosts.
- The customer is always responsible for: information and data, devices allowed to connect, accounts and identities.
- Operating system, network controls and applications shift toward Microsoft as the service moves from IaaS to PaaS to SaaS.
- Exam trap: using a managed AI service does not transfer responsibility for your data, identities, or access control.

### Cloud models
- Public cloud: shared infrastructure operated by a cloud provider; fast to start, consumption-based.
- Private cloud: cloud environment dedicated to one organisation; more control, more cost and management.
- Hybrid cloud: public and private / on-premises environments connected and used together.
- Multi-cloud: using more than one public cloud provider.

### Consumption-based model
- Pay for resources actually used; stop paying when resources are released.
- Cloud spending is generally OpEx (operational expenditure), not CapEx (capital expenditure).
- Cost risk moves from unused hardware to unmanaged usage: quotas, rate limits, scaling and cost monitoring matter in AI-103.

### Enterprise example
An ETL/API integration workload with bursty month-end volume can scale compute up for processing and scale down afterwards, instead of sizing on-premises servers for peak load all year. The customer still owns source-data quality, API credentials, identity permissions and data-governance decisions.

## Link to AI-103
- Plan and manage an Azure AI solution: 25–30%
- Implement generative AI and agentic solutions: 30–35%
- Computer vision, text analysis, information extraction: 10–15% each
- Today's concepts underpin later topics: deployment options, managed identity, private networking, quotas, rate limits and cost.

## Check questions
1. A company uses a managed Azure AI service. Who is responsible for the data sent to it and for user identities?
2. A bank must keep core data on-premises but wants cloud AI for document processing. Which cloud model fits, and why?
3. Why can consumption-based pricing both save money and create cost risk for an AI application?

## Next
Day 2: Benefits of cloud services — high availability, scalability, elasticity, reliability, predictability, security and governance.

## Review correction (2026-12-21)
- Q1 correction: Microsoft secures the managed service platform and physical infrastructure, but the customer remains responsible for its data and for accounts/identities/access. Platform stability is not the same as data accountability.
- Q2: Hybrid cloud is correct: core systems remain on-premises/private while public-cloud AI is used where appropriate, with connectivity and data-governance controls.
- Q3: Consumption pricing saves money by provisioning/releasing capacity with demand; risk comes from demand underestimation and unmanaged usage (for AI: requests/tokens, retries, autoscaling), so quotas, rate limits, budgets and alerts are needed.
