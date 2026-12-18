<a href="https://portfoli-vert-sigma.vercel.app/">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img src="./assets/hero-dark.svg" width="100%" alt="Nandini Raj. Everything arrives twice. It only counts once. Backend engineer, co-founder and CTO of CrediTouch.">
  </picture>
</a>

Queues repeat jobs. Customers press Pay twice. Networks retry. I build backends where the second arrival changes nothing.

I built [Helium Smart Air](#helium-smart-air)'s backend from an empty repository, and I'm co-founder and CTO of [CrediTouch](#creditouch), where we help finance teams get paid.

**[Email](mailto:nandiniraj175@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/nandini-raj-6787242a1/)** · **[Portfolio](https://portfoli-vert-sigma.vercel.app/)** · **[LeetCode](https://leetcode.com/u/Nandini_Raj/)**

<br>

## What I do when it goes wrong

| What goes wrong | What my system does | Built for |
| :-- | :-- | :-- |
| The queue hands out the same job twice | Claims the message in Redis before sending. The second worker finds the claim and steps back. | Helium, messaging |
| The API times out and nobody knows if the message left | Keeps the claim and waits for a delivery report. Retries once at most, then asks a person. | Helium, messaging |
| Two requests confirm one payment at the same moment | Confirms in a single conditional write. The first wins, and one sale is recorded. | Helium, checkout |
| The process dies between saving and publishing | Saves the event in the same transaction as the change, and publishes it afterwards. | Helium, order events |
| A partner's service goes down | Stops calling, backs off, tests with one call, and gives a person whatever still fails. | Helium, integrations |
| A payment reminder is due but the books are out of date | Reads the invoice again, or holds the reminder. | CrediTouch, reminders |
| An office PC loses its connection halfway through a sync | Keeps unsent records on disk, and moves its bookmark only after a complete read. | CrediTouch, Connector |

<br>

## Helium Smart Air

**Software Development Engineer Intern, August 2026 to present**

Helium sells its own air conditioners online. I spent my first months on the storefront: payments, couriers, A/B tests. Then I designed and built the company's backend service, and I'm its only author.

Its first job was WhatsApp campaigns. The sender slows itself down when WhatsApp pushes back, can be paused within seconds, and never sends a message it has already claimed. It has been in production since November 2026.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/proof-light.svg">
  <img src="./assets/proof-dark.svg" width="100%" alt="Load test: a campaign to 100,000 recipients with 0 messages sent twice. 313 messages a second sustained, 319 seconds to settle them all, 0 sent while paused. Run locally on a laptop against a simulated WhatsApp API.">
</picture>

<details>
<summary><b>How it's built</b></summary>
<br>

- **One codebase, three ways to run:** an HTTP API, a background worker and small Lambda functions, in NestJS and TypeScript. Modules can only use each other's public interface, and a lint rule enforces it.
- **AWS, described in code:** ECS Fargate, Lambda, SQS, EventBridge, DocumentDB and S3, all in CDK. GitHub Actions deploys without stored cloud keys.
- **Tested against things that misbehave:** I wrote stand-ins for partner APIs that duplicate, reorder, hang and fail. There are 700+ automated tests.
- **Decisions on paper:** 29 architecture decision records, including the ones that reversed earlier ones.

</details>

<br>

## CrediTouch

**Co-founder and CTO, 2026 to present** · [creditouch.ai](https://creditouch.ai)

Accounting software records the invoice. After that, finance teams chase the money from spreadsheets and inboxes. CrediTouch tells them who to call today and why, sends the reminders, and checks every promise against the money that arrives. We started with 18 conversations with finance teams.

I work on the web app, the accounting integrations and the CrediTouch Connector. The Connector exists because Tally, which many Indian companies keep their books in, runs on a PC in the office where no cloud can reach it. So I wrote a Windows service that reads it, never changes it, and sends every record out.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/connector-light.svg">
  <img src="./assets/connector-dark.svg" width="100%" alt="Tally, on the customer's PC, is read by the Connector, which keeps an outbox and sends signed, outbound-only HTTPS to CrediTouch. Nothing listens on the customer's network. CrediTouch mirrors the data, then maps it.">
</picture>

<details>
<summary><b>Decisions I'd defend</b></summary>
<br>

- **The books own the money.** Once accounting software is connected, we never keep a second ledger. Every field has one owner, so there's nothing to merge.
- **The Connector understands nothing.** It reads and forwards. Meaning is worked out on the server, so a mapping mistake is fixed once and not on every customer's PC.
- **Nothing listens.** The Connector only makes outbound, signed requests. Its key is created on the machine and can't be exported.

Next.js, NestJS, PostgreSQL with row-level security, and .NET 10 for the Connector.

</details>

<br>

## Before that

**[FlowFinder](https://flowfinder.vercel.app/)** checks a web page for accessibility problems, compares it with its Figma design, asks Gemini for a fix and opens the pull request. Built with a collaborator. [Web app](https://github.com/NandiniRaj82/FlowFinder-FE) · [API](https://github.com/NandiniRaj82/FlowFinder-BE)

**Dokaai**, engineering intern, 2025. Fixed 25+ production interface defects, tuned slow queries and documented the API.

**Koach**, engineering intern, 2025. Built 15+ components used by three teams, and cut a query from 250 ms to 40 ms.

**IIIT Raichur**, B.Tech in Computer Science, class of 2027. Project Lead at the SciTech Club, Smart India Hackathon, and 300+ LeetCode problems in C++.

<br>

## Say hello

I'm looking for backend and product engineering roles for 2027. If your system has a "this should never happen twice" problem, I'd like to hear about it: **[nandiniraj175@gmail.com](mailto:nandiniraj175@gmail.com)**
