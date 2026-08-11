# AgentRouter Guide: Use Claude & GPT Models with Free Developer Credits

A practical, beginner-friendly guide to getting started with **AgentRouter** and connecting supported AI coding tools such as **Claude Code, Codex, Cline, Roo Code, Kilo Code, and other compatible agents**.

> **New to AgentRouter?** You can start with available developer credits and test the setup before deciding whether it fits your workflow.

## 🚀 Start Here

### Create your AgentRouter account

👉 **[Register with AgentRouter and get started](https://agentrouter.org/register?aff=m1KY)**

This is my referral link. If you register or use AgentRouter through it, I may receive a referral benefit.

---

## What is AgentRouter?

AgentRouter is a third-party AI model routing platform.

Instead of configuring every AI provider separately, you can use AgentRouter as a routing layer between supported AI tools and available Claude/GPT-family models.

This can be useful for:

- AI coding
- Debugging
- Code review
- Research
- Documentation
- Automation
- Agent workflows
- Testing different AI models

> **Important:** AgentRouter does **not** give you a ChatGPT Plus or Claude Pro web subscription. It provides model access through supported tools and API-compatible workflows.

---

# Step-by-Step Setup

## 1. Create an AgentRouter Account

Open:

👉 **[https://agentrouter.org/register?aff=m1KY](https://agentrouter.org/register?aff=m1KY)**

Create your account and sign in to the AgentRouter dashboard.

---

## 2. Create Your API Key

Inside your AgentRouter account:

1. Open the API key section.
2. Generate a new API key.
3. Copy it somewhere secure.

### ⚠️ Never publish your API key

Do not:

- Paste it into a public GitHub repository
- Share it in screenshots
- Commit it directly inside source code
- Post it in Discord, Facebook, Reddit, etc.

Use environment variables or another secure secrets-management method whenever possible.

---

## 3. Choose Your AI Tool

Depending on current AgentRouter support, you may be able to connect tools such as:

- Claude Code
- OpenAI Codex
- Cline
- Roo Code
- Kilo Code
- OpenCode
- Other compatible AI coding agents

Choose the tool you actually want to use rather than installing several at once.

---

## 4. Configure AgentRouter

Most integrations require three important values:

```text
API Key
Base URL
Model ID

The exact configuration depends on the client you are using.

Follow the current AgentRouter integration instructions for your selected tool instead of assuming every OpenAI-compatible or Anthropic-compatible client uses identical settings.

---

## 5. Run a Basic Connection Test

Before giving the AI access to an important project, test the connection with something simple:

```text
Reply with exactly: AGENTROUTER_OK
```

If the expected response comes back, your connection is working.

---

## 6. Run a Safe Agent Test

Next, try a read-only task:

```text
Inspect this project and explain its folder structure.

Do not modify, delete, rename, or create any files.
```

This lets you verify:

- Model access
- Agent behavior
- Tool permissions
- Response quality
- Routing stability

before allowing actual changes.

---

# A Better Way to Evaluate It

Don't judge an AI model from a single prompt.

Give multiple models the **same bounded task** and compare:

| Test | What to Check |
|---|---|
| Code analysis | Accuracy and understanding |
| Debugging | Root-cause detection |
| Refactoring | Code quality |
| Research | Evidence quality |
| Agent execution | Tool-use reliability |
| Long tasks | Context retention |
| Usage | Credit consumption |

This gives you a much better idea of which model actually works best for your workflow.

---

# About Free Credits

AgentRouter provides developer credits that can be used to test the platform.

However:

- Do not assume usage is permanently unlimited.
- Available models may change.
- Credit rules may change.
- Different models may consume credits differently.

Always check your AgentRouter dashboard for your current:

- Credit balance
- Available models
- Usage
- Limits
- Current platform rules

---

# Security Recommendations

A model router becomes part of your AI infrastructure, so treat it accordingly.

For initial testing:

1. Use a non-sensitive test project.
2. Keep API keys private.
3. Avoid production credentials.
4. Restrict agent permissions where possible.
5. Review generated code before execution.
6. Keep backups before allowing file modifications.
7. Monitor model and credit usage.

For autonomous coding agents, start with **read-only analysis** before enabling write or terminal permissions.

---

# Example Workflow

A sensible testing sequence looks like this:

```text
Create AgentRouter account
        ↓
Generate API key
        ↓
Choose one AI client
        ↓
Configure AgentRouter
        ↓
Run connection test
        ↓
Run read-only repository analysis
        ↓
Test a real bounded task
        ↓
Review output
        ↓
Compare models
        ↓
Decide whether to keep using it
```

---

# Who Is This Useful For?

AgentRouter may be worth testing if you are:

- A developer
- An AI automation builder
- A Claude Code user
- A Codex user
- An AI agent enthusiast
- Testing multiple LLMs
- Building controlled AI workflows
- Comparing models for real development work

---

# Try AgentRouter

If you want to test the setup yourself:

### 👉 [Create an AgentRouter Account](https://agentrouter.org/register?aff=m1KY)

Start small.

Connect **one client**, run **one controlled task**, monitor your usage, and evaluate the results yourself.

---

## Referral Disclosure

The AgentRouter registration link used in this guide is my referral link:

**https://agentrouter.org/register?aff=m1KY**

I may receive a referral benefit if someone registers or uses the service through this link.

This guide is intended to help users understand and test the platform rather than imply unlimited or guaranteed access to any specific model.

---

## Disclaimer

AgentRouter is a third-party service.

Model availability, free credits, pricing, limits, integrations, and platform features may change over time. Always verify current information inside AgentRouter before making decisions based on this guide.
