# Day 2 — Benefits of Cloud Services

Date: 2026-12-18
Target: Microsoft AI-103, exam mid-February 2027
Time: about 30 minutes theory + 15 minutes hands-on thinking

## Official source

- Microsoft Learn: Describe the benefits of using cloud services
  https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services

## The one distinction to master today

These words are often mixed up in scenario questions. Separate them by the question each one answers:

| Term | Question it answers | EDI/API example |
|---|---|---|
| High availability | Does it stay up when a component fails? | One instance fails, messages keep flowing through another |
| Scalability | Can capacity grow or shrink to meet demand? | Add capacity for month-end file volume |
| Elasticity | Does capacity adjust automatically, both up and down? | Scale out at peak, scale back in when volume falls |
| Reliability | Can it recover from failure and keep working? | Retry, replication and recovery after an outage |
| Predictability | Are performance and cost forecastable? | Stable response time; budget alerts before spend surprises |
| Security | How are identities, data and workloads protected? | Managed identity, access control, network protection |
| Governance | How do we enforce organisational rules? | Policies on regions, tags, approved services and cost |
| Manageability | How easily can we operate it? | Templates, monitoring, alerts, automated scaling |

## Key points

### High availability and SLA
- High availability means maximum uptime despite disruptions, usually through redundancy so there is no single point of failure.
- An SLA (service-level agreement) states the provider's uptime commitment for a service. Higher availability tiers allow less monthly downtime.
- Exam trap: high availability is about staying up, not about handling more load. That is scalability.

### Scalability: vertical vs horizontal
- Vertical scaling (scale up/down): change the capability of one resource, e.g. more CPU or RAM.
- Horizontal scaling (scale out/in): change the number of resources, e.g. more instances.
- Horizontal scaling needs the workload to share work across instances. Stateless API/ETL workers usually can; a single stateful process may not.

### Elasticity
- Elasticity is automatic scaling that matches current demand: grow when demand rises, shrink when it falls.
- Scalability = the ability to change size. Elasticity = it changes by itself, in both directions, so you only pay for what you need now.
- If a scenario says "automatically adds capacity at peak and removes it afterwards", the tested word is elasticity.

### Reliability and predictability
- Reliability: recover from failures and continue functioning. Distributed design, replication, backup and disaster recovery support it.
- Performance predictability: consistent experience under load, helped by autoscaling, load balancing and high availability.
- Cost predictability: forecast and track spend with pricing estimates, budgets and cost alerts. This connects back to Day 1's consumption-based model.

### Security and governance
- Security benefits: provider-scale physical/network security and built-in tools, but shared responsibility still applies — your data, identities and access settings remain yours.
- Governance: put organisational rules into practice and check compliance, e.g. allowed regions, naming/tagging standards, approved services. Azure Policy is the tool you will meet later.
- Exam trap: governance sets and enforces rules; security protects assets. They are related, not identical.

### Manageability
- Management of the cloud: the platform acts on rules you set — autoscaling, templates, monitoring, automated recovery.
- Management in the cloud: you operate resources through portal, CLI or APIs.
- For AI-103, this foreshadows deployment automation, monitoring, quota/rate-limit management and cost control for AI solutions.

## Enterprise scenario

A TradeLink-style EDI/API integration has normal daily volume, a month-end spike, and one worker instance that occasionally fails.

- Keep processing when an instance fails: high availability + reliability.
- Handle the month-end spike: scalability (scale out more workers).
- Add workers automatically at the spike and remove them after: elasticity.
- Know the bill in advance and get alerted before overrun: cost predictability + governance.
- Only approved identities can call the API and read documents: security, still the customer's responsibility under shared responsibility.

## Hands-on thinking (15 minutes, no Azure account needed)

Take one ETL/API flow you know and write one line for each: what fails, what spikes, what must recover, what cost could surprise you, and which rule governance should enforce. That five-line table is the seed of the Foundry project later.

## Check questions

1. Month-end EDI volume triples. The system automatically adds workers, then removes them when volume falls. Which term fits best — scalability or elasticity — and why?
2. A service stays available when one instance fails, but cannot handle more load than before. Which benefit is shown, and which one is not?
3. Your team sets a rule that AI resources may only be created in approved regions with cost tags. Is that security or governance? What remains your responsibility either way?

## Next

Day 3: Cloud service types — IaaS, PaaS, SaaS and serverless, and how responsibility shifts across them.

## Review correction (2026-12-21)
- Q1: Elasticity is correct. Scalability is the ability to increase or decrease capacity; elasticity is automatic adjustment in both directions to match demand.
- Q2 correction: Staying available after an instance failure shows high availability (and supports reliability); what is NOT shown is scalability, because capacity/throughput did not increase.
- Q3: Governance is correct. Data, accounts/identities, devices and access settings remain the customer's responsibility.
