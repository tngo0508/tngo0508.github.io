---
layout: single
title: "AZ-900 Ultimate Review: The Whole Exam on One Page"
date: 2026-12-12
show_date: true
toc: true
toc_label: "AZ-900 Ultimate Review"
toc_sticky: true
classes: wide
tags:
  - Azure
  - AZ-900
  - Cloud Computing
  - Certification
---

This is the **one page to study from and come back to** for **AZ-900: Microsoft Azure Fundamentals**. It covers every bullet on the skills list in short bullets, tables, and pictures, so you can scan it, test yourself, and scan it again.

**How this page is built:**
- **Sections 3–5** follow the three exam domains, in exam order
- **Section 6** covers bonus topics that older practice tests still ask
- **Sections 7–10** are the memory tools: numbers, memory hooks, look-alike pairs, and clue words
- **Section 11** is the 5-minute review to read right before the exam
- **Section 12** is a 30-question self-test

Everything follows the **skills measured as of July 20, 2026** in the [official study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900). This page is the short version. When a topic doesn't make sense, follow the **deep dive** link at the top of each domain to the full notes.
{: .notice--info}

---

## 1. The Exam at a Glance

| | |
|---|---|
| **Exam** | AZ-900: Microsoft Azure Fundamentals |
| **Time** | **45 minutes** to answer (allow 65 minutes in total) |
| **Passing score** | **700** out of 1,000 |
| **Level** | Beginner. No hands-on labs. |
| **Question style** | Mostly *"which service does this?"* and *"true or false?"* |
| **Microsoft Learn during the exam** | **Not available** on fundamentals exams |
| **Wrong answers** | No points are taken away. **Never leave a question blank.** |

### Where the points are

```
Cloud concepts               25-30%   ██████████████
Azure architecture/services  35-40%   ███████████████████   <- biggest
Management and governance    30-35%   ████████████████
```

**700 is a scaled score, not 70%.** You don't need to be perfect. You need to be solid on all three domains, so don't skip one.
{: .notice--warning}

---

## 2. How to Study With This Page

### The loop that makes it stick

1. **Read** one section.
2. **Cover** the right-hand column of each table with your hand.
3. **Say the answer out loud** from the left column.
4. **Mark** what you missed. Only re-read those rows tomorrow.

Reading feels like learning. **Recalling** is what actually builds memory.

### A 7-day plan

| Day | Do this | Time |
|---|---|---|
| **1** | Domain 1: Cloud concepts (section 3) | 45 min |
| **2** | Domain 2, part 1: architecture, compute, networking (section 4) | 60 min |
| **3** | Domain 2, part 2: storage, identity, security (section 4) | 60 min |
| **4** | Domain 3: management and governance (section 5) | 60 min |
| **5** | Memory tools (sections 7–10) + bonus topics (section 6) | 45 min |
| **6** | Self-test (section 12) + a full Microsoft practice assessment. Re-read what you missed. | 90 min |
| **7** | 5-minute review (section 11), then take the exam | 10 min |

Short on time? Do **sections 9, 10, and 11** only. They carry the most points per minute.

---

## 3. Domain 1: Cloud Concepts (25–30%)

**Deep dives:** [cloud concepts]({% post_url 2026-10-26-az-900-cloud-computing-cloud-models-azure-stack %}) · [cloud service types]({% post_url 2026-10-27-az-900-cloud-service-types %}) · [IaaS vs. PaaS vs. SaaS use cases]({% post_url 2026-10-28-az-900-iaas-paas-saas-when-to-use %})

### 3.1 Cloud computing in one line

> **Cloud computing = computing services delivered over the internet, paid for as you use them.**

Think of **electricity**: you don't build a power plant. You plug in and pay for what you use.

### 3.2 Money: CapEx vs. OpEx

| | **CapEx** | **OpEx** |
|---|---|---|
| **Means** | Buy hardware **up front** | Pay for services **as you use them** |
| **Example** | Buying servers, building a datacenter | Renting VMs in Azure |
| **Belongs to** | On-premises | **The cloud** |

- **Cloud = OpEx.** Always.
- **Consumption-based model:** no up-front cost, pay only for what you use, stop paying when you stop using.

### 3.3 Pricing models

| Model | One line | Use for |
|---|---|---|
| **Pay-as-you-go** | No commitment, pay per use | Short or unpredictable work |
| **Reservations** | Commit **1 or 3 years**, big discount | Steady, always-on workloads |
| **Spot** | Spare capacity, very cheap, **can be taken away** | Jobs that can be interrupted |
| **Azure Hybrid Benefit** | Reuse Windows Server / SQL Server licenses you own | Companies with existing licenses |

### 3.4 Shared responsibility

`You` = customer. `MS` = Microsoft.

| Layer | On-prem | IaaS | PaaS | SaaS |
|---|:---:|:---:|:---:|:---:|
| **Data, devices, accounts and identities** | You | You | You | You |
| Identity and directory infrastructure | You | You | Shared | Shared |
| Applications, network controls | You | You | Shared | MS |
| Operating system | You | You | MS | MS |
| **Physical hosts, network, datacenter** | You | MS | MS | MS |

- **Always you:** **data**, **devices**, **accounts and identities**. Memory hook: **"DDA"**.
- **Always Microsoft:** the **physical** datacenter, network, and hosts.
- Move right (IaaS → PaaS → SaaS) and **you manage less**.

### 3.5 Cloud models

| Model | What it is | Clue words |
|---|---|---|
| **Public** | Provider owns the hardware, many customers share it | "no up-front cost", "scale quickly" |
| **Private** | Used by **one** organization only | "complete control", "strict compliance" |
| **Hybrid** | Public **+** private, connected | "keep some data on-premises", "burst to the cloud" |
| **Multi-cloud** | Two or more **public** providers | "Azure and AWS together" |

### 3.6 Service types

```
        MORE CONTROL, MORE WORK                    LESS CONTROL, LESS WORK
   IaaS  ───────────────────►  PaaS  ───────────────────►  SaaS
   rent the kitchen            meal kit                    restaurant
```

| | **IaaS** | **PaaS** | **SaaS** |
|---|---|---|---|
| **You rent** | Raw infrastructure | A platform to build apps on | A finished app |
| **You manage** | OS, runtime, apps, data | Apps and data | Data and users |
| **Azure examples** | Virtual Machines, Virtual Network | App Service, Azure SQL Database, Functions | Microsoft 365, Teams, Dynamics 365 |
| **Clue words** | "full control of the OS", "lift-and-shift" | "build apps without managing servers" | "ready to use", "just sign in" |

- **Serverless** = you don't manage servers, it scales automatically, you **pay only when code runs**. Example: **Azure Functions**. Grouped with **PaaS**.

### 3.7 Benefits of the cloud

| Benefit | One-line meaning | Clue |
|---|---|---|
| **High availability** | Stays up | "uptime", "SLA" |
| **Scalability** | Can add or remove resources | "meet demand" |
| **Elasticity** | Scales **automatically** | "automatically", "spikes" |
| **Agility** | Deploys **fast** | "in minutes" |
| **Reliability** | Recovers from failure | "another region takes over" |
| **Predictability** | Know cost and performance ahead | "forecast" |
| **Security** | Built-in tools, you choose your level of control | "patching", "DDoS" |
| **Governance** | Meets rules and standards | "compliance", "policy" |
| **Manageability** | Easy to manage, many ways to manage | "portal, CLI, templates" |

Scaling directions:

- **Vertical** = scale **up/down** = a **bigger** machine (more CPU or RAM)
- **Horizontal** = scale **out/in** = **more** machines

---

## 4. Domain 2: Azure Architecture and Services (35–40%)

**Deep dive:** [Azure architecture and services]({% post_url 2026-12-02-az-900-azure-architecture-and-services %})

### 4.1 The physical layer

```
Datacenter  ──►  Availability zone  ──►  Region  ──►  Geography
(a building)     (1+ datacenters)        (a set of     (US, Europe, ...)
                                          datacenters)
```

| Term | What it is | Key fact |
|---|---|---|
| **Region** | An area with one or more datacenters | You pick a **region** when you deploy. Not every service is in every region. |
| **Availability zone** | Separate datacenter(s) **inside one region** | Own power, cooling, network. **Minimum 3** zones in a region that has them. |
| **Region pair** | Two regions in the same geography | At least **300 miles** apart. Updates roll out to one at a time. |
| **Sovereign region** | An isolated Azure for legal reasons | **Azure Government** (US), **Azure China** (run by 21Vianet) |

**What survives what:**

| You want to survive... | Use |
|---|---|
| A rack failing or planned maintenance | **Availability set** |
| A whole **datacenter** failing | **Availability zones** |
| A whole **region** failing | **Region pairs** / multiple regions |

### 4.2 The management hierarchy

```
Management group        <- governs many subscriptions
  └── Subscription      <- billing + access boundary
        └── Resource group   <- container, shares a lifecycle
              └── Resource   <- VM, database, storage account...
```

- **Policy, RBAC, and locks flow down** (inheritance).
- A resource is in **exactly one** resource group.
- Resource groups **cannot be nested**.
- A resource group **can** hold resources from **different regions**.
- **Delete the group = delete everything in it.**
- **Subscription** = separate **bills** and separate **access**.
- **Management group** = apply one rule to **many subscriptions**.

### 4.3 Compute

| | **Virtual machines** | **Containers** | **Functions** |
|---|---|---|---|
| **Virtualizes** | The **hardware** | The **operating system** | Nothing to manage: just **code** |
| **You manage** | OS, patches, app | Container image | Only your code |
| **Starts in** | Minutes | Seconds | Milliseconds |
| **Best for** | Lift-and-shift, full control | Microservices, portable apps | Event-driven, short tasks |
| **Type** | IaaS | IaaS/PaaS | Serverless |

**VM options:**

| Option | One line | Clue |
|---|---|---|
| **Virtual Machine Scale Sets** | Identical, load-balanced VMs that **autoscale** | "automatically add VMs" |
| **Availability sets** | Spread VMs across **fault domains** (up to 3) and **update domains** (up to 20) | "rack failure", "planned maintenance" |
| **Azure Virtual Desktop** | A **Windows desktop** in the cloud, from any device | "virtual desktop", "multi-session" |

**A VM needs:** size, OS image, disks, **virtual network + subnet**, **network interface**, optional public IP, **network security group**, resource group.

**Billing trap:** only **Stopped (deallocated)** stops compute charges. Disks and public IPs still cost money.

**Containers:**

| Service | Pick it when |
|---|---|
| **Azure Container Instances (ACI)** | **Simplest, fastest** way to run one container |
| **Azure Container Apps** | Serverless containers with autoscaling, **no Kubernetes to manage** |
| **Azure Kubernetes Service (AKS)** | **Full orchestration** of many containers |

**Hosting a web app without managing servers** → **Azure App Service** (PaaS).

### 4.4 Networking

- **Virtual network (VNet)** = your private network in Azure. Lives in **one region**.
- **Subnet** = a slice of a VNet.
- **Network security group (NSG)** = allow/deny rules for traffic.
- **VNet peering** = connects two VNets over **Microsoft's private network**. Works across regions (**global peering**). **Not transitive**: A↔B and B↔C does not give A↔C.
- **Azure DNS** = hosts your DNS domains. It does **not sell** domain names.

**Connecting to on-premises:**

| | **VPN Gateway** | **ExpressRoute** |
|---|---|---|
| **Path** | Encrypted tunnel **over the internet** | **Private**, dedicated line. **Not the internet.** |
| **Speed** | Lower | Higher, predictable |
| **Cost / setup** | Cheap, hours | Expensive, days to weeks |
| **Clue words** | "encrypted", "over the internet", "quick" | "private", "does not use the public internet" |

- **Site-to-site VPN** = a whole **office network** to Azure
- **Point-to-site VPN** = **one computer** to Azure

**Endpoints:**

| | **Public endpoint** | **Private endpoint** |
|---|---|---|
| **Has** | A public IP, reachable from the internet | A **private IP inside your VNet** |
| **Use when** | Anyone needs to reach it | Only your network should reach it |

**Recognize these too:**

| Service | One line |
|---|---|
| **Load Balancer** | Spreads traffic across VMs (Layer 4) |
| **Application Gateway** | Web traffic load balancer (Layer 7) with a web application firewall |
| **Azure Firewall** | Managed network firewall |
| **DDoS Protection** | Protects against flood attacks |
| **Azure Bastion** | Secure RDP/SSH to VMs without public IPs |

### 4.5 Storage

**Storage account** = the top container. Name is **globally unique**, **3–24** characters, lowercase letters and numbers.

| Service | Stores | Clue |
|---|---|---|
| **Blob** | Unstructured objects: images, video, backups | "images", "video", "accessed by URL" |
| **Files** | File shares (SMB/NFS) | "mount as a drive", "replace a file server" |
| **Queue** | Messages between app parts | "decouple", "messages" |
| **Table** | NoSQL key/attribute data | "NoSQL", "semi-structured" |
| **Disk** | Virtual hard disks | "attached to a VM" |

**Blob access tiers:** the colder the tier, the cheaper to **store** and the more expensive to **read**.

```
            Storage cost      Access cost      Read speed       Keep at least
Hot         highest           lowest           instant          -
Cool        lower             higher           instant          30 days
Cold        lower still       higher still     instant          90 days
Archive     LOWEST            HIGHEST          HOURS (offline)  180 days
```

- **Archive is offline.** You must **rehydrate** it before reading.
- Archive can only be set on a **blob**, not as the account default.

**Redundancy:**

```
LRS    3 copies   one datacenter                       cheapest
ZRS    3 copies   three zones, one region              survives a datacenter
GRS    6 copies   LRS + a second region                survives a region
GZRS   6 copies   ZRS + a second region                survives both
RA-    adds READ access to the second region at any time
```

| Question says... | Answer |
|---|---|
| "Lowest cost" | **LRS** |
| "Survive a datacenter failure, data stays in one region" | **ZRS** |
| "Survive a regional outage" | **GRS** / **GZRS** |
| "Read from the secondary region without failover" | **RA-GRS** / **RA-GZRS** |

**Moving and migrating data:**

| Tool | One line | Clue |
|---|---|---|
| **AzCopy** | **Command-line** copy tool | "script", "command line" |
| **Storage Explorer** | **Graphical** app to browse storage | "GUI", "drag and drop" |
| **Azure File Sync** | Syncs a **Windows file server** with an Azure file share | "keep the local file server", "cloud tiering" |
| **Azure Migrate** | Hub to **discover, assess, and migrate** servers, databases, apps | "assess on-premises servers" |
| **Azure Data Box** | A **physical device** shipped to you for huge data | "40 TB", "slow network", "offline transfer" |

### 4.6 Identity and access

- **Microsoft Entra ID** = Azure's **cloud identity** service (formerly Azure Active Directory). Sign-in for Azure, Microsoft 365, and your apps.
- **Microsoft Entra Domain Services** = **managed domain controllers** (domain join, Group Policy, LDAP, Kerberos) with **no servers to patch**. For **legacy apps**.
- **Microsoft Entra Connect** = syncs on-premises Active Directory **to** Entra ID.

| Method | One line |
|---|---|
| **SSO** (single sign-on) | Sign in **once**, use **many** apps |
| **MFA** (multifactor authentication) | Two or more of: something you **know**, **have**, **are** |
| **Passwordless** | **No password**: Windows Hello, Authenticator app, FIDO2 key |

- **External identities** = partners (**B2B**, guest users) and customers (**B2C**) sign in with **their own** identity.
- **Conditional Access** = **if** (user, location, device, app, risk) **then** (allow, require MFA, block).

**Azure RBAC: who can do what, where.**

| Role | Can do |
|---|---|
| **Owner** | Everything, **including granting access** |
| **Contributor** | Create and manage everything, **cannot grant access** |
| **Reader** | **View** only |
| **User Access Administrator** | **Only** manage access |

- Scope: management group → subscription → resource group → resource. **Inherited downward.**
- **Least privilege:** smallest role, smallest scope.

### 4.7 Security

**Zero Trust: "never trust, always verify."** Three principles:

1. **Verify explicitly**
2. **Use least privilege access**
3. **Assume breach**

**Defense in depth:** layers, with data in the middle.

```
Physical security            <- datacenter doors
  Identity and access        <- Entra ID, MFA, RBAC
    Perimeter                <- DDoS Protection, Azure Firewall
      Network                <- NSGs, segmentation
        Compute              <- patch and secure VMs
          Application        <- secure code, no stored secrets
            DATA             <- encryption, access control
```

Memory hook: **"Please Invite People Nicely, Clean Any Dishes"** → **P**hysical, **I**dentity, **P**erimeter, **N**etwork, **C**ompute, **A**pplication, **D**ata.

**Microsoft Defender for Cloud** = one tool that **assesses** your security posture (secure score), gives **recommendations**, and **protects** workloads in Azure, on-premises, and other clouds.

---

## 5. Domain 3: Azure Management and Governance (30–35%)

**Deep dive:** [Azure management and governance]({% post_url 2026-12-2-az-900-azure-management-and-governance %})

### 5.1 Cost

**What changes the bill:** resource type and size · how much you use · the **region** · **outbound** data (inbound is usually free) · leftover resources · Marketplace purchases.

| Tool | When | What it does |
|---|---|---|
| **Pricing calculator** | **Before** you deploy | **Estimates** the cost. Creates nothing. |
| **Cost Management** | **After** you deploy | Shows **real** spending, **budgets**, **alerts** |
| **Tags** | Any time | **Name–value labels** to organize resources and split the bill |

- A **budget only alerts**. It does **not** stop spending by itself.
- **Tags are not inherited** by default. Use **Azure Policy** to enforce or copy them.

### 5.2 Governance

| Tool | Governs | Clue |
|---|---|---|
| **Microsoft Purview** | Your **data**, everywhere | "classify sensitive data", "data map" |
| **Azure Policy** | What **resources** can look like | "only allow certain regions", "enforce a standard" |
| **Resource locks** | Whether a resource can be changed or deleted | "prevent accidental deletion" |

- **Initiative** = a **group of policies**.
- Policy can **deny**, **audit**, or **fix**. It also checks **existing** resources.

**Locks:**

| Lock | Read | Change | Delete |
|---|:---:|:---:|:---:|
| **Delete** (CanNotDelete) | ✅ | ✅ | ❌ |
| **ReadOnly** | ✅ | ❌ | ❌ |

- Locks apply to **everyone, even Owners**. Remove the lock first, then act.

**The big three, side by side:**

| Tool | Answers |
|---|---|
| **RBAC** | **Who** can do what? |
| **Policy** | What can a **resource** look like? |
| **Lock** | Can this be changed or deleted **at all**? |

### 5.3 Managing and deploying

| Tool | One line |
|---|---|
| **Azure portal** | Web-based **graphical** interface. Can't automate. |
| **Azure Cloud Shell** | A shell **in the browser**. Nothing to install. Bash or PowerShell. |
| **Azure CLI** | Commands start with **`az`** |
| **Azure PowerShell** | Cmdlets like **`New-AzVM`** |
| **Azure Arc** | **Manage** servers and Kubernetes **outside Azure** (on-premises, AWS, Google) from Azure |

- **CLI and PowerShell both run on Windows, Linux, and macOS.** Same abilities, different syntax.

```
Portal    CLI    PowerShell    SDKs / REST
   \       |         |           /
    v      v         v          v
   AZURE RESOURCE MANAGER (ARM)     <- every request goes through here
                 |
     VMs, storage, networks, ...
```

- **Azure Resource Manager (ARM)** = the management **service**.
- **Infrastructure as code (IaC)** = describe infrastructure in **files**. Repeatable and consistent.
- **ARM template** = a **JSON** file. **Bicep** = a simpler language that becomes an ARM template. Both are **declarative** (you say *what*, not *how*).

### 5.4 Monitoring

| Tool | One job | Clue |
|---|---|---|
| **Azure Advisor** | **Recommendations** to improve your resources | "recommendations", "best practices" |
| **Azure Service Health** | Health of **Azure itself** | "outage", "planned maintenance" |
| **Azure Monitor** | **Collects metrics and logs** from your resources | "collect", "alert", "analyze" |

**Advisor's five categories.** Memory hook: **"Cats Sleep Really Peacefully Outside"** → **C**ost, **S**ecurity, **R**eliability, **P**erformance, **O**perational excellence.

**Service Health, widest to narrowest:**

```
Azure Status       all of Azure, everyone
Service Health     the services and regions YOU use
Resource Health    YOUR one resource
```

**Inside Azure Monitor:**

| Part | Does |
|---|---|
| **Log Analytics** | **Query logs** (with KQL) |
| **Azure Monitor alerts** | **Notify** you when a condition is met |
| **Application Insights** | Monitors **web app** performance |

---

## 6. Bonus Topics (Not on the Skills List, Still Worth Knowing)

**Deep dive:** [service lifecycle and support plans]({% post_url 2026-12-12-az-900-azure-service-lifecycle %})

These were on older versions of the exam. Practice tests still use them, and "related topics may be covered."

**SLAs:** a promise of **uptime**. More nines = less downtime.

| SLA | Downtime per month |
|---|---|
| 99% | ~7.2 hours |
| 99.9% | ~43.8 minutes |
| 99.95% | ~21.9 minutes |
| 99.99% | ~4.4 minutes |

**Service lifecycle:**

```
Private preview  ──►  Public preview  ──►  General availability (GA)
(invited only)        (everyone, to test)   (everyone, for production)
      no SLA, not for production      |     SLA + full support
```

**Support plans:**

```
Basic  ──►  Developer  ──►  Standard  ──►  Professional Direct  ──►  Unified Enterprise
free,       business       24/7,          + architecture,           all Microsoft
billing     hours,         production     operations, API           products
only        non-prod
```

**Hybrid hardware (Azure Stack):**

| Product | One line |
|---|---|
| **Azure Stack Hub** | Azure services in **your datacenter**, even **offline** |
| **Azure Local** (was Azure Stack HCI) | Run **VMs on-premises**, managed from Azure |
| **Azure Stack Edge** | Microsoft appliance for **AI at the edge** |

Also: **TCO calculator** compares on-premises cost with Azure. **Service Trust Portal** holds Microsoft's audit and compliance reports.

---

## 7. Numbers to Memorize

| Number | What it is |
|---|---|
| **700** | Passing score (out of 1,000) |
| **45 minutes** | Exam time |
| **3** | Minimum availability zones in a zone-enabled region |
| **300 miles** | Minimum distance between paired regions |
| **3** / **20** | Max fault domains / update domains in an availability set |
| **3** copies | LRS and ZRS |
| **6** copies | GRS and GZRS |
| **30 / 90 / 180 days** | Minimum storage time for Cool / Cold / Archive |
| **1 or 3 years** | Reservation and savings plan terms |
| **3–24 characters** | Storage account name length |
| **6 levels** | Maximum depth of the management group tree |
| **1** | Resource groups a resource can belong to |
| **5** | Azure Advisor categories |
| **3** | Zero Trust principles |
| **7** | Defense-in-depth layers |

---

## 8. Memory Hooks

| Hook | Unlocks |
|---|---|
| **"DDA"** | Always the customer's job: **D**ata, **D**evices, **A**ccounts |
| **Kitchen → meal kit → restaurant** | IaaS → PaaS → SaaS |
| **Bigger vs. more** | Vertical scaling = bigger machine. Horizontal = more machines. |
| **Set → Zone → Pair** | Survive a rack → a datacenter → a region |
| **MG → Sub → RG → R** | Management group → subscription → resource group → resource |
| **Hardware, OS, nothing** | VMs virtualize hardware, containers the OS, functions hide it all |
| **L, Z, G, GZ, +RA** | Redundancy from cheapest to safest |
| **Colder = cheaper to keep, pricier to read** | Hot → Cool → Cold → Archive |
| **Know, have, are** | The three MFA factors |
| **Who / what / at all** | RBAC / Policy / Lock |
| **Before / after** | Pricing calculator / Cost Management |
| **"Cats Sleep Really Peacefully Outside"** | Advisor: Cost, Security, Reliability, Performance, Operational excellence |
| **"Please Invite People Nicely, Clean Any Dishes"** | Defense in depth: Physical, Identity, Perimeter, Network, Compute, Application, Data |
| **Everyone → mine → this one** | Azure Status → Service Health → Resource Health |

---

## 9. Look-Alike Pairs (Where Points Are Lost)

| These two... | The difference |
|---|---|
| **CapEx** vs. **OpEx** | Buy up front vs. pay as you use. Cloud = OpEx. |
| **Scalability** vs. **elasticity** | Able to scale vs. scales **automatically** |
| **High availability** vs. **reliability** | Stays up vs. **recovers** from failure |
| **Hybrid** vs. **multi-cloud** | Public + private vs. several **public** clouds |
| **Availability set** vs. **availability zone** | Inside one datacenter vs. across datacenters in a region |
| **Availability zone** vs. **region pair** | Survives a datacenter vs. survives a **region** |
| **Scale set** vs. **availability set** | **Scaling** vs. **surviving failure** |
| **Resource group** vs. **subscription** | Container for resources vs. **billing** and access boundary |
| **Subscription** vs. **management group** | One bill vs. governing **many subscriptions** |
| **ACI** vs. **AKS** | One simple container vs. full Kubernetes orchestration |
| **VPN Gateway** vs. **ExpressRoute** | Encrypted over the **internet** vs. **private** line |
| **Site-to-site** vs. **point-to-site** | A whole network vs. one computer |
| **Public** vs. **private endpoint** | Public IP vs. private IP inside your VNet |
| **Blob** vs. **Files** | Objects by URL vs. a **mountable** file share |
| **LRS** vs. **ZRS** vs. **GRS** | One datacenter vs. three zones vs. two regions |
| **GRS** vs. **RA-GRS** | Secondary is standby vs. secondary is **readable** |
| **AzCopy** vs. **Storage Explorer** | Command line vs. graphical |
| **AzCopy** vs. **Data Box** | Over the network vs. a **shipped device** |
| **Azure Migrate** vs. **Data Box** | Assess and migrate **workloads** vs. move bulk **data** |
| **Entra ID** vs. **Entra Domain Services** | Cloud identity vs. managed **domain controllers** for legacy apps |
| **Authentication** vs. **authorization** | **Who** you are vs. **what** you may do |
| **MFA** vs. **SSO** | More proof at sign-in vs. one sign-in for many apps |
| **Conditional Access** vs. **RBAC** | Rules at **sign-in** vs. permissions on **resources** |
| **Owner** vs. **Contributor** | Contributor **cannot grant access** |
| **RBAC** vs. **Policy** | What **users** can do vs. what **resources** can look like |
| **Policy** vs. **lock** | Rules about settings vs. block change or delete entirely |
| **Policy** vs. **initiative** | One rule vs. a group of rules |
| **Purview** vs. **Policy** | Govern **data** vs. govern **resources** |
| **Pricing calculator** vs. **Cost Management** | Estimate **before** vs. actual spending **after** |
| **Cloud Shell** vs. **Azure CLI** | The browser shell (a **place**) vs. a command **tool** |
| **ARM** vs. **ARM template** | The management **service** vs. a JSON **file** |
| **Azure Arc** vs. **Azure Stack** | **Manage** outside resources vs. **run** Azure in your datacenter |
| **Advisor** vs. **Monitor** | **Recommends** vs. **collects** metrics and logs |
| **Service Health** vs. **Monitor** | Azure's own health vs. **your** resources' health |
| **Log Analytics** vs. **Application Insights** | Query logs vs. monitor a web app |
| **Zero Trust** vs. **defense in depth** | Verify **every request** vs. stack **layers** of protection |

---

## 10. Clue Words → Answer

Cover the right column and test yourself.

**Cloud concepts**

| Clue in the question | Answer |
|---|---|
| "up-front cost", "buy hardware" | **CapEx** |
| "pay for what you use", "no up-front cost" | **OpEx** / consumption-based model |
| "full control over the OS", "lift-and-shift" | **IaaS** |
| "build apps without managing servers" | **PaaS** |
| "ready-to-use software" | **SaaS** |
| "run code on an event, pay per execution" | **Serverless** (Azure Functions) |
| "who is responsible for the data?" | **The customer**, always |
| "scales automatically with demand" | **Elasticity** |
| "bigger VM" / "more VMs" | **Vertical** / **horizontal** scaling |
| "keep some workloads on-premises" | **Hybrid cloud** |

**Architecture and services**

| Clue in the question | Answer |
|---|---|
| "survive a datacenter failure" | **Availability zones** |
| "survive a regional disaster" | **Region pairs** |
| "US government compliance" | **Azure Government** (sovereign region) |
| "delete related resources together" | **Resource group** |
| "separate invoices" | **Subscriptions** |
| "one policy for many subscriptions" | **Management group** |
| "automatically add or remove VMs" | **Virtual Machine Scale Sets** |
| "Windows desktop from any device" | **Azure Virtual Desktop** |
| "host a web app, no infrastructure" | **App Service** |
| "orchestrate many containers" | **AKS** |
| "private, not over the internet" | **ExpressRoute** |
| "encrypted tunnel over the internet" | **VPN Gateway** |
| "connect two virtual networks" | **VNet peering** |
| "PaaS service reachable only from the VNet" | **Private endpoint** |
| "images, video, backups" | **Blob Storage** |
| "mount as a network drive" | **Azure Files** |
| "rarely accessed, lowest storage cost" | **Archive tier** |
| "lowest-cost redundancy" | **LRS** |
| "read from the secondary region" | **RA-GRS** / **RA-GZRS** |
| "huge data, slow network" | **Azure Data Box** |
| "assess on-premises servers for migration" | **Azure Migrate** |
| "legacy app needs LDAP or Kerberos" | **Entra Domain Services** |
| "sign in once, many apps" | **SSO** |
| "second proof of identity" | **MFA** |
| "require MFA only from outside the office" | **Conditional Access** |
| "partner signs in with their own account" | **External identities (B2B)** |
| "view only" / "manage but not grant access" | **Reader** / **Contributor** |
| "never trust, always verify" | **Zero Trust** |
| "layers of security" | **Defense in depth** |
| "secure score", "security recommendations" | **Defender for Cloud** |

**Management and governance**

| Clue in the question | Answer |
|---|---|
| "estimate cost before deploying" | **Pricing calculator** |
| "budget", "track actual spending" | **Cost Management** |
| "group costs by department" | **Tags** |
| "commit for one or three years" | **Reservations** |
| "classify sensitive data across clouds" | **Microsoft Purview** |
| "only allow certain regions or VM sizes" | **Azure Policy** |
| "prevent accidental deletion" | **Resource lock** |
| "browser-based shell, no install" | **Cloud Shell** |
| "manage on-premises and AWS servers from Azure" | **Azure Arc** |
| "repeatable deployments", "JSON", "declarative" | **ARM templates** / **Bicep** |
| "recommendations to cut cost or improve security" | **Azure Advisor** |
| "Azure outage", "planned maintenance" | **Azure Service Health** |
| "collect metrics and logs" | **Azure Monitor** |
| "query logs" | **Log Analytics** |
| "web app response times and failures" | **Application Insights** |

---

## 11. The 5-Minute Review (Read This Right Before the Exam)

**Cloud concepts**
- Cloud = **OpEx**, pay for what you use.
- **You** always own **data, devices, accounts**. **Microsoft** always owns the **physical** layer.
- **IaaS** = most control. **PaaS** = build apps. **SaaS** = just use it.
- **Elasticity** = automatic. **Vertical** = bigger. **Horizontal** = more.
- **Public** = shared. **Private** = one organization. **Hybrid** = both.

**Architecture and services**
- **Zones** survive a datacenter. **Region pairs** survive a region.
- **Management group → subscription → resource group → resource.** Rules flow down.
- Resource groups: no nesting, one per resource, delete the group = delete all.
- **VM** = control. **Container** = portable. **Function** = event, pay per run. **App Service** = web apps.
- **Scale set** = autoscale. **Availability set** = fault and update domains.
- **ExpressRoute** = private. **VPN Gateway** = encrypted over internet. **Peering** = VNet to VNet.
- **Blob** = objects. **Files** = file share. **Archive** = cheapest, offline.
- **LRS** → **ZRS** → **GRS** → **GZRS**. **RA-** = readable secondary.
- **Data Box** = ship a device. **Azure Migrate** = assess and move workloads.
- **Entra ID** = cloud identity. **MFA** = more proof. **SSO** = one sign-in. **Conditional Access** = if-then at sign-in.
- **Owner** grants access. **Contributor** can't. **Reader** views.
- **Zero Trust** = verify explicitly, least privilege, assume breach.

**Management and governance**
- **Pricing calculator** before. **Cost Management** after. **Tags** organize.
- **Purview** = data. **Policy** = resource rules. **Lock** = no delete or change.
- **RBAC** = who. **Policy** = what. **Lock** = at all.
- **Cloud Shell** = browser. **Arc** = manage outside Azure. **ARM templates/Bicep** = repeatable.
- **Advisor** recommends. **Service Health** = Azure's health. **Monitor** = your metrics and logs.

### Exam-day tips

- **Answer every question.** Wrong answers cost nothing.
- **Find the clue word first.** Most questions hinge on one phrase like "private", "automatically", or "before deploying".
- **"Minimize cost"** → pick the **cheapest** option that still meets every requirement.
- **Watch for "NOT" and "least".** Read the last line of the question twice.
- **Mark and move on.** 45 minutes goes fast. Don't spend three minutes on one question.
- **Some question sets can't be reopened** once you move past them. The exam tells you when. Be sure before you continue.
- **Two answers look right?** Pick the one that matches the **exact** clue word, not the one that could also work.

---

## 12. Self-Test: 30 Rapid-Fire Questions

Answer out loud, then open the answers. Aim for **26 or more**.

**Cloud concepts**
1. Is cloud spending CapEx or OpEx?
2. Who is responsible for data in SaaS?
3. Which service type gives the most control over the OS?
4. What is the difference between scalability and elasticity?
5. Which cloud model combines on-premises and public cloud?
6. Adding more VMs is which kind of scaling?
7. Which pricing option gives a discount for a 1- or 3-year commitment?
8. Azure Functions is an example of what?

**Architecture and services**
9. What protects against a whole datacenter failing?
10. What protects against a whole region failing?
11. Can resource groups be nested?
12. What do you use to apply one policy to many subscriptions?
13. Which service autoscales identical VMs?
14. Which service hosts a web app without managing servers?
15. Which connection to on-premises does not use the public internet?
16. Does VNet peering pass through automatically from A to C via B?
17. Which storage service gives a mountable file share?
18. Which blob tier is offline and must be rehydrated?
19. Which redundancy option is cheapest?
20. Which tool ships you a physical device for large data transfers?
21. Which role can manage resources but not grant access?
22. What are the three Zero Trust principles?

**Management and governance**
23. Which tool estimates cost before you deploy?
24. Does a budget stop spending automatically?
25. Which tool enforces "only these regions are allowed"?
26. Which lock type allows changes but blocks deletion?
27. Which tool manages on-premises and AWS servers from Azure?
28. What format is an ARM template written in?
29. Which tool gives recommendations in five categories?
30. Which tool tells you about planned maintenance in your regions?

<details markdown="1">
<summary>Show all answers</summary>

1. **OpEx**
2. **The customer**
3. **IaaS**
4. Scalability is the **ability** to scale. Elasticity is scaling **automatically**.
5. **Hybrid cloud**
6. **Horizontal** (scale out)
7. **Reservations**
8. **Serverless** computing
9. **Availability zones**
10. **Region pairs** (multi-region deployment)
11. **No**
12. **A management group**
13. **Virtual Machine Scale Sets**
14. **Azure App Service**
15. **ExpressRoute**
16. **No.** Peering is not transitive.
17. **Azure Files**
18. **Archive**
19. **LRS**
20. **Azure Data Box**
21. **Contributor**
22. **Verify explicitly, use least privilege access, assume breach**
23. **The pricing calculator**
24. **No.** It only sends alerts by default.
25. **Azure Policy**
26. **Delete** (CanNotDelete)
27. **Azure Arc**
28. **JSON**
29. **Azure Advisor**
30. **Azure Service Health**
</details>

**Missed some?** Go back to the section for that domain, then try the full question sets in the deep-dive posts. Together they have more than 100 practice questions.

---

## The Full Series

| Post | Covers |
|---|---|
| [Cloud concepts]({% post_url 2026-10-26-az-900-cloud-computing-cloud-models-azure-stack %}) | Cloud computing, shared responsibility, cloud models, benefits, Azure Stack |
| [Cloud service types]({% post_url 2026-10-27-az-900-cloud-service-types %}) | IaaS, PaaS, SaaS |
| [IaaS vs. PaaS vs. SaaS use cases]({% post_url 2026-10-28-az-900-iaas-paas-saas-when-to-use %}) | When to use each service type |
| [Azure architecture and services]({% post_url 2026-12-02-az-900-azure-architecture-and-services %}) | Architecture, compute, networking, storage, identity, security |
| [Azure management and governance]({% post_url 2026-12-2-az-900-azure-management-and-governance %}) | Cost, governance, deployment tools, monitoring |
| [Service lifecycle and support plans]({% post_url 2026-12-12-az-900-azure-service-lifecycle %}) | Preview vs. GA, retirement, support plans |

## References

- [Study guide for Exam AZ-900 (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900)
- [Microsoft Certified: Azure Fundamentals (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-900/)
- [Exam duration and exam experience (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience)
- [AZ-900 practice assessment (Microsoft Learn)](https://aka.ms/AZ900-LearnPA)
- [Exam sandbox: try the exam interface](https://aka.ms/examdemo)
