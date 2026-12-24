# Benjamin Borbe

I'm a software engineer in Wiesbaden, Germany. I write Go libraries, build systems that run on Kubernetes, and make tools for the way I work with people and AI agents. For fun, I build browser games.

## Workspace for People and Agents

My notes and tasks live in Obsidian, in separate vaults for work, personal projects and family. Each task is a Markdown file with an assignee: me, a colleague, someone in my family or an AI agent. One tool led to the next. Here is how they fit together, with a code review as the example.

1. **Find the context.** [Git AI Sync](https://github.com/bborbe/git-ai-sync) keeps the vaults in sync through GitHub. [Semantic Search](https://github.com/bborbe/semantic-search) finds notes by meaning, so an agent doesn't need to know a filename. As my vaults grew, Obsidian got slow, so I started contributing to [Rustidian](https://github.com/MasihMoafi/rustidian).
2. **Assign the work.** [Vault CLI](https://github.com/bborbe/vault-cli) manages tasks and goals, [Vault API](https://github.com/bborbe/vault-api) offers them over HTTP, and [Vault UI](https://github.com/bborbe/vault-ui) shows who is working on what. The review can go to a colleague or to a review agent.
3. **Run the agents.** My laptop couldn't keep up with all of them, so the specialists run on Kubernetes. The [agent framework](https://github.com/bborbe/agent) passes the task through Kafka and starts a job that does the review and records the result. Release agents work the same way, and so does [Dark Factory](https://github.com/bborbe/dark-factory), which turns prompts into commits. [Claude Code Router](https://github.com/bborbe/claude-code-router) connects local and cluster agents to different AI providers.
4. **Decide what needs me.** Once agents did most of the work, my attention became the bottleneck. [Claude Supervisor](https://github.com/bborbe/claude-supervisor) arranges the Claude Code sessions on my laptop as a tree: a fleet manager, topic managers for weeks or months of work, goal managers for up to a week, and workers that write the code. A worker asks its manager first, and each level answers what it can. Only the remaining questions reach my board, the Attention Controller. That lets me keep about twenty things moving at once.

## Go and Kafka

- [kafka](https://github.com/bborbe/kafka): Go library for working with Kafka, with batch processing, transactions and metrics.
- [kafka-topic-backup](https://github.com/bborbe/kafka-topic-backup): incremental backup and restore for Kafka topics, one partition at a time.
- Smaller Go libraries I use everywhere: [run](https://github.com/bborbe/run) for concurrent functions, [errors](https://github.com/bborbe/errors) and [cron](https://github.com/bborbe/cron).

## Other tools I built

- [TeamVault CLI](https://github.com/Seibert-Data/teamvault-cli): use the TeamVault password manager from the command line. I created it, and it now lives at Seibert-Data.
- [tts](https://github.com/bborbe/tts): a speech server written in Rust that runs locally on Apple Silicon Macs.

## Projects I like and contribute to

- [TeamVault](https://github.com/seibert-media/teamvault): a self-hosted password manager for teams. I added options for syslog and the bind address.
- [Rustidian](https://github.com/MasihMoafi/rustidian): a native Markdown editor that opens Obsidian vaults. I work on macOS integration and faster loading of large vaults.

## For fun

- [Echo Sky Run](https://bborbe.github.io/echo-sky-run/): a platformer where you can stand on an echo of yourself.
- [Driftline](https://bborbe.github.io/driftline/): a racing game where you chase the ghost of your best lap.
- [All my browser games](https://bborbe.github.io/games/)
