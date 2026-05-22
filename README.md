# Overview - Trey's Skill Repo

As I have become a more experienced engineer, leveraging specialized skills has been pivotal in my AI development. In this repo I will be sharing skills that are useful for engineering, productivity, and interviewing.


## Skills

### interview-me

Conducts an interactive interview session based on a given question or topic.

**How to use:**

```
interview-me given the following question: <your topic>
```

The skill will ask you to pick a depth (Surface / Standard / Deep), then ask one question at a time, providing feedback after each answer.

**Example (topic: "Designing a CMS system — specifically versioned docs"):**

**Agent:**

> **Topic:** Designing a CMS system — specifically versioned docs.
>
> **Choose a depth:**
> - **Surface** — Broad, high-level questions. 3-5 questions.
> - **Standard** — Moderate depth with follow-ups. 5-8 questions.
> - **Deep** — Thorough, rigorous probing. 8-12 questions.

**You:** Standard

**Agent:**

> **Q1:** At a high level, how would you model "versions" in a documentation CMS? For example, would each version be a full snapshot of the doc, a diff/patch against a previous version, or something else? Walk me through your reasoning.

**You:** I would personally use an immutable data object that is added as an append-only record in a database. I would most likely use some sort of pessimistic locking mechanism to ensure there are no overwrites of versions.

**Agent:**

> *Note: Strong instinct on immutability and append-only — that's the right foundation. You mentioned pessimistic locking but didn't contrast it with optimistic concurrency control (e.g., CAS or version stamps), which is more common in distributed systems for this pattern. Also, you didn't describe what a "version" record actually contains — is it a full content snapshot, a diff, or references? That choice has major implications for storage and retrieval.*
>
> **Q2:** When a user requests a specific version of a doc, how do you reconstruct it? Specifically, what does each version record store — the full document content, a diff against the previous version, or something else? Walk through the tradeoffs of your choice.

**You:** Let's stop there.

**Agent:**

> **Summary after 2 questions:**
>
> **Strengths:**
> - Correct instinct on immutability and append-only — that's the right data model foundation for versioned content.
>
> **Areas for improvement:**
> - Be ready to contrast pessimistic vs. optimistic locking and explain *why* you'd pick one over the other in context.
> - When proposing a data model, articulate what the record actually contains (full snapshot vs. diff vs. hybrid) and the tradeoffs — that's often the core of design questions like this.

---

### interview-me-with-context

Conducts an interactive interview session using a folder of reference documents (job description, question sheet, etc.) as context.

**How to use:**

```
interview-me with context from ./path/to/folder
```

The skill will read all documents in the folder, extract key themes and skills, then run an interview loop grounded in that context.

**Example (context files: Senior Backend Engineer job description at Acme Corp):**

**Agent:**

> **Topic:** Senior Backend Engineer at Acme Corp
>
> I've loaded your context documents — the job description emphasizes distributed systems, database design, and reliability engineering.
>
> **Choose a depth:**
> - **Surface** — Broad, high-level questions. 3-5 questions.
> - **Standard** — Moderate depth with follow-ups. 5-8 questions.
> - **Deep** — Thorough, rigorous probing. 8-12 questions.

**You:** Standard

**Agent:**

> **Q1:** The job description emphasizes experience with distributed systems. Can you describe a time you designed a system that had to handle concurrent writes? How did you ensure consistency?

**You:** In my last project we had an inventory system where multiple warehouse nodes could update stock levels simultaneously. We used event sourcing — every state change was appended as an immutable event to a log. The service would replay events to rebuild state. This gave us a full audit trail and avoided lost updates since events are never overwritten.

**Agent:**

> *Note: Good practical example of using event sourcing. However, you didn't address how you handled eventual consistency edge cases — the job description specifically calls out consistency patterns. Consider discussing how your system handled read lag or conflict resolution.*
>
> **Q2:** You mentioned replaying events to rebuild state. What happens when two events from different nodes conflict — for instance, two warehouses both decrement inventory that only has one unit left? How did your system resolve that?

**You:** We used a first-writer-wins strategy at the event log level. The log assigned a strict sequence number, so whichever event landed first in the log was the source of truth. The second event would trigger a compensating action — basically a rejection telling the second warehouse the stock was already claimed.

**Agent:**

> *Note: Solid answer on conflict resolution with a clear strategy (first-writer-wins + compensating actions). You connected it to business outcomes well. One gap: you didn't mention how clients learn about rejected events or how you handle the UX side of that — Acme's job description mentions "transparent failure handling" as a key requirement.*
>
> **Q3:** Let's shift to reliability. Acme's job post mentions designing for 99.9% uptime. How would you approach setting and measuring SLIs/SLOs for a system like the one you described?