# MCP Tips & Knowledge Base

> **Environment:** Qwen 3.7 Max | UVX | NPX
> **Last Updated:** July 16, 2026
> **Reference Chat:** [Qwen Chat Log](https://chat.qwen.ai/s/8e0e041a-1904-491e-bfc0-0290689a45fb?fev=0.2.72)

---

## Table of Contents

1. [Overview](#overview)
2. [🚀 Quick Setup: Desktop Commander (The Strongest MCP)](#-quick-setup-desktop-commander-the-strongest-mcp)
3. [🎭 Quick Setup: Playwright MCP (Browser Control)](#-quick-setup-playwright-mcp-browser-control)
4. [🧠 Pro Tip: Flat File Memory System (No Memory MCP Needed)](#-pro-tip-flat-file-memory-system-no-memory-mcp-needed)
5. [📋 Pro Tip: Local Markdown Kanban (Task Manager)](#-pro-tip-local-markdown-kanban-task-manager)
6. [🎯 Convergence: The Complete Local Brain (Replacing `@modelcontextprotocol/server-memory`)](#-convergence-the-complete-local-brain-replacing-modelcontextprotocolserver-memory)
7. [🔀 Git & GitHub: No MCP Needed — Terminal is King](#-git--github-no-mcp-needed--terminal-is-king)
8. [📦 Quick Setup: Repomix MCP (Codebase Packing for AI Analysis)](#-quick-setup-repomix-mcp-codebase-packing-for-ai-analysis)
9. [🔍 Quick Setup: Tavily MCP (Web Search & Research)](#-quick-setup-tavily-mcp-web-search--research)
10. [📚 Quick Setup: Context7 MCP (Library Documentation)](#-quick-setup-context7-mcp-library-documentation)
11. [📄 Pro Tip: llms.txt vs llms-full.txt — Smart Documentation Fetching](#-pro-tip-llmstxt-vs-llms-fulltxt--smart-documentation-fetching)
12. [🗄️ Databases: No MCP Needed — Terminal is King](#-databases-no-mcp-needed--terminal-is-king)
13. [UVX Notes](#uvx-notes)
14. [NPX Notes](#npx-notes)
15. [Qwen 3.7 Max Specifics](#qwen-37-max-specifics)
16. [Tips & Tricks](#tips--tricks)
17. [Known Bugs & Issues](#known-bugs--issues)
18. [Feature Requests & UX Recommendations](#feature-requests--ux-recommendations)
19. [Troubleshooting](#troubleshooting)

> 📖 **Part 2 — Advanced Terminal Automation:** Zapier, Task Scheduler, AutoHotkey, n8n, WhatsApp → [mcp_tools_part2.md](./mcp_tools_part2.md)

---

## Overview

<!-- Add your MCP overview notes here -->

---

## 🚀 Quick Setup: Desktop Commander (The Strongest MCP)

Desktop Commander is the most powerful MCP available — it gives the LLM full control over your file system, terminal processes, and system operations (23+ tools). Here's how to set it up with **UVX + NPX** on Qwen Desktop:

### Step 1: Start the MCP Server (Terminal)

Open a terminal (PowerShell, CMD, or any terminal) and run:

```powershell
uvx mcp-proxy --port=8080 -- npx -y @wonderwhy-er/desktop-commander
```

> **What this does:**
> - `uvx` runs the MCP proxy (Python-based, via UV)
> - `--port=8080` exposes it on `http://127.0.0.1:8080`
> - `npx -y @wonderwhy-er/desktop-commander` launches the actual MCP server
>
> **Keep this terminal running!** Don't close it.

### Step 2: Configure Qwen Desktop App

Open Qwen Desktop → Settings → MCP Servers → Add Server, and enter:

| Field | Value |
|-------|-------|
| **Type** | SSE (Server Sent Event) |
| **URL** | `http://127.0.0.1:8080/sse` |

### Step 3: You're Ready! 🎉

Both must be running **simultaneously**:
- ✅ Terminal running the `uvx mcp-proxy` command
- ✅ Qwen Desktop configured with the SSE URL

Once connected, the LLM can use tools like `list_directory`, `read_file`, `write_file`, `start_process`, `edit_block`, and more!

---

## 🎭 Quick Setup: Playwright MCP (Browser Control)

Playwright MCP gives the LLM full control over your browser — clicking, typing, navigating, reading page content, and automating workflows. Here's how to set it up with **Brave Browser** using **NPX** on Qwen Desktop:

### Step 1: Close Brave Browser Completely

Make sure **all instances** of Brave are closed before proceeding. This is required for the remote debugging port to work correctly.

> ⚠️ If Brave is already running, the `--remote-debugging-port` flag will be ignored.

### Step 2: Launch Brave with Remote Debugging Enabled (Terminal 1)

Open a terminal (PowerShell) and run:

```powershell
& "C:\Users\RAJEEV KUMAR\AppData\Local\BraveSoftware\Brave-Browser\Application\brave.exe" --remote-debugging-port=9222
```

> **What this does:**
> - `&` invokes the Brave executable from its installed path
> - `--remote-debugging-port=9222` opens a Chrome DevTools Protocol (CDP) endpoint on `http://localhost:9222`
>
> **Brave will open a new window.** Keep this terminal running.

### Step 3: Start Playwright MCP (Terminal 2 — Keep Running Continuously)

Open a **second terminal** and run:

```powershell
npx @playwright/mcp@latest --port 8931 --cdp-endpoint http://localhost:9222
```

> **What this does:**
> - `npx @playwright/mcp@latest` fetches and runs the latest Playwright MCP server
> - `--port 8931` exposes the MCP server on `http://localhost:8931`
> - `--cdp-endpoint http://localhost:9222` connects Playwright to your Brave browser's debugging port
>
> **This terminal must stay running continuously!** It bridges Qwen Desktop to your live browser.

### Step 4: Configure Qwen Desktop App

Open Qwen Desktop → Settings → MCP Servers → Add Server, and enter:

| Field | Value |
|-------|-------|
| **Type** | StreamableHTTP |
| **URL** | `http://localhost:8931/mcp` |

### Step 5: You're Ready! 🎉

All three must be running **simultaneously**:
- ✅ Brave browser (launched with `--remote-debugging-port=9222`)
- ✅ Playwright MCP terminal (running on port 8931, connected to CDP endpoint)
- ✅ Qwen Desktop configured with the StreamableHTTP URL

Once connected, the LLM can control your browser — navigate pages, click buttons, fill forms, take screenshots, read content, and automate entire web workflows!

---

## 🧠 Pro Tip: Flat File Memory System (No Memory MCP Needed)

Many terminal power-users actually prefer this over the official `@modelcontextprotocol/server-memory` because it is **transparent, easy to edit manually**, and **doesn't require running an extra background server**.

Since Desktop Commander MCP gives the AI direct read/write access to your filesystem and the ability to execute shell commands, you can force Qwen to manage its own memory bank.

Here is exactly how to command Qwen to set this up and maintain it.

---

### Step 1: The "Master Setup" Prompt

Copy and paste this exact prompt into your Qwen chat. This acts as the "System Instructions" for your custom memory system.

> **"I am using the Desktop Commander MCP, which gives you full read/write access to my filesystem and terminal. Instead of using a separate Memory MCP, I want you to build and maintain a custom 'Flat File Memory' system using my local files.**
>
> **Please execute the following rules strictly:**
>
> **1. INITIALIZATION (Do this now):**
> Use Desktop Commander to check if the directory `~/.ai_memory` exists. If it doesn't, create it. Then, check if the file `~/.ai_memory/server_memory.md` exists. If it does not, create it using Desktop Commander and populate it with a basic Markdown template with headers like: `# User Preferences`, `# Current Projects`, `# Terminal/Shell Setup`, and `# Important Decisions`.
>
> **2. AUTO-LOAD (Every new session):**
> Whenever we start a new conversation, your very first action must be to use Desktop Commander to read the contents of `~/.ai_memory/server_memory.md`. Do not ask me for context; read the file first so you already know my environment and projects.
>
> **3. AUTO-SAVE (During the session):**
> Whenever you learn a new preference of mine, figure out my project architecture, or we agree on a specific way to do something, proactively use Desktop Commander to append or update `server_memory.md`. Do not ask for permission to save; just do it and briefly confirm what you updated.
>
> **4. FORMATTING:**
> Always maintain the file in clean Markdown so it is easy for you to parse later and easy for me to read manually via my terminal (`cat ~/.ai_memory/server_memory.md`).**"

---

### Step 2: How It Works in Practice (The Workflow)

Once you give it that prompt, here is how your terminal workflow changes:

| Actor | Action |
|-------|--------|
| **You** | "Hey, I'm working on a new Node.js API using Express and Postgres. Also, I hate using `npm`, I strictly use `pnpm`." |
| **Qwen (Internal)** | *I need to remember this.* → *Uses Desktop Commander to append to `~/.ai_memory/server_memory.md` under `# User Preferences` and `# Current Projects`.* |
| **Qwen (Reply)** | "Got it. I've updated my memory. I'll make sure to use `pnpm` for all package management and assume an Express/Postgres stack for this API. What's the first endpoint we are building?" |

The next time you open a new chat window days later, Qwen will immediately read that file and say: *"Welcome back. I see we are working on the Express/Postgres API. What are we coding today?"*

---

### 🚀 Level 2 Pro-Tip: Project-Specific Memory

Having one global `server_memory.md` is great, but terminal users often work on multiple repos. You can use Desktop Commander to create **Local Project Memory**.

Add this rule to the Master Prompt above:

> **"PROJECT LOCAL MEMORY:** If we are working inside a specific Git repository, create a hidden file called `.ai_context.md` in the root directory of that repo. Store highly specific details about that repo's architecture, database schema, and API routes in that file. Always read `.ai_context.md` if it exists in the current working directory before reading the global memory."

**Why this makes you a god:**
If you clone a repo to your terminal, start a new chat, and type "Explain this codebase," Qwen will use Desktop Commander to check for `.ai_context.md`. If you left notes in it from a previous session, Qwen **instantly knows the architecture** without having to read 50 files.

---

### Terminal Commands to Manage Your Memory

Because you are using standard files, you can manage your AI's memory directly from your terminal without even talking to the AI:

| Action | Command |
|--------|---------|
| See what the AI knows about you | `cat ~/.ai_memory/server_memory.md` |
| Edit the AI's memory manually | `nvim ~/.ai_memory/server_memory.md` (or `nano`, `vim`, `code`) |
| Make the AI forget something | Just delete the line from the file using your terminal editor |

This "Flat File" approach perfectly aligns with the **"Terminal is King"** philosophy. It is **transparent**, you **own the data**, and it relies entirely on **standard filesystem tools**!

---

## 📋 Pro Tip: Local Markdown Kanban (Task Manager)

Relying on external APIs (like Todoist) means dealing with tokens, rate limits, and internet latency. By using **Desktop Commander MCP**, you can build a **Local Markdown Kanban System**. It is 100% free, works offline, and integrates perfectly with the AI's ability to write code and manage files.

### Step 1: The "Task Master" Setup Prompt

Copy and paste this exact prompt into Qwen. This programs the AI to manage its own flat-file task system.

---

**Copy/Paste this to Qwen:**

> **"I am using the Desktop Commander MCP. I want you to act as my Local Task Manager using a flat-file Markdown system, replacing the need for a Todoist MCP.**
>
> **Please execute the following rules strictly:**
>
> **1. INITIALIZATION:**
> Use Desktop Commander to check if the directory `~/.ai_tasks` exists. If not, create it.
> Inside it, create a file named `master_plan.md`. Populate it with this exact template:
> ```markdown
> # 🧠 AI Task Master
> ## 📥 Inbox
> - (Quick thoughts and unassigned tasks go here)
>
> ## 🚀 Active Projects
> (Detailed project breakdowns go here)
>
> ## ✅ Completed
> (Move finished tasks here)
> ```
>
> **2. PLANNING & BREAKDOWN:**
> When I give you a large goal (e.g., 'Build a Python web scraper'), do not just start coding. First, add it to `master_plan.md` under `## 🚀 Active Projects`. Break it down into granular, actionable checkboxes (e.g., `- [ ] Setup virtual environment`, `- [ ] Write fetch logic`).
>
> **3. AUTO-CHECKOFF (The Magic Step):**
> As we work together and you use Desktop Commander to create files, write code, or execute terminal commands, **you must update `master_plan.md`**. When you finish a step, read the file, change the `- [ ]` to `- [x]` for that specific task, and save the file. Tell me what you just checked off.
>
> **4. CONTEXT LOADING:**
> At the start of any new session, your first action is to read `~/.ai_tasks/master_plan.md` so you know exactly what we were working on and what is left to do.**"

---

### Step 2: How to Use It in Practice

Once Qwen acknowledges the setup, your workflow becomes incredibly streamlined.

| Scenario | You Say | Qwen Does |
|----------|---------|-----------|
| **Capturing an Idea** | "Add a task to figure out why my Docker containers are eating all my RAM." | Uses Desktop Commander to write `- [ ] Investigate Docker RAM usage` under `## 📥 Inbox`. Replies: *"Added to Inbox."* |
| **Executing & Auto-Checking** | "Let's tackle the Docker RAM issue. Start investigating." | Reads plan → Runs `docker stats --no-stream` → Finds Node container using 2GB → Updates `[ ]` to `[x]` → Replies: *"Step 1 checked off! The issue is multi-stage builds."* |

---

### 🚀 Level 2 Pro-Tip: Terminal Integration

Because your tasks are just a simple Markdown file in your home directory, you don't even need to talk to the AI to check your tasks. Add these aliases to your `.bashrc` or `.zshrc`:

```bash
# View your AI-managed tasks instantly
alias tasks='cat ~/.ai_tasks/master_plan.md'

# View ONLY your uncompleted tasks using grep
alias pending='grep "\- \[ \]" ~/.ai_tasks/master_plan.md'

# View ONLY completed tasks
alias done='grep "\- \[x\]" ~/.ai_tasks/master_plan.md'
```

Now, whenever you open a fresh terminal window, just type `pending` and hit enter — you get an instant, color-coded list of everything the AI still needs to do for you.

---

### Why This Beats the Official Todoist MCP

| Advantage | Details |
|-----------|---------|
| **No API Rate Limits** | You aren't pinging Todoist servers every time the AI completes a step. |
| **Version Control** | Because it's a local file, you can `git init` your `~/.ai_tasks` folder and track the history of your projects over time! |
| **Total Context** | The AI reads the file in milliseconds at the start of a chat, instantly restoring your exact project state without waiting for an API handshake. |

---

## 🎯 Convergence: The Complete Local Brain (Replacing `@modelcontextprotocol/server-memory`)

The official `@modelcontextprotocol/server-memory` MCP uses an opaque JSON-based knowledge graph that requires a separate background server. By combining the **Flat File Memory System** (Section 4) and the **Local Markdown Kanban** (Section 5), you get a **complete, superior replacement** that is fully terminal-native.

### The Two-File Local Brain Architecture

```
~/.ai_memory/
├── server_memory.md      ← 🧠 WHO you are (preferences, setup, decisions)
│
~/.ai_tasks/
├── master_plan.md        ← 📋 WHAT you're doing (tasks, projects, progress)

<each-git-repo>/.ai_context.md  ← 🏗️ WHERE you're working (repo-specific architecture)
```

### How the Three Files Work Together

| File | Purpose | When Qwen Reads It | When Qwen Writes to It |
|------|---------|---------------------|------------------------|
| `~/.ai_memory/server_memory.md` | **Identity & Preferences** — Who you are, what tools you use, your coding style, important decisions | **First action** in every new session | Whenever Qwen learns a new preference or decision |
| `~/.ai_tasks/master_plan.md` | **Action & Progress** — What you're working on, what's done, what's next | **Second action** in every new session (right after memory) | Every time a task is created, broken down, or completed |
| `<repo>/.ai_context.md` | **Context & Architecture** — Repo-specific details, schema, routes | When entering a Git repository | When Qwen discovers repo-specific architecture |

### The "Local Brain" Master Prompt (Combine Both)

Copy/paste this unified prompt to activate both systems simultaneously:

> **"I am using Desktop Commander MCP. I want you to build and maintain a complete 'Local Brain' using flat Markdown files.**
>
> **MEMORY SYSTEM (`~/.ai_memory/server_memory.md`):**
> - Create `~/.ai_memory/server_memory.md` with headers: `# User Preferences`, `# Current Projects`, `# Terminal/Shell Setup`, `# Important Decisions`
> - Read it first in every new session
> - Proactively update it when you learn something new about me
>
> **TASK SYSTEM (`~/.ai_tasks/master_plan.md`):**
> - Create `~/.ai_tasks/master_plan.md` with sections: `## 📥 Inbox`, `## 🚀 Active Projects`, `## ✅ Completed`
> - Read it second in every new session
> - Break down goals into checkboxes and auto-check them as you complete work
>
> **PROJECT CONTEXT (`<repo>/.ai_context.md`):**
> - If working in a Git repo, create/read `.ai_context.md` in the repo root for repo-specific notes
>
> **All files must be clean Markdown. Update proactively. Never ask permission to save."**

### Why This Is Better Than `@modelcontextprotocol/server-memory`

| Feature | Official Memory MCP | Local Brain (Flat Files) |
|---------|---------------------|--------------------------|
| **Transparency** | ❌ Opaque JSON knowledge graph | ✅ Plain Markdown you can `cat` anytime |
| **Manual Editing** | ❌ Must go through MCP tools | ✅ Edit with `nvim`, `nano`, `code`, or any editor |
| **Task Management** | ❌ Memory only — no tasks | ✅ Built-in Kanban with auto-checkoff |
| **Background Server** | ❌ Requires dedicated process | ✅ Zero background processes — just files |
| **Version Control** | ❌ No native history | ✅ `git init` and track all changes over time |
| **Offline** | ✅ Yes | ✅ Yes |
| **Cost** | ✅ Free | ✅ Free |
| **Terminal Aliases** | ❌ Not applicable | ✅ `pending`, `tasks`, `done` commands |
| **Multi-Project** | ⚠️ Single knowledge graph | ✅ Global memory + per-repo `.ai_context.md` |

> 💡 **The Philosophy:** The "Terminal is King" approach means your AI's brain is just **files you own**. You can read them, edit them, version-control them, back them up, or delete them — all with standard terminal tools. No API keys, no rate limits, no opaque servers.

---

## 🔀 Git & GitHub: No MCP Needed — Terminal is King

There are official MCPs for Git (`@modelcontextprotocol/server-git`) and GitHub (`@modelcontextprotocol/server-github`), but **you don't need either of them**. Desktop Commander MCP already gives Qwen full terminal access, which means **complete Git and GitHub control** through standard commands.

### Why Git MCP Is Redundant

| Feature | Official Git MCP | Terminal via Desktop Commander |
|---------|------------------|-------------------------------|
| `git status` | ✅ Via MCP tool | ✅ Via `start_process` |
| `git add`, `git commit`, `git push` | ✅ Via MCP tool | ✅ Via `start_process` |
| `git log`, `git diff`, `git blame` | ✅ Via MCP tool | ✅ Via `start_process` |
| `git rebase`, `git cherry-pick`, `git stash` | ⚠️ Limited or missing | ✅ Full control |
| `git reflog`, `git bisect` | ❌ Not available | ✅ Full control |
| Complex git operations (worktrees, submodules) | ❌ Not available | ✅ Full control |
| **Any** git command ever created | ❌ Only what's implemented | ✅ **All of them** |

### Why GitHub MCP Is Redundant (Use `gh` CLI Instead)

Install the **GitHub CLI** (`gh`) — it gives you everything the GitHub MCP offers and more, all from the terminal:

```powershell
# Install GitHub CLI (one-time setup)
winget install GitHub.cli
```

Once installed, Qwen can do **everything** through Desktop Commander:

| GitHub Action | Terminal Command via Desktop Commander |
|---------------|---------------------------------------|
| Create a repo | `gh repo create my-project --public` |
| Clone a repo | `gh repo clone username/repo-name` |
| Create a PR | `gh pr create --title "My PR" --body "Description"` |
| List PRs | `gh pr list` |
| Review a PR | `gh pr view 42` |
| Merge a PR | `gh pr merge 42 --merge` |
| Create an issue | `gh issue create --title "Bug" --body "Details"` |
| List issues | `gh issue list` |
| Close an issue | `gh issue close 15` |
| View Actions runs | `gh run list` |
| Create a release | `gh release create v1.0.0` |
| Fork a repo | `gh repo fork owner/repo` |

### The "Terminal is King" Advantage

| Advantage | Details |
|-----------|---------|
| **No Extra MCP Server** | Git and `gh` are already installed — zero background processes |
| **Full Power** | Access to **every** Git command and `gh` subcommand, not just what an MCP developer chose to expose |
| **Piping & Chaining** | Qwen can chain commands: `git log --oneline -10 \| grep "fix"`, `gh pr list \| wc -l` |
| **Scripting** | Qwen can write shell scripts that combine Git, file operations, and builds in one workflow |
| **No API Tokens** | `gh` uses your existing auth — no separate token management for MCP |
| **Works Offline** | Git commands work without internet (unlike GitHub MCP which needs API calls) |

### Example: Full Workflow Without Any Git/GitHub MCP

Just tell Qwen:

> *"Create a new branch called `feature/auth`, make the changes to add JWT authentication, commit with a descriptive message, push it, and open a PR."*

Qwen will execute this entirely through Desktop Commander:

```bash
git checkout -b feature/auth
# ... (writes code using write_file / edit_block)
git add -A
git commit -m "feat: add JWT authentication with refresh tokens"
git push origin feature/auth
gh pr create --title "feat: JWT Authentication" --body "Adds JWT auth with refresh token support"
```

> 💡 **The Philosophy:** Git and GitHub were **born in the terminal**. Wrapping them in an MCP adds a layer of abstraction that actually **removes** capabilities. When you have Desktop Commander, you already have the most powerful Git/GitHub "MCP" possible — it's called **your shell**.

---

## 📦 Quick Setup: Repomix MCP (Codebase Packing for AI Analysis)

Repomix is a powerful MCP that **packages your entire codebase** into a single consolidated file (XML, Markdown, JSON, or Plain text) optimized for AI analysis. It auto-skips `node_modules`, `.git`, and build artifacts. Essential for feeding large projects into LLM context windows.

### 🛠️ Tools Available (9 tools)

| Tool | Description |
|------|-------------|
| `pack_codebase` | Package a local directory into a consolidated file for AI analysis |
| `pack_remote_repository` | Fetch, clone, and package a GitHub repository |
| `generate_skill` | Generate a Claude Agent Skill from a local code directory |
| `attach_packed_output` | Attach an existing Repomix packed output file for AI analysis |
| `read_repomix_output` | Read contents of a Repomix output file (supports line ranges) |
| `grep_repomix_output` | Search for patterns in a Repomix output using grep-like RegExp |
| `file_system_read_file` | Read a file from the local file system (with security validation) |
| `file_system_read_directory` | List directory contents with `[FILE]`/`[DIR]` indicators |

### Step 1: Start the MCP Server (Terminal)

```powershell
uvx mcp-proxy --port=8932 -- npx -y repomix --mcp
```

### Step 2: Configure Qwen Desktop App

| Field | Value |
|-------|-------|
| **Type** | `SSE (server sent event)` |
| **URL** | `http://127.0.0.1:8932/sse` |

### Step 3: You're Ready! ✅

Both the terminal and Qwen Desktop must be running **simultaneously**.

---

### Using Repomix on Local Projects (Your Primary Use Case)

Repomix works on **any local folder path** — no need to push to GitHub first. This is the main way to use it.

**Example prompt:**

> "Please package the local directory `C:\Users\RAJEEV KUMAR\student-ecosystem` for AI analysis using Repomix."

Under the hood, this uses the `pack_codebase` tool with a plain local path. It auto-skips `node_modules`, `.git`, and build artifacts.

### Using Repomix on a GitHub Repo (Optional)

If you ever want to analyze someone else's public repo (not your own local one), Repomix has a second tool for that:

**Example prompt:**

> "Please fetch and package the GitHub repository `owner/repo-name` for AI analysis using Repomix."

This uses `pack_remote_repository` — it clones the remote repo temporarily and packs it the same way. You don't need to clone it yourself first.

---

### 🚀 Practical Tips

#### Narrow What Gets Packed

Given how deep a project like `student-ecosystem` might get, you can narrow what gets packed instead of pulling the whole thing every time:

> "Package my project at `C:\Users\RAJEEV KUMAR\student-ecosystem`, but **only include Python and Markdown files**."

This uses the `includePatterns` parameter (e.g., `"**/*.py,**/*.md"`) to focus the output and save tokens.

#### Search Inside Packed Output

Once packed, you can search the output without re-reading the whole thing:

> "Search the packed output of my project for any references to `database` or `SQL`."

This uses `grep_repomix_output` with RegExp patterns for efficient searching.

#### Read Specific Sections

For large packed outputs, read only what you need:

> "Read lines 100-200 of the Repomix output from my project."

This uses `read_repomix_output` with `startLine` and `endLine` parameters.

---

### Why Repomix is Essential

| Feature | Benefit |
|---------|---------|
| **Auto-skip noise** | Ignores `node_modules`, `.git`, `dist/`, `build/` automatically |
| **Multiple formats** | XML (structured), Markdown (human-readable), JSON (machine-readable), Plain text |
| **GitHub support** | Analyze any public repo without cloning it yourself |
| **Grep capability** | Search inside packed output without re-reading everything |
| **Line-range reads** | Read only specific sections of large packed outputs |
| **Tree-sitter compression** | Optional compression that reduces token usage by ~70% |
| **Skill generation** | Generate reusable AI skills from any codebase |

> 💡 **Pro Tip:** Repomix is the perfect companion to Desktop Commander. Use Repomix to **understand** a codebase, then use Desktop Commander to **modify** it.

---

## 🔍 Quick Setup: Tavily MCP (Web Search & Research)

Tavily is a search API built specifically for AI agents. It provides web search, content extraction, crawling, site mapping, and deep research capabilities.

> ⚠️ **Important Note:** Qwen 3.7 Max already has **built-in web search, fetch, and crawl tools** — so you may not need Tavily at all. However, Tavily offers specialized AI-optimized search features (like deep research and site mapping) that can complement Qwen's native capabilities. Keep it as a backup or for advanced research tasks.

### 🛠️ Tools Available

| Tool | Description |
|------|-------------|
| `tavily_search` | Search the web with AI-optimized results |
| `tavily_extract` | Extract clean content from URLs |
| `tavily_crawl` | Crawl entire websites |
| `tavily_map` | Map a website's URL structure |
| `tavily_research` | Deep multi-source research on any topic |

### Step 1: Get Your API Key

1. Go to [https://tavily.com](https://tavily.com)
2. Sign up for a free account
3. You get **1,000 free credits** per month
4. Copy your API key from the dashboard

> 💡 **Tip:** There's a direct link on the Tavily homepage to generate your MCP URL with the API key already embedded.

### Step 2: Configure Qwen Desktop App

Open Qwen Desktop → Settings → MCP Servers → Add Server, and enter:

| Field | Value |
|-------|-------|
| **Type** | StreamableHTTP |
| **URL** | `https://mcp.tavily.com/mcp/?tavilyApiKey=YOUR_API_KEY_HERE` |

> **That's it!** No terminal command needed. Tavily is a cloud-hosted MCP — just paste your URL with the API key and you're connected.

### Step 3 (Optional): Run Locally via Terminal

If you prefer to run Tavily through your terminal (for more control via Desktop Commander), you can:

```powershell
# Set your API key as an environment variable
$env:TAVILY_API_KEY="your-api-key-here"

# Run via npx (if a local Tavily MCP server package is available)
npx -y tavily-mcp
```

Then configure Qwen Desktop with the local endpoint instead.

### When to Use Tavily vs Qwen's Built-in Search

| Scenario | Use This |
|----------|----------|
| Quick factual lookups | ✅ Qwen built-in search |
| Fetching a specific webpage | ✅ Qwen built-in fetch |
| Deep multi-source research | ✅ Tavily `tavily_research` |
| Mapping an entire website's structure | ✅ Tavily `tavily_map` |
| Crawling a site with depth controls | ✅ Tavily `tavily_crawl` |
| AI-optimized search snippets | ✅ Tavily `tavily_search` |
| Real-time news & current events | ✅ Either (both work well) |

> 💡 **Pro Tip:** Use Tavily's `tavily_research` tool when you need comprehensive, multi-source answers on complex topics — it aggregates information from multiple pages and synthesizes a detailed response, going deeper than a single web search.

---

## 📚 Quick Setup: Context7 MCP (Library Documentation)

Context7 is a documentation lookup MCP that lets you query up-to-date, version-specific documentation for any programming library or framework. Perfect for ensuring your code uses the **latest APIs and best practices**.

### 🛠️ Tools Available

| Tool | Purpose |
|------|---------|
| `resolve-library-id` | Convert a library name (e.g., "Next.js") into a Context7-compatible ID |
| `query-docs` | Fetch current documentation and code examples for a specific library |

### Step 1: Get API Key

1. Go to the [Context7 Dashboard](https://context7.com/dashboard)
2. Sign up / Log in
3. Generate an API key (starts with `ctx7sk-...`)
4. Copy the key

### Step 2: Start the MCP Server (Terminal)

Open a terminal and run:

```powershell
uvx mcp-proxy --port=8933 -- npx -y @upstash/context7-mcp --api-key ctx7sk-YOUR_API_KEY_HERE
```

**What this does:**
- `uvx mcp-proxy --port=8933` → Creates an SSE proxy on port 8933
- `npx -y @upstash/context7-mcp` → Runs the official Context7 MCP server
- `--api-key ctx7sk-...` → Authenticates with your Context7 account

### Step 3: Configure Qwen Desktop App

In Qwen Desktop, add this MCP configuration:

| Field | Value |
|-------|-------|
| **Type** | SSE (Server Sent Event) |
| **URL** | `http://127.0.0.1:8933/sse` |

### Step 4: You're Ready! ✅

Both the terminal process and Qwen Desktop must be running simultaneously.

### When to Use Context7

| Scenario | Use Context7? | Why? |
|----------|---------------|------|
| **End of project: refactoring check** | ✅ **YES** | Verify all library usage is up-to-date with latest editions |
| **Starting a new project** | ✅ YES | Get current best practices and API signatures |
| **Debugging deprecated warnings** | ✅ YES | Find the modern replacement for deprecated functions |
| **Mid-project: quick syntax check** | ⚠️ Optional | Qwen's training data is usually sufficient for common patterns |
| **Using bleeding-edge libraries** | ✅ YES | Get docs for libraries released after Qwen's knowledge cutoff |
| **Standard boilerplate code** | ❌ No | Qwen already knows common patterns (React hooks, Express routes, etc.) |

### 💡 Pro Tip: The "Pre-Flight Refactor" Workflow

At the **end of any project**, run this master prompt to ensure your code is modern and up-to-date:

> "Use Context7 to check every major library in this project. For each library:
> 1. Resolve the library ID
> 2. Query the docs for any deprecated APIs or new best practices
> 3. Scan my codebase for usage of deprecated patterns
> 4. Suggest refactors to align with the latest edition
>
> Start with the most critical dependencies first."

### Example: Checking Next.js 15 Patterns

```
1. resolve-library-id(query="Next.js 15 app router", libraryName="Next.js")
   → Returns: /vercel/next.js/v15.0.0

2. query-docs(libraryId="/vercel/next.js/v15.0.0", query="server actions best practices")
   → Returns: Current docs with code examples

3. Compare with your codebase → Refactor as needed
```

### Why Context7 Complements Qwen 3.7 Max

| Qwen's Built-in Knowledge | Context7 Adds |
|---------------------------|---------------|
| Training data up to cutoff | **Real-time** library docs |
| General patterns & APIs | **Version-specific** changes |
| Common best practices | **Latest** best practices (may have changed) |
| Broad coverage | **Deep** coverage per library |

> 💡 **Pro Tip:** Context7 is your "freshness layer." Use it as a **final quality gate** before shipping — Qwen writes the code, Context7 verifies it's using the latest patterns.

---

## 📄 Pro Tip: llms.txt vs llms-full.txt — Smart Documentation Fetching

Many modern libraries now expose an `llms.txt` file at their documentation root (e.g., `https://docs.framework.dev/llms.txt`). This is a new standard designed specifically for LLM consumption. But there is a **critical trap** you must avoid.

### The Two Files Explained

| File | What It Is | Size | Risk |
|------|-----------|------|------|
| **`llms.txt`** | An **index** or summary — table of contents with brief descriptions and links to specific pages | Small (few KB) | ✅ Safe to fetch |
| **`llms-full.txt`** | The **entire documentation** concatenated into one massive text file | Huge (hundreds of KB to MB) | ⚠️ **Context window bomb** |

### ⚠️ The Trap: `llms-full.txt` Will Destroy Your Context Window

If you tell Tavily to extract the `llms-full.txt` for a massive framework like **Next.js**, **React**, or **LangChain**, that file can be **hundreds of thousands of tokens long** — sometimes **megabytes** of pure text.

**What happens:**
- If it makes it into Qwen 3.7 Max, it will **eat your entire context window** in one prompt
- This causes the exact **"Lost in the Middle" hallucination problem** — Qwen forgets earlier instructions
- Your state machine breaks, your task list gets corrupted, and Qwen starts making things up

### ✅ The Fix: Index-First Strategy

**Always tell Qwen to read the `llms.txt` (the index) first.** Let Qwen find the exact URL for the specific feature you are building, and *then* tell Tavily to extract just that specific page.

**The Master Prompt:**

> "I need documentation on Next.js Server Actions. 
> 1. First, fetch the `llms.txt` index from the docs site
> 2. Find the specific page URL for Server Actions
> 3. Then extract ONLY that specific page — not `llms-full.txt`"

### 🧠 Qwen 3.7 Max Is Already Smart Enough

In most cases, you **don't even need** `llms.txt` fetching at all. Qwen 3.7 Max is intelligent enough to know where to look for the latest information — **if you tell it what to look for.**

| Approach | When to Use |
|----------|-------------|
| **"Check the latest Next.js 15 docs for Server Actions"** | Qwen uses built-in web search to find the right page |
| **"Read the llms.txt index first, then extract the auth page"** | When you need Tavily for precise extraction |
| **"Use Context7 to query Next.js 15 docs"** | When you need version-specific, structured answers |

### 📊 When to Use Each Documentation Strategy

| Scenario | Best Approach |
|----------|---------------|
| Quick question about a popular library | **Qwen's built-in web search** — just ask naturally |
| Version-specific API changes | **Context7 MCP** — structured, version-pinned docs |
| Obscure or brand-new library | **Tavily** — search + extract from `llms.txt` index |
| Deep research across multiple sources | **Tavily `tavily_research`** — multi-source analysis |
| Verify code uses latest patterns (end of project) | **Context7** — pre-flight refactor check |
| Fetch one specific doc page precisely | **Tavily `tavily_extract`** — but index-first, never `llms-full.txt` |

> 💡 **The Golden Rule:** Never fetch `llms-full.txt` directly. Always go through the `llms.txt` index first, then extract only what you need. And remember — Qwen 3.7 Max's built-in web search handles 90% of documentation lookups without any MCP at all.

---

## 🗄️ Databases: No MCP Needed — Terminal is King

Postgres, SQLite, Supabase, MySQL, MongoDB — **any database** can be fully controlled through the terminal via Desktop Commander. You do **NOT** need a dedicated Database MCP.

### Why Database MCPs Are Redundant

Every database already has a CLI. Desktop Commander can run any CLI command directly:

| Database | CLI Tool | Example Command |
|----------|----------|-----------------|
| **PostgreSQL** | `psql` | `psql -U username -d mydb -c "SELECT * FROM users;"` |
| **SQLite** | `sqlite3` | `sqlite3 mydb.sqlite ".tables"` |
| **MySQL** | `mysql` | `mysql -u root -p -e "SHOW DATABASES;"` |
| **MongoDB** | `mongosh` | `mongosh --eval "db.users.find()"` |
| **Supabase** | `supabase` CLI | `supabase db pull` / `supabase db push` |
| **Redis** | `redis-cli` | `redis-cli KEYS "*"` |

### What You Can Do (Full Control)

- **Query data:** Run any SQL/NoSQL query directly
- **Schema management:** Create/alter/drop tables, run migrations
- **Backup & Restore:** `pg_dump`, `pg_restore`, `sqlite3 .dump`
- **Performance tuning:** `EXPLAIN ANALYZE`, index management
- **Connection management:** Test connections, check active sessions
- **Supabase specific:** `supabase db diff`, `supabase functions deploy`, `supabase edge-functions`

### Example Workflow

> **You:** "Check my Postgres database for the top 10 users by activity this week."
> **Qwen:** Uses Desktop Commander to run `psql -U myuser -d mydb -c "SELECT username, login_count FROM users WHERE last_login > NOW() - INTERVAL '7 days' ORDER BY login_count DESC LIMIT 10;"`

> **You:** "Run all pending migrations on my SQLite database."
> **Qwen:** Uses Desktop Commander to execute your migration scripts sequentially via `sqlite3`.

### The "Terminal is King" Advantage for Databases

| Benefit | Explanation |
|---------|-------------|
| **No extra MCP server** | Just use the CLI you already have installed |
| **Full SQL power** | No limitations — CTEs, window functions, subqueries all work |
| **Scripting** | Chain queries with shell scripting for complex workflows |
| **Backup automation** | Schedule dumps, compress, and move to cloud storage |
| **Multi-database** | Same approach works for ANY database with a CLI |

> 💡 **Pro Tip:** Combine this with the **Windows Task Scheduler** section in [mcp_tools_part2.md](./mcp_tools_part2.md) to create automated database reports that run on a schedule!

---

> 📖 **For advanced terminal automation (Zapier, Task Scheduler, AutoHotkey, n8n, WhatsApp), see [mcp_tools_part2.md](./mcp_tools_part2.md)**

## UVX Notes

<!-- Add your UVX-specific MCP notes here -->

---

## NPX Notes

<!-- Add your NPX-specific MCP notes here -->

---

## Qwen 3.7 Max Specifics

<!-- Add Qwen 3.7 Max specific MCP notes here -->

---

## Tips & Tricks

<!-- Add general tips and tricks here -->

---

## Known Bugs & Issues

### Bug 1: Chained MCP Permission Bypass & Misleading Error

- **Severity:** Critical
- **Reproducibility:** 100% (symmetrical, across transport types SSE & STDIO)
- **Status:** Open

**Description:**
When a prompt instructs the LLM to use **two different MCPs** that require local system/storage permissions in a single sequence, the permission-gating logic breaks.

**What Happens:**
1. The first MCP correctly prompts for permission and works after approval.
2. The second MCP **bypasses the permission prompt entirely**.
3. It fails silently and throws a misleading error: `"Server configuration not found: [MCP_Name]"`

**Root Cause:**
The tool-calling loop drops the permission gate after the first tool. The error is a **red herring** masking a missing permission prompt — the servers are running fine.

**Steps to Reproduce:**
1. Open a fresh chat in Qwen Desktop.
2. Prompt the LLM to use Sequential Thinking to plan a task, then immediately use Desktop Commander to execute it.
3. When the UI prompts for permission for the first MCP, click "Allow".
4. Observe the execution of the second MCP — no prompt appears, it fails with the misleading error.

---

### Bug 2: Permission UI Stuck State (Missing Refresh Mechanism)

- **Severity:** High
- **Reproducibility:** Intermittent (tends to recur after 2-3 prompts in a session)
- **Status:** Open

**Description:**
Occasionally, when an MCP tool is called, the permission prompt **fails to render entirely**. The tool call enters a permanently "pending" or "stuck" state.

**What Happens:**
- The UI remains permanently stuck on the tool call block.
- There is **no native way** to refresh the chat window or retry the tool call in the Desktop App.

**Current Workaround:**
Navigate away to a **completely different chat**, then click back into the original chat. This forces the UI to re-render the pending state, which finally triggers the hidden permission prompt.

> ⚠️ **Note:** The Desktop App lacks a "Refresh" or "Retry" button (unlike the web browser version).

---

### MCP Configurations Used for Bug Testing

#### MCP 1: Commander Desktop (SSE Transport)
- **Type:** SSE (Server Sent Event)
- **URL:** `http://127.0.0.1:8080/sse`
- **Startup Command:**
  ```powershell
  uvx mcp-proxy --port=8080 -- npx -y @wonderwhy-er/desktop-commander
  ```
- **Tools Available:** 23 tools (`get_config`, `list_directory`, `start_process`, etc.)

#### MCP 2: Sequential-Thinking (STDIO Transport)
- **Type:** STDIO (Standard Input/Output)
- **Command:** `npx`
- **Parameters:** `-y @modelcontextprotocol/server-sequential-thinking`
- **Tools Available:** `sequentialthinking`

---

## Feature Requests & UX Recommendations

To make the Qwen Desktop App a robust environment for MCP workflows, the following improvements are highly recommended:

| # | Request | Details |
|---|---------|---------|
| 1 | **Fix Multi-Tool Permission Queue** | The tool-calling loop needs to independently check and queue permission prompts for *every* tool in a chained sequence, rather than dropping the gate after the first tool. |
| 2 | **Correct Error Messaging** | If a tool fails due to a missing/denied permission, the error should say `"Error: Permission denied or pending for [MCP_Name]"` instead of `"Server configuration not found"`. |
| 3 | **Add Retry / Refresh Button** | If an MCP tool call hangs, times out, or the permission UI fails to render, the user needs a manual override button on the message bubble to cancel or force-refresh without switching chats. |
| 4 | **Remember Permission Choices** | Ask for permission **once per conversation** (or offer a "Remember my choice" option) instead of prompting repeatedly after every prompt. The current behavior is annoying and disrupts workflow. |

---

## Environment Details (Testing Machine)

- **Application:** Qwen Desktop for Windows (`fev=0.2.72`)
- **Device Name:** DESKTOP-755KO18
- **OS:** Windows 64-bit (x64-based processor)
- **Processor:** 11th Gen Intel(R) Core(TM) i5-1155G7 @ 2.50GHz
- **RAM:** 8.00 GB (7.78 GB usable)
- **Device ID:** F4516F56-887F-406A-9013-A3E00C5DAAC4

---

## Troubleshooting

<!-- Add troubleshooting notes here -->

---

*Standing by for your content additions.*
