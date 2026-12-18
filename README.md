
<!-- =========================================================
     NANDINI RAJ | GITHUB PROFILE README
     Replace resume.pdf with your actual resume file path in GitHub.
     ========================================================= -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0d1117&height=240&section=header&text=NANDINI%20RAJ&fontSize=70&fontColor=ffffff&fontAlignY=42&desc=SOFTWARE%20ENGINEER%20%2F%20BUILDER%20%2F%20FOUNDER&descAlignY=68&descSize=17&animation=fadeIn" width="100%" />

<br/>

<a href="https://creditouch.ai">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=2500&pause=800&color=58A6FF&center=true&vCenter=true&width=700&lines=Building+production+systems+that+actually+ship.;Co-founder+%26+CTO+%40+CrediTouch.;Backend+Engineering+%7C+Distributed+Systems+%7C+Full+Stack.;Turning+ideas+into+working+software." />
</a>

<br/><br/>

<a href="https://github.com/NandiniRaj82">
<img src="https://img.shields.io/badge/GitHub-NandiniRaj82-161b22?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/nandini-raj-6787242a1/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-161b22?style=for-the-badge&logo=linkedin&logoColor=0A66C2"/>
</a>
<a href="https://creditouch.ai">
<img src="https://img.shields.io/badge/CrediTouch-Co--founder-161b22?style=for-the-badge&logo=googlecloud&logoColor=58A6FF"/>
</a>
<a href="https://leetcode.com/u/Nandini_Raj/">
<img src="https://img.shields.io/badge/LeetCode-300%2B-161b22?style=for-the-badge&logo=leetcode&logoColor=FFA116"/>
</a>

<br/><br/>

**Computer Science & Engineering · IIIT Raichur · Class of 2027**

</div>

---

## `01` / About

I'm a Computer Science undergraduate at **IIIT Raichur**, a software engineer, and a startup co-founder.

I enjoy working at the intersection of backend engineering, distributed systems, cloud infrastructure, and product development.

I've built production systems from scratch, worked across the full stack, and taken ownership of features from architecture to deployment.

Currently, I'm a Software Development Engineer Intern at **Helium Smart Air**, where I build production backend infrastructure on AWS. I'm also building **CrediTouch**, a B2B fintech product focused on automating accounts receivable.

```typescript
const nandini = {
  education: "IIIT Raichur · B.Tech CSE · 2027",
  roles: [
    "Software Development Engineer Intern",
    "Co-founder & CTO @ CrediTouch",
    "Project Lead @ SciTech Club"
  ],
  interests: [
    "Backend Engineering",
    "Distributed Systems",
    "Cloud Infrastructure",
    "Full-Stack Development",
    "AI Engineering"
  ],
  currentlyBuilding: ["Helium Smart Air", "CrediTouch"],
  leetcode: "300+ problems solved in C++",
};
```

## `02` / Engineering at a glance

<div align="center">

| | |
|:---:|:---|
| **3** | Software Engineering Internships |
| **66K+** | Lines of code written at Helium Smart Air |
| **500+** | Automated tests written |
| **28** | Architecture Decision Records |
| **100K** | Recipients in a campaign load test |
| **0** | Duplicate sends in that load test |
| **300+** | LeetCode problems solved |

</div>

---

## `03` / Experience

### Software Development Engineer Intern

**Helium Smart Air** · Aug 2026 — Present

<sub>BACKEND ENGINEERING / AWS / DISTRIBUTED SYSTEMS</sub>

Building the company's core backend service from scratch using NestJS and TypeScript, running in production on AWS.

- Architected and built a production backend using NestJS, TypeScript, ECS, Lambda, SQS, EventBridge, DocumentDB, and S3.
- Implemented infrastructure as code using AWS CDK and GitHub Actions CI/CD with keyless OIDC deployments.
- Designed a WhatsApp campaign and CRM engine using Redis token-bucket rate limiting and at-most-once send claims.
- Load-tested a 100,000-recipient campaign at 313 messages/sec with zero duplicate sends.
- Built webhook intake handling 5,000 requests with p99 latency of 219 ms.
- Developed an event-driven after-sales system using transactional outbox patterns, idempotent consumers, retries, and dead-letter queues.
- Built an A/B testing engine with Next.js middleware and server-side Google Analytics 4 event tracking.
- Hardened checkout and payments with idempotent payment verification, double-payment protection, and payment reconciliation.
- Integrated Flipkart Seller, DTDC, Delhivery, and Shadowfax APIs for automated shipping and tracking.

<sub>TECH: NestJS · TypeScript · AWS · Redis · DocumentDB · SQS · EventBridge · Next.js · Docker · CDK</sub>

### Software Development Engineer Intern

**Dokaai** · Jun 2025 — Sep 2025

<sub>FRONTEND ENGINEERING / PERFORMANCE</sub>

- Fixed 25+ production UI/UX defects in a live React application.
- Optimized database queries and indexes, improving application performance by 20%.
- Rebuilt responsive interfaces using CSS Grid and Flexbox.
- Integrated REST APIs and documented them using Docusaurus and Redocusaurus.

<sub>TECH: React · REST APIs · Databases · CSS · Docusaurus</sub>

### Software Development Engineer Intern

**Koach** · Jan 2025 — Mar 2025

<sub>FRONTEND ENGINEERING / COMPONENT ARCHITECTURE</sub>

- Built 15+ reusable React/Next.js components used by 3 project teams.
- Reduced frontend development time by 30%.
- Redesigned a data-rendering pipeline using JSON schemas, improving client-side rendering by 25%.
- Optimized database indexes, reducing query time from 250 ms to 40 ms.

<sub>TECH: React · Next.js · JavaScript · JSON Schema · SQL</sub>

---

## `04` / Selected Projects

### FlowFinder

**AI-Powered Accessibility & Design Audit Platform**

<sub>AI ENGINEERING / DEVELOPER TOOLS / ACCESSIBILITY</sub>

An automated platform that identifies accessibility violations and UI design inconsistencies, then helps developers fix them.

- Automated WCAG 2.1 accessibility checks using Lighthouse and Axe Core.
- Built a design consistency engine using the Figma API, IoU-based matching, and pixel diffing.
- Integrated Gemini-powered fix generation.
- Added SSE streaming for real-time AI responses.
- Implemented automatic GitHub pull request creation, taking issues from detection to fix.

**Stack:** React · TypeScript · Lighthouse · Axe Core · Figma API · Gemini · SSE · GitHub API

[Live Demo](#) · [GitHub Repository](#)

---

### CrediTouch

**Co-founder & CTO · B2B Fintech SaaS**

<sub>PRODUCT ENGINEERING / FINTECH / FULL STACK</sub>

Building accounts receivable software that helps finance teams replace manual Excel-based collections and repetitive customer follow-ups.

- Conducted 10+ customer interviews before starting development.
- Built the backend and core product workflows.
- Designed a collections workflow around overdue invoices, payment promises, disputes, and follow-ups.
- Working toward automating accounts receivable operations for B2B finance teams.

**Stack:** Next.js · TypeScript · NestJS · PostgreSQL · Drizzle · FastAPI · Gemini · GCP

[Website](https://creditouch.ai)

---

### Real-Time QR-Based Attendance System

<sub>BACKEND ENGINEERING / REAL-TIME SYSTEMS</sub>

A secure event attendance system using dynamic, time-bound QR codes.

- Built a REST API for QR generation and attendance recording.
- Implemented time-bound dynamic QR codes to prevent reuse.
- Designed indexed database queries for low-latency reads and writes under concurrent usage.
- Applied object-oriented design principles.

**Stack:** Node.js · React · REST APIs · MongoDB

[GitHub Repository](#)

---

## `05` / Tech Stack

<div align="center">

### Languages

<img src="https://skillicons.dev/icons?i=cpp,typescript,javascript,python,sql&theme=dark" />

### Backend & APIs

<img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,fastapi,flask&theme=dark" />

### Frontend

<img src="https://skillicons.dev/icons?i=react,nextjs,redux,tailwind,flutter&theme=dark" />

### Databases & Infrastructure

<img src="https://skillicons.dev/icons?i=mongodb,postgres,mysql,firebase,redis,aws,docker,kubernetes&theme=dark" />

### Developer Tools

<img src="https://skillicons.dev/icons?i=git,github,linux,postman,figma&theme=dark" />

</div>

<sub>Also working with: Amazon DocumentDB · AWS CDK · SQS · EventBridge · Lambda · ECS · GitHub Actions · WebSockets · Server-Sent Events · Jest · Playwright</sub>

---

## `06` / Beyond Engineering

### Project Lead — SciTech Club

**IIIT Raichur**

Leading technical initiatives and peer-learning activities within the campus tech community.

- Coordinating student-led technical projects.
- Encouraging hands-on development and collaborative learning.
- Helping students move from ideas to implementation.

### Smart India Hackathon

<sub>NATIONAL LEVEL</sub>

Participated in Smart India Hackathon, working on collaborative problem-solving and technical project development.

---

## `07` / Problem Solving

<div align="center">

<a href="https://leetcode.com/u/Nandini_Raj/">
<img src="https://leetcard.jacoblin.cool/Nandini_Raj?theme=dark&font=JetBrains%20Mono&ext=heatmap" width="90%" />
</a>

<br/>

**300+ problems solved · C++ · Data Structures & Algorithms**

</div>

---

## `08` / GitHub

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=NandiniRaj82&show_icons=true&theme=github_dark&hide_border=true&rank_icon=github&include_all_commits=true" height="180"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=NandiniRaj82&layout=compact&theme=github_dark&hide_border=true&langs_count=8" height="180"/>

<br/>

<img src="https://streak-stats.demolab.com?user=NandiniRaj82&theme=github-dark-blue&hide_border=true" width="90%"/>

</div>

---

## `09` / Let's Connect

I'm interested in building impactful products, working on challenging engineering problems, and collaborating with people who enjoy shipping things.

<div align="center">

<a href="mailto:nandiniraj175@gmail.com">
<img src="https://img.shields.io/badge/Email-Let's_Talk-161b22?style=for-the-badge&logo=gmail&logoColor=EA4335"/>
</a>

<a href="https://www.linkedin.com/in/nandini-raj-6787242a1/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-161b22?style=for-the-badge&logo=linkedin&logoColor=0A66C2"/>
</a>

<a href="https://creditouch.ai">
<img src="https://img.shields.io/badge/CrediTouch-Explore-161b22?style=for-the-badge&logo=googlecloud&logoColor=58A6FF"/>
</a>

<a href="https://github.com/NandiniRaj82">
<img src="https://img.shields.io/badge/GitHub-Follow-161b22?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0d1117&height=100&section=footer" width="100%"/>

</div>
