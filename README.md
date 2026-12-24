<div align="center">

# Benjamin Borbe

**Software engineer in Wiesbaden, Germany**

I build Go libraries, systems that run on Kubernetes, and tools for working with people and AI agents.

![Go](https://img.shields.io/badge/Go-007D9C?style=flat-square&logo=go&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-B7410E?style=flat-square&logo=rust&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-444444?style=flat-square&logo=apachekafka&logoColor=white)

</div>

## My Task-Driven, AI-First Workspace

Every task starts as a Markdown file in one of my Obsidian vaults. I can assign it to myself, a colleague, a family member or an AI agent. If an agent can do it, an agent gets it, and only the questions it can't resolve reach me. Here is how that works for a code review.

### 1. Find the context

- **[Git AI Sync](https://github.com/bborbe/git-ai-sync)** — Keeps the vaults in sync through GitHub.
- **[Semantic Search](https://github.com/bborbe/semantic-search)** — Finds notes by meaning, so an agent doesn't need to know a filename.

### 2. Assign the work

- **[Vault CLI](https://github.com/bborbe/vault-cli)** — Manages tasks and goals. The review goes to a colleague or a review agent.
- **[Vault API](https://github.com/bborbe/vault-api)** — Offers the same tasks and goals over HTTP.
- **[Vault UI](https://github.com/bborbe/vault-ui)** — Shows who is working on what.

### 3. Run the agents

- **[Agent framework](https://github.com/bborbe/agent)** — Passes the task through Kafka and starts a Kubernetes job that does the review.
- **[Dark Factory](https://github.com/bborbe/dark-factory)** — Turns prompts into commits.
- **[Claude Code Router](https://github.com/bborbe/claude-code-router)** — Connects local and cluster agents to different AI providers.

### 4. Decide what needs me

- **[Claude Supervisor](https://github.com/bborbe/claude-supervisor)** — Organises my local Claude Code sessions. Workers ask their managers first, and each level answers what it can.
- **[Attention Controller](https://github.com/bborbe/attention-controller)** — My board for the questions that are left. It lets me keep about twenty things moving at once.

### 5. Read how it works

- **[Vault docs](https://github.com/bborbe/vault/tree/master/docs)** — How a task file is written: the task format, status and phase, goals and topics.
- **[Agent docs](https://github.com/bborbe/agent/tree/master/docs)** — How a task reaches an agent and comes back, from the controller through Kafka to the Kubernetes job.

## Go and Kafka

- **[kafka](https://github.com/bborbe/kafka)** — Go library for Kafka, with batch processing, transactions and metrics.
- **[kafka-topic-backup](https://github.com/bborbe/kafka-topic-backup)** — Incremental backup and restore for Kafka topics.
- **[run](https://github.com/bborbe/run)** · **[errors](https://github.com/bborbe/errors)** · **[cron](https://github.com/bborbe/cron)** — Smaller Go libraries I use across projects.

## Other tools and contributions

- **[TeamVault CLI](https://github.com/Seibert-Data/teamvault-cli)** — Command-line client I built for the TeamVault password manager. It now lives at Seibert-Data.
- **[tts](https://github.com/bborbe/tts)** — Local speech server for Apple Silicon Macs, written in Rust.
- **[TeamVault](https://github.com/seibert-media/teamvault)** — Self-hosted password manager for teams. I added options for syslog and the bind address.
- **[Rustidian](https://github.com/MasihMoafi/rustidian)** — Native Markdown editor for Obsidian vaults. I work on macOS integration and faster loading of large vaults.

## For fun

- **[Echo Sky Run](https://bborbe.github.io/echo-sky-run/)** — A platformer where you can stand on an echo of yourself.
- **[Driftline](https://bborbe.github.io/driftline/)** — A racing game where you chase the ghost of your best lap.
- **[All my browser games](https://bborbe.github.io/games/)**
