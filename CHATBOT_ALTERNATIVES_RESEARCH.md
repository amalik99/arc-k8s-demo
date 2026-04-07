# Open-Source Chatbot Frameworks Research

## Commercial-Friendly Alternatives with Agents, Chat, MCP & More

> Research Date: April 2026
> Criteria: Permissive license (MIT/Apache 2.0), commercial closed-source use allowed, supports agents + chat + MCP + multi-model

---

## Quick Comparison Matrix

| Framework | License | Stars | Chat | Agents | MCP | RAG | Multi-Model | Self-Host | Web UI | Commercial OK |
|-----------|---------|-------|------|--------|-----|-----|-------------|-----------|--------|---------------|
| **LibreChat** | MIT | 34k+ | Yes | Yes | Yes | Yes | Yes | Yes | Yes | **Fully** |
| **AnythingLLM** | MIT | 54k+ | Yes | Yes | Yes | Yes | Yes | Yes | Yes | **Fully** |
| **LobeChat** | Apache 2.0* | 60k+ | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial* |
| **better-chatbot** | MIT | 4k+ | Yes | Yes | Yes | No | Yes | Yes | Yes | **Fully** |
| **Flowise** | Apache 2.0 | 35k+ | Yes | Yes | Yes | Yes | Yes | Yes | Yes | **Fully** |
| **Chainlit** | Apache 2.0 | 8k+ | Yes | Yes | Yes | Yes | Yes | Yes | Yes | **Fully** |
| **Jan** | Apache 2.0 | 28k+ | Yes | No | No | No | Yes | Yes | Desktop | **Fully** |
| **Open WebUI** | Custom* | 127k+ | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial* |
| **Dify** | Apache 2.0* | 90k+ | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Partial* |
| **Langflow** | MIT | 55k+ | Yes | Yes | Yes | Yes | Yes | Yes | Yes | **Fully** |

*\* = Has additional restrictions, see details below*

---

## TIER 1: FULLY PERMISSIVE (Best for Commercial Closed-Source Use)

These frameworks have pure MIT or Apache 2.0 licenses with NO additional restrictions.

---

### 1. LibreChat
- **GitHub**: https://github.com/danny-avila/LibreChat
- **License**: MIT (fully permissive)
- **Stars**: 34,000+
- **Language/Stack**: Node.js, React, MongoDB

#### Key Features
- Full MCP support (stdio, streamable HTTP, SSE transport)
- AI Agents with tool use and function calling
- Multi-provider: OpenAI, Anthropic, Google, AWS, Azure, Mistral, Ollama, OpenRouter, Vertex AI, Groq
- Code Interpreter, DALL-E-3, Artifacts
- Secure multi-user authentication (OAuth, LDAP, etc.)
- Conversation search, presets, message bookmarks
- OpenAPI Actions and custom functions
- Streaming responses
- Plugin system

#### Commercial Use
**Fully allowed.** MIT license permits use in commercial, closed-source products without restrictions or attribution requirements in the product itself.

#### Why Choose LibreChat
Best all-rounder for teams needing a ChatGPT-like interface with enterprise auth, MCP, and agents. Most complete feature set with a truly permissive license.

---

### 2. AnythingLLM
- **GitHub**: https://github.com/Mintplex-Labs/anything-llm
- **License**: MIT (fully permissive)
- **Stars**: 54,000+
- **Language/Stack**: Node.js, React

#### Key Features
- Full MCP compatibility (stdio, SSE, Streamable HTTP)
- Built-in AI Agents with no-code agent builder
- Agent Flows (visual workflow builder)
- RAG with built-in vector database
- Multi-model support (any LLM provider)
- Desktop app + Docker deployment
- Document processing (PDF, Word, etc.)
- Workspace-based organization
- Embeddable chat widget

#### Commercial Use
**Fully allowed.** MIT license, no branding restrictions.

#### Why Choose AnythingLLM
Best for teams wanting an all-in-one solution with RAG, agents, MCP, and a no-code builder. Desktop app makes it easy to get started locally.

---

### 3. better-chatbot
- **GitHub**: https://github.com/cgoinglove/better-chatbot
- **License**: MIT (fully permissive)
- **Stars**: 4,000+
- **Language/Stack**: Next.js, Vercel AI SDK, TypeScript

#### Key Features
- Full MCP protocol support with tool integration
- Custom Agents with specific system prompts and tools
- Visual Workflows (connect LLM nodes + Tool nodes)
- Multi-AI: OpenAI, Anthropic, Google, xAI, Ollama
- Web search, JS/Python code execution
- Data visualization, image generation
- Artifact generation
- Team collaboration (share agents and workflows)
- Realtime voice chat with MCP tool integration
- Publish workflows as reusable tools

#### Commercial Use
**Fully allowed.** MIT license with no restrictions.

#### Why Choose better-chatbot
Best for teams wanting visual workflows + MCP + agents in a modern Next.js stack. Strong collaboration features. Newer project but feature-rich.

---

### 4. Flowise
- **GitHub**: https://github.com/FlowiseAI/Flowise
- **License**: Apache 2.0 (fully permissive)
- **Stars**: 35,000+
- **Language/Stack**: Node.js, React

#### Key Features
- Visual drag-and-drop AI workflow builder
- MCP support
- AI Agents (ReAct, OpenAI Functions, etc.)
- RAG pipelines
- LangChain and LlamaIndex integration
- Multi-model support
- API endpoints for every flow
- Embedded chat widget
- Marketplace for shared flows

#### Commercial Use
**Fully allowed.** Apache 2.0, no additional restrictions.

#### Why Choose Flowise
Best for visual/no-code AI workflow building. Great for rapid prototyping agent pipelines.

---

### 5. Langflow
- **GitHub**: https://github.com/langflow-ai/langflow
- **License**: MIT (fully permissive)
- **Stars**: 55,000+
- **Language/Stack**: Python, React

#### Key Features
- Visual flow builder for AI applications
- MCP support
- Agent capabilities
- RAG pipelines
- Multi-model support
- Python-based (easy to extend)
- API-first design
- Component marketplace
- Maintained by DataStax (now IBM)

#### Commercial Use
**Fully allowed.** MIT license.

#### Why Choose Langflow
Best for Python-centric teams wanting a visual builder with strong enterprise backing.

---

### 6. Chainlit
- **GitHub**: https://github.com/Chainlit/chainlit
- **License**: Apache 2.0 (fully permissive)
- **Stars**: 8,000+
- **Language/Stack**: Python

#### Key Features
- Build conversational AI interfaces quickly
- MCP support
- Agent integration (LangChain, LlamaIndex, etc.)
- Streaming support
- Multi-step reasoning visualization
- File upload and processing
- Human-in-the-loop
- Authentication support
- Embeddable widget

#### Commercial Use
**Fully allowed.** Apache 2.0.

#### Why Choose Chainlit
Best for Python developers building custom conversational AI. Lightweight and fast to prototype.

---

### 7. Jan
- **GitHub**: https://github.com/janhq/jan
- **License**: Apache 2.0 (fully permissive)
- **Stars**: 28,000+
- **Language/Stack**: TypeScript, Electron

#### Key Features
- 100% offline/local operation
- Desktop app (Windows, Mac, Linux)
- Multi-model support (GGUF models, OpenAI API)
- Privacy-first architecture
- Extensions system
- OpenAI-compatible API server

#### Commercial Use
**Fully allowed.** Apache 2.0.

#### Limitations
- No MCP support currently
- No built-in agent framework
- Desktop-only (no web UI for multi-user)

#### Why Choose Jan
Best for privacy-focused local LLM usage. Not ideal if you need MCP/agents.

---

## TIER 2: MOSTLY PERMISSIVE (Some Restrictions)

These have open-source bases but with additional conditions for certain use cases.

---

### 8. LobeChat
- **GitHub**: https://github.com/lobehub/lobe-chat
- **License**: Apache 2.0 with additional terms
- **Stars**: 60,000+
- **Language/Stack**: Next.js, TypeScript

#### Key Features
- 10,000+ MCP skills/tools
- Agent Groups (multi-agent collaboration)
- Multi-provider (OpenAI, Anthropic, Google, Ollama, etc.)
- Plugin ecosystem
- Voice (TTS/STT)
- Vision support
- Beautiful, polished UI
- Mobile-friendly

#### Commercial Restrictions
- Can use commercially as-is (frontend + backend)
- **Need commercial license if building/distributing a derivative work**
- Contact: hello@lobehub.com

---

### 9. Open WebUI
- **GitHub**: https://github.com/open-webui/open-webui
- **License**: Custom "Open WebUI License" (changed from BSD-3 in April 2025)
- **Stars**: 127,000+
- **Language/Stack**: Python (FastAPI), Svelte

#### Key Features
- Native MCP support (v0.6.31+)
- RAG with document processing
- Multi-model (Ollama, OpenAI, etc.)
- Plugin system
- Voice input
- Collaborative features

#### Commercial Restrictions
- **Cannot remove branding for deployments with 50+ users** without enterprise license
- Under 50 users: fully rebranding allowed
- Not an OSI-approved license

---

### 10. Dify
- **GitHub**: https://github.com/langgenius/dify
- **License**: Apache 2.0 with additional conditions
- **Stars**: 90,000+
- **Language/Stack**: Python, React

#### Key Features
- Agentic workflow builder
- MCP support
- RAG pipeline
- Multi-model
- Visual prompt IDE
- Observability/monitoring
- API-first

#### Commercial Restrictions
- Single-tenant commercial use: **Allowed**
- **Multi-tenant SaaS: Requires commercial license**
- Must keep branding on frontend
- Contact: business@dify.ai

---

## TOP RECOMMENDATIONS

### For Maximum Commercial Freedom (No Strings Attached)

| Priority | Framework | Why |
|----------|-----------|-----|
| **#1** | **LibreChat** | MIT, most complete (agents + MCP + chat + multi-model + enterprise auth) |
| **#2** | **AnythingLLM** | MIT, all-in-one with RAG + agents + MCP + no-code builder |
| **#3** | **better-chatbot** | MIT, modern stack, visual workflows + MCP + agents + voice |
| **#4** | **Flowise** | Apache 2.0, visual builder, great for agent pipelines |
| **#5** | **Langflow** | MIT, Python-based visual builder, enterprise-backed |

### Best Overall Stack (if building a product)

**LibreChat + AnythingLLM** - Use LibreChat as your chat interface (it has the best multi-provider + MCP + agents support with MIT license) and AnythingLLM for RAG/document processing. Both are MIT licensed, so you can embed, modify, and ship them in closed-source commercial products.

### If You Need Visual Workflows

**Flowise** or **Langflow** - Both are fully permissive and let you build agent pipelines visually.

### If You Want the Most Features (and can accept some restrictions)

**Dify** or **LobeChat** - More polished products with larger communities, but require commercial licenses for certain use cases.

---

## CLONE COMMANDS

```bash
# TIER 1: Fully permissive - Clone any of these for commercial use

# LibreChat (MIT) - RECOMMENDED
git clone https://github.com/danny-avila/LibreChat.git

# AnythingLLM (MIT) - RECOMMENDED
git clone https://github.com/Mintplex-Labs/anything-llm.git

# better-chatbot (MIT)
git clone https://github.com/cgoinglove/better-chatbot.git

# Flowise (Apache 2.0)
git clone https://github.com/FlowiseAI/Flowise.git

# Langflow (MIT)
git clone https://github.com/langflow-ai/langflow.git

# Chainlit (Apache 2.0)
git clone https://github.com/Chainlit/chainlit.git

# Jan (Apache 2.0) - Desktop only, no MCP/agents
git clone https://github.com/janhq/jan.git

# TIER 2: Check license restrictions before commercial use

# LobeChat (Apache 2.0 + restrictions)
git clone https://github.com/lobehub/lobe-chat.git

# Open WebUI (Custom license)
git clone https://github.com/open-webui/open-webui.git

# Dify (Apache 2.0 + restrictions)
git clone https://github.com/langgenius/dify.git
```

---

## Sources

- [LibreChat GitHub](https://github.com/danny-avila/LibreChat) - MIT License
- [AnythingLLM GitHub](https://github.com/Mintplex-Labs/anything-llm) - MIT License
- [better-chatbot GitHub](https://github.com/cgoinglove/better-chatbot) - MIT License
- [Flowise GitHub](https://github.com/FlowiseAI/Flowise) - Apache 2.0
- [Langflow GitHub](https://github.com/langflow-ai/langflow) - MIT License
- [Chainlit GitHub](https://github.com/Chainlit/chainlit) - Apache 2.0
- [Jan GitHub](https://github.com/janhq/jan) - Apache 2.0
- [LobeChat GitHub](https://github.com/lobehub/lobe-chat) - Apache 2.0 + Additional Terms
- [Open WebUI GitHub](https://github.com/open-webui/open-webui) - Custom License
- [Dify GitHub](https://github.com/langgenius/dify) - Apache 2.0 + Additional Terms
- [LobeChat License Update](https://lobehub.com/blog/lobe-chat-v1-license-update)
- [Open WebUI License](https://docs.openwebui.com/license/)
- [Dify Open Source License](https://legacy-docs.dify.ai/policies/open-source)
- [LibreChat MCP Docs](https://www.librechat.ai/docs/features/mcp)
- [LibreChat 2026 Roadmap](https://www.librechat.ai/blog/2026-02-18_2026_roadmap)
- [AnythingLLM MCP Docs](https://docs.anythingllm.com/mcp-compatibility/overview)
- [15 Best Open-Source Chatbot Platforms in 2026](https://pagergpt.ai/ai-chatbot/open-source-chatbot-platforms)
- [Top 7 MCP-Supported AI Frameworks](https://getstream.io/blog/mcp-llms-agents/)
- [LLM Chat UIs with MCP Support](https://clickhouse.com/blog/llm-chat-mcp-support)
