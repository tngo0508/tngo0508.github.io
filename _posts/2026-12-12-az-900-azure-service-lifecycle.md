---
layout: single
title: "AZ-900 Study Notes: The Azure Service Lifecycle and Support Plans"
date: 2026-12-12
show_date: true
toc: true
toc_label: "Lifecycle and Support"
classes: wide
tags:
  - Azure
  - AZ-900
  - Cloud Computing
  - Certification
---

Every Azure service and feature moves through the same stages: it starts as a **preview**, becomes **generally available (GA)**, and one day is **retired**. This is called the **service lifecycle**. It is a small topic, but it answers a question you will meet both on the exam and at work: *"Is this feature safe to use in production?"*

This post also covers the **Azure support plans**, which answer the next question: *"When something breaks, how fast will Microsoft help me?"*

**In this post you'll learn:**
- The lifecycle stages: private preview, public preview, general availability, deprecation, and retirement
- What changes at each stage: who can use it, whether there is an SLA, and how much support you get
- Why preview features don't belong in production
- How Microsoft tells you a service is going away, and how much notice you get
- Where to check the stage of a service
- The Azure support plans: Basic, Developer, Standard, Professional Direct, and Unified Enterprise, and how to pick one
- Clue words and 20 practice questions

**Is this on the exam?** The service lifecycle and the support plans were their own bullets in older versions of AZ-900 (together with SLAs). They are **not** separate bullets in the **skills measured as of July 20, 2026**. But the [official study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900) still says that most questions cover **GA** features and that the exam *may* ask about **preview** features that are commonly used. So you need to know what those words mean. Older practice tests also still ask about both topics, and the study guide notes that related topics may appear.
{: .notice--info}

Earlier notes in this series: [cloud concepts]({% post_url 2026-10-26-az-900-cloud-computing-cloud-models-azure-stack %}), [cloud service types]({% post_url 2026-10-27-az-900-cloud-service-types %}), [IaaS vs. PaaS vs. SaaS use cases]({% post_url 2026-10-28-az-900-iaas-paas-saas-when-to-use %}), [Azure architecture and services]({% post_url 2026-12-02-az-900-azure-architecture-and-services %}), and [Azure management and governance]({% post_url 2026-12-2-az-900-azure-management-and-governance %}).

---

## 1. The Big Idea in One Picture

```
  Private preview  -->  Public preview  -->  General availability  -->  Deprecation  -->  Retirement
   (invited few)        (everyone, to         (everyone, for             (still works,      (gone)
                         test)                 production)                being phased out)

  |<------ no SLA, not for production ------>|<------- SLA applies, fully supported ------->|
```

Read it left to right:

1. Microsoft builds something new and lets a **few invited customers** try it.
2. Then **everyone** can try it and give feedback.
3. When it is stable, it becomes **generally available**: the real, supported product.
4. Years later, when something better replaces it, Microsoft **deprecates** it and then **retires** it.

The classic AZ-900 material focuses on the first three stages. The last two matter more in real life, so they are here too.

---

## 2. The Stages Side by Side

| | **Private preview** | **Public preview** | **General availability (GA)** |
|---|---|---|---|
| **Who can use it** | A small group of **invited** customers | **All** Azure customers | **All** Azure customers |
| **Purpose** | Early testing and feedback | Wider testing and feedback | Real production use |
| **SLA** | Typically **none** | Typically **none** | **Yes** |
| **Support** | Limited | Better, but not guaranteed | **Full** support |
| **Stability** | Can change a lot | More mature, can still change | Stable and fully tested |
| **Where it is available** | Often a few regions or subscription types | May be limited by region | All planned regions (unless stated otherwise) |
| **Use in production?** | **No** | **No** (unless Microsoft says otherwise) | **Yes** |

The one line to memorize:

> **Preview = try it and give feedback. GA = run your business on it.**

---

## 3. Preview Stages

A **preview** lets you test a new service or feature **before** it is officially released. Microsoft gets feedback and finds bugs. You get an early look, so you can plan ahead.

### Private preview

- **Invitation-only.** A small, selected group of customers and partners gets access.
- The feature may be incomplete and can change a lot.
- Support and documentation are limited. There is typically **no SLA**.
- You usually have to ask for access, through a sign-up form or your Microsoft representative.

### Public preview

- **Open to every Azure customer.** No invitation needed.
- More mature than private preview, but it can **still change** based on feedback.
- It may only be available in **some regions**.
- Documentation and support are better, but there is still typically **no SLA**.

### What "preview" means for you

| Fact about previews | What it means in practice |
|---|---|
| **No SLA** | If a preview feature goes down, Microsoft owes you nothing. No uptime promise, no service credit. |
| **It can change** | Settings, APIs, and behavior may change without much warning. Something you built last month may break. |
| **It may never reach GA** | Microsoft can cancel a preview. Not every preview becomes a real product. |
| **Extra legal terms** | Previews are covered by the *Supplemental Terms of Use for Microsoft Azure Previews*, not the normal service terms. |
| **Limited support** | You may not get the same help from Microsoft Support that you get for GA services. |
| **Pricing can differ** | Previews are often cheaper or free. The price usually changes at GA. |

**Preview features are for testing and evaluation, not for production workloads.** This is the single most tested fact about the service lifecycle.
{: .notice--warning}

### How do you turn on a preview feature?

It depends on the feature:

- Some public previews just **appear** in the Azure portal with a "(preview)" label next to the name.
- Some must be **switched on** for your subscription first. In the portal, open your subscription and look for **Preview features**.
- Private previews need a **sign-up** and approval from Microsoft.
- The portal itself has a preview version at `preview.portal.azure.com`, where new portal features show up first.

---

## 4. General Availability (GA)

**General availability** means the service or feature is **officially released**. Microsoft has finished testing it and now stands behind it.

At GA:

- It is **stable** and tested for production workloads.
- It is covered by an **SLA**. If Azure misses the promised uptime, you can claim a service credit. (SLA basics are in my [cloud concepts notes]({% post_url 2026-10-26-az-900-cloud-computing-cloud-models-azure-stack %}).)
- You get **full support** and complete documentation.
- It is available to **all customers**, though it may roll out to regions over time.

Two details that catch people:

- **GA does not mean "available in every region."** A service can be GA in East US and not yet offered in another region. Always check the region.
- **A GA service can contain preview features.** For example, Azure Storage is GA, but a brand-new Storage feature may still be in preview. The stage applies to the **feature**, not only to the whole service.

---

## 5. After GA: Deprecation and Retirement

Nothing lasts forever. When a service is replaced by something better, it is phased out in two steps.

| | **Deprecation** | **Retirement** |
|---|---|---|
| **Does it still work?** | **Yes** | **No**, it is removed |
| **Support and SLA** | Still supported, SLA still applies | None |
| **New features** | No more improvements | Not applicable |
| **What you should do** | **Plan your migration** to the replacement | Already be migrated, or your workload breaks |

### How much warning do you get?

Most Azure services follow Microsoft's **Modern Lifecycle Policy**. Under it, Microsoft gives **at least 12 months' notice** before ending support for a service when it offers no replacement. For some core Azure services, the notice can be up to three years.

This notice rule does **not** cover **previews** or free services. A preview can end with far less warning.
{: .notice--warning}

### How does Microsoft tell you?

| Channel | What you see there |
|---|---|
| **Azure updates** page | Public announcements of new previews, GA releases, and retirements |
| **Azure Service Health** | **Health advisories** in the portal about retirements that affect services *you* use |
| **Email** | Notices sent to subscription owners and admins |
| **Azure Advisor** | Recommendations to move off services that are being retired |

**Example scenario:** A company runs an older VM size that Microsoft announced will retire next year. The VMs keep working, with support and SLA, until the retirement date. The company should use that time to move to a newer VM size.

---

## 6. Where to Check the Stage of a Service

| Where | What it tells you |
|---|---|
| **Azure updates** (`azure.microsoft.com/updates`) | The one place for lifecycle news. You can filter by status: in preview, generally available, or retiring. |
| **Azure portal** | Preview features carry a **"(preview)"** label. |
| **Product documentation** | Preview articles say "(preview)" in the title and show a warning box. |
| **Products available by region** | Whether a service is GA or in preview **in a specific region**. |

**Keyword: Azure updates.** If a question asks where to learn about new features, upcoming previews, or retirements, this is the answer.

---

## 7. Azure Support Plans

An SLA is a promise about **uptime**. A **support plan** is a different thing: it decides **how you can reach Microsoft's engineers and how fast they answer**.

### What every customer gets for free

Every Azure subscription includes the **Basic** plan at no cost. With Basic you get:

- **Billing and subscription support**: help with invoices, payments, and quota requests
- **Self-help resources, 24/7**: documentation, Microsoft Learn, how-to videos, and community support (Microsoft Q&A)
- **Azure Advisor**: personalized best-practice recommendations
- **Azure Service Health**: health status and notifications

What Basic does **not** include is **technical support**. You cannot open a technical ticket with a Microsoft engineer on the Basic plan.

### The plans side by side

| | **Basic** | **Developer** | **Standard** | **Professional Direct** | **Unified Enterprise** |
|---|---|---|---|---|---|
| **Price** | **Free**, included for everyone | $29/month | $100/month | $1,000/month | Custom pricing |
| **Best for** | Everyone | **Trial and non-production** environments | **Production** workloads | **Business-critical** workloads | **Mission-critical** use across Microsoft products |
| **Covers** | Azure only | Azure only | Azure only | Azure only | Azure, Microsoft 365, Dynamics 365, and more |
| **Technical support** | **None** | **Business hours** only | **24/7** | **24/7** | **24/7** plus escalation management |
| **Fastest initial response** | Not included | Within 8 business hours | Within **1 hour** | Within **1 hour** | Within **15 minutes** for Azure |
| **Architecture support** | None | General guidance | General guidance | Guidance from ProDirect delivery managers | Advisory support, Cloud Solution Architects available |
| **Operations support, training, proactive guidance** | No | No | No | **Yes** (service reviews, webinars) | **Yes** (plus a Customer Success Account Manager) |
| **Support API** (create tickets from code) | No | No | No | **Yes** | **Yes** |

Prices change. Don't memorize the dollar amounts. Memorize the **order** (Basic → Developer → Standard → Professional Direct → Unified Enterprise) and what each step adds.
{: .notice--info}

### Severity levels and response times

When you open a technical ticket, you choose a **severity** based on business impact. Higher severity means a faster first answer.

| Severity | Meaning | Developer | Standard | Professional Direct | Unified Enterprise |
|---|---|---|---|---|---|
| **C**: minimal business impact | Things work, with minor problems | Within 8 business hours | Within 8 business hours | Within 4 business hours | Within 4 business hours |
| **B**: moderate business impact | Service is degraded, but work can continue | Not available | Within 4 hours | Within 2 hours | Within 2 hours |
| **A**: critical business impact | Significant loss of service, needs attention now | Not available | Within 1 hour | Within 1 hour | Within 1 hour |
| **1**: critical business system down | Mission-critical system is down | Not available | Not available | Not available | Within 15 minutes for Azure |

These are **initial response times**: how soon an engineer first contacts you. They are **not** a promise of how soon the problem is fixed.
{: .notice--warning}

### What each step up adds

- **Basic → Developer:** you can ask **technical** questions, during **business hours**, for **minimal-impact** issues only.
- **Developer → Standard:** **24/7** technical support, and you can raise **Severity A and B** tickets. This is the lowest plan that fits **production**.
- **Standard → Professional Direct:** **faster responses** for B and C, plus **architecture guidance, operations support, training webinars, proactive guidance**, and the **Support API**.
- **Professional Direct → Unified Enterprise:** covers **all Microsoft products**, the fastest response (15 minutes for Azure), and success management from a **Customer Success Account Manager**.

You may see **Premier** support in older material. It was the top plan before **Unified** support replaced it. If a question lists Premier, treat it as the highest tier.
{: .notice--info}

### How to pick on the exam

| The scenario says... | Pick |
|---|---|
| "No extra cost", "billing questions only" | **Basic** |
| "Testing", "evaluating Azure", "non-production", lowest paid plan | **Developer** |
| "Production workloads", "24/7 technical support", lowest cost that meets it | **Standard** |
| "Architecture guidance", "operations support", "create tickets through an API" | **Professional Direct** |
| "Dedicated account manager", "support for Microsoft 365 too", "15-minute response" | **Unified Enterprise** |

When a question says **"minimize cost"**, start from the cheapest plan and move up until one meets every requirement.

### How to get help

| Need | Where to go |
|---|---|
| Open a support ticket | Azure portal → **Help + support** → **Create a support request** |
| Free community answers | **Microsoft Q&A** |
| Check if Azure itself has a problem | **Azure Service Health** |
| Best-practice advice for your resources | **Azure Advisor** |

A few more facts worth knowing:

- Support plans are **billed monthly** and are **not transferable**.
- **Anyone** can open a **billing or subscription** ticket, on any plan, including Basic.
- A support plan and an SLA are separate. Buying a bigger support plan does **not** raise the uptime that an SLA promises.

---

## 8. Look-Alike Pairs the Exam Mixes Up

| These two... | The difference |
|---|---|
| **Private preview** vs. **public preview** | Private = **invited** customers only. Public = **everyone**. |
| **Public preview** vs. **GA** | Both are open to everyone. Only **GA** has an **SLA** and full support. |
| **Deprecation** vs. **retirement** | Deprecated = **still works**, being phased out. Retired = **gone**. |
| **Azure updates** vs. **Azure Service Health** | Azure updates = public news about **all** services. Service Health = issues and advisories for the services **you** use. |
| **Preview** vs. **beta** | Same idea. Azure uses the word "preview." |
| **SLA** vs. **support plan** | SLA = promised **uptime** of a service. Support plan = how fast **Microsoft's engineers respond** to you. |
| **Basic** vs. **Developer** | Basic = billing help and self-help only. Developer = adds **technical** support in business hours. |
| **Developer** vs. **Standard** | Developer = business hours, non-production. Standard = **24/7**, production. |
| **Standard** vs. **Professional Direct** | Both are 24/7 with a 1-hour critical response. ProDirect adds **architecture, operations, training, and the Support API**. |
| **Initial response time** vs. **resolution time** | Response = first contact from an engineer. No plan promises a time to **fix** the issue. |

---

## 9. Exam Clue Words

| Clue in the question | Answer |
|---|---|
| "available only to selected customers", "by invitation" | **Private preview** |
| "available to all customers for evaluation", "testing and feedback" | **Public preview** |
| "no SLA", "not recommended for production" | **Preview** (private or public) |
| "released to all customers", "fully supported", "backed by an SLA" | **General availability (GA)** |
| "suitable for production workloads" | **GA** |
| "still works but will be removed", "plan a migration" | **Deprecation** |
| "at least 12 months' notice" | **Retirement notice** (Modern Lifecycle Policy) |
| "find out about new features, previews, and retirements" | **Azure updates** |
| "included with every subscription", "billing support only", "no technical support" | **Basic** support plan |
| "non-production", "business hours technical support" | **Developer** support plan |
| "production", "24/7 technical support", "response within one hour" at lowest cost | **Standard** support plan |
| "architecture guidance", "operations support", "Support API", "webinars" | **Professional Direct** support plan |
| "account manager", "covers Microsoft 365 and Dynamics 365", "15-minute response" | **Unified Enterprise** support |
| "open a support ticket" | **Help + support** in the Azure portal |

---

## 10. Practice Questions

**1. A new Azure feature can be used only by a small group of customers that Microsoft invited. Which stage is it in?**

<details markdown="1">
<summary>Show answer</summary>

**Private preview.**
</details>

**2. Which stage is open to all Azure customers but does not come with an SLA?**

<details markdown="1">
<summary>Show answer</summary>

**Public preview.** Everyone can use it, but only for evaluation.
</details>

**3. True or false: a feature in public preview is covered by the same SLA as a GA feature.**

<details markdown="1">
<summary>Show answer</summary>

**False.** Previews typically have no SLA. The SLA starts at general availability.
</details>

**4. A company wants to run its payment system on a database feature that is in public preview. Is that a good idea?**

<details markdown="1">
<summary>Show answer</summary>

**No.** Preview features have no SLA, can change, and are not meant for production. The company should wait for GA or use a GA alternative.
</details>

**5. What is the correct order of the stages?**

<details markdown="1">
<summary>Show answer</summary>

**Private preview → public preview → general availability.** Later come deprecation and retirement.
</details>

**6. True or false: every feature in public preview will eventually become generally available.**

<details markdown="1">
<summary>Show answer</summary>

**False.** Microsoft can change or cancel a preview. Reaching GA is not guaranteed.
</details>

**7. A service is GA. Does that mean it is available in every Azure region?**

<details markdown="1">
<summary>Show answer</summary>

**No.** GA services can still be limited to certain regions. Check the "products available by region" page.
</details>

**8. Where should you look to find out which Azure features recently became generally available and which are being retired?**

<details markdown="1">
<summary>Show answer</summary>

**The Azure updates page.**
</details>

**9. Microsoft announces that a GA service will be retired. What is the minimum notice under the Modern Lifecycle Policy?**

<details markdown="1">
<summary>Show answer</summary>

**12 months**, when no replacement is offered. Previews and free services are excluded from this rule.
</details>

**10. A service has been deprecated but not yet retired. Does it still work, and is it still supported?**

<details markdown="1">
<summary>Show answer</summary>

**Yes to both.** It keeps working with support and SLA until the retirement date. It just gets no new features, and you should plan to migrate.
</details>

**11. Azure Storage is generally available. Can a single feature inside Azure Storage still be in preview?**

<details markdown="1">
<summary>Show answer</summary>

**Yes.** The lifecycle stage applies to individual features as well as whole services.
</details>

**12. Where in the Azure portal would you see a notice that a service *you use* is being retired?**

<details markdown="1">
<summary>Show answer</summary>

**Azure Service Health**, under health advisories.
</details>

**13. Which support plan is included with every Azure subscription at no extra cost?**

<details markdown="1">
<summary>Show answer</summary>

**Basic.**
</details>

**14. True or false: with the Basic plan, you can open a technical support ticket with a Microsoft engineer.**

<details markdown="1">
<summary>Show answer</summary>

**False.** Basic covers billing and subscription support plus self-help resources. Technical support starts with the Developer plan.
</details>

**15. A company runs production workloads and needs 24/7 technical support with a one-hour response for critical issues. It wants the lowest cost. Which plan?**

<details markdown="1">
<summary>Show answer</summary>

**Standard.** Developer is business hours only. Professional Direct also qualifies but costs more.
</details>

**16. A developer is evaluating Azure in a test environment and wants to ask engineers technical questions during business hours. Which is the cheapest plan that allows this?**

<details markdown="1">
<summary>Show answer</summary>

**Developer.**
</details>

**17. A company wants to create and manage its support tickets automatically from its own ticketing system. Which is the lowest plan that includes the Support API?**

<details markdown="1">
<summary>Show answer</summary>

**Professional Direct.**
</details>

**18. A large enterprise wants one support contract that covers Azure, Microsoft 365, and Dynamics 365, with an assigned account manager. Which plan?**

<details markdown="1">
<summary>Show answer</summary>

**Unified Enterprise.** The other plans cover Azure only.
</details>

**19. A customer on the Basic plan has a question about a charge on their invoice. Can they open a support request?**

<details markdown="1">
<summary>Show answer</summary>

**Yes.** Billing and subscription support is included in every plan, including Basic.
</details>

**20. True or false: upgrading from Standard to Professional Direct increases the SLA of your virtual machines.**

<details markdown="1">
<summary>Show answer</summary>

**False.** A support plan changes how fast Microsoft responds to you. It does not change a service's SLA.
</details>

---

## 11. Key Takeaways

1. **The order:** private preview → public preview → general availability → deprecation → retirement.
2. **Private preview** is for invited customers. **Public preview** is for everyone.
3. **Previews have no SLA** and are **not for production**. They can change or be cancelled.
4. **GA** means fully released: stable, supported, and backed by an **SLA**.
5. **Deprecated** services still work. **Retired** services are gone. You normally get **at least 12 months' notice**.
6. **Azure updates** is where you check what is new, in preview, or retiring.
7. **Support plans, in order:** Basic → Developer → Standard → Professional Direct → Unified Enterprise.
8. **Basic** is free and has **no technical support**. **Developer** is business hours, for non-production. **Standard** is the first **24/7** plan, for production.
9. **Professional Direct** adds architecture, operations, training, and the Support API. **Unified Enterprise** covers all Microsoft products.
10. A **support plan** is about **response time**. An **SLA** is about **uptime**. They are separate.

## References

- [Study guide for Exam AZ-900 (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900)
- [Infrastructure Lifecycle FAQ: Microsoft Azure (Microsoft Learn)](https://learn.microsoft.com/en-us/lifecycle/faq/azure-infrastructure)
- [Modern Lifecycle Policy (Microsoft Learn)](https://learn.microsoft.com/en-us/lifecycle/policies/modern)
- [Azure updates](https://azure.microsoft.com/updates/)
- [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/)
- [Compare Azure support plans](https://azure.microsoft.com/support/plans/)
- [Create an Azure support request (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request)
