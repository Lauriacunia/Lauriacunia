<div align="center">

<img src="docs/images/banner.svg" alt="Hi, I'm Laura. AI-assisted development and agent orchestration. On a dark grid, an orchestrator sends work to three agents, ending in a human check." width="100%">

# Laura Acuña (she/her)

**Full-stack developer building with AI agents: they do the legwork, I keep the judgment.**

📍 Porto, Portugal, by way of Argentina

### [👋 Let's talk on LinkedIn](https://www.linkedin.com/in/lauriacunia)

</div>

Right now I'm into **AI-assisted development and agent orchestration**: giving each agent one clear job, having another one check the work, and keeping a human in charge of what gets shipped. Under that there's full-stack experience, an eye for UX/UI, and a past life in health, teaching and art.

## 🚀 What I'm building

### 🧉 [ng-mates](https://github.com/Lauriacunia/ng-mates)

**A Claude Code plugin with three Angular 22 agents: one builds, one tries to break it, one gives the verdict.**

They share the same standards, the reviewer is read-only and none of them commits. In a small experiment (not a benchmark) with six planted bugs, the tester and the reviewer each found all six, plus a seventh nobody had planted on purpose.

### 🎒 [School Support App](https://github.com/Lauriacunia/school-support-app-orchestrator) · [try it live](https://school-support-app-orchestrator.vercel.app)

**Helps a 3rd-grade student in Portugal with homework and test review. One family uses it every week.**

Built with Angular 22 and Tailwind CSS v4. An orchestrator plans and delegates to developer, reviewer and teacher agents. The reviewer never sees the developer's reasoning, so the review stays independent.

### 🎸 [gt-tab-maker](https://github.com/Lauriacunia/gt-tab-maker)

**An agent that turns messy guitar tab screenshots and PDFs into clean, printable PDFs.**

AI handles perception and judgment; a deterministic Python renderer handles layout. The agent checks its render against the source and marks anything it can't read with `?` instead of guessing.

## 🤖 How I work with agents

This is the loop behind the school app. Look at the way back: work that fails review goes round again.

```mermaid
flowchart LR
    A["🙋 I ask"] --> B["🧭 Orchestrator<br/>plans"]
    B --> C["🛠️ Developer<br/>builds"]
    C --> D["🔍 Reviewer<br/>read-only"]
    D -- changes --> C
    D -- approved --> E["✅ A human<br/>commits"]
```

- **Separate roles.** The author of a piece of work doesn't get to approve it.
- **Verify, don't trust.** Tests, lint, builds and a second pair of (artificial) eyes.
- **Right tool for the job.** AI where judgment is needed, plain code where the same input must give the same output.

## 🧰 Toolbox

- **AI-assisted development:** Claude Code, subagents, skills, plugins, agent orchestration
- **Front end:** TypeScript, JavaScript, Angular, React, Vue, Tailwind CSS
- **Back end:** Java, Spring Boot, Node.js, PHP, Symfony, Python, databases
- **Design:** UX/UI design and design tools
- **Also explored in side and practice repos:** NestJS, Django, FastAPI, Quarkus, MongoDB, Docker, Jenkins


---

<div align="center">

**Building something with agents, or looking for someone who does?**

[Let's connect on LinkedIn](https://www.linkedin.com/in/lauriacunia) 🧉

</div>
