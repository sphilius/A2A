# Agent2Agent (A2A) Protocol - Project Overview

**Last Updated:** November 16, 2025

---

## Project Synopsis

**Agent2Agent (A2A)** is an open protocol enabling communication and interoperability between opaque agentic applications. It's a foundational standard that allows AI agents—built on diverse frameworks, by different companies, running on separate servers—to discover each other's capabilities, negotiate interaction modalities, and securely collaborate on long-running tasks without exposing their internal state, memory, or tools.

**Source:** Google LLC | **License:** Apache 2.0
**Repository:** https://github.com/google/A2A
**Documentation:** https://google.github.io/A2A/

---

## Key Purpose & Vision

### Problem Being Solved
Current AI agent ecosystems are siloed. Each framework (LangGraph, CrewAI, Semantic Kernel, etc.) operates independently, making agent-to-agent collaboration difficult. A2A breaks down these silos by providing a standardized protocol for agent communication.

### Core Mission
Enable a more interconnected, powerful, and innovative AI ecosystem where:
- Agents can **discover** each other's capabilities (via AgentCard mechanism)
- Agents can **negotiate** interaction modalities (text, forms, media, streaming)
- Agents can **securely collaborate** on complex tasks without exposing implementation details
- Agents can operate as **first-class citizens**, not just as tools

### Key Features
✅ **Standardized Communication:** JSON-RPC 2.0 over HTTP(S)
✅ **Agent Discovery:** Via AgentCard detailing capabilities and connection info
✅ **Flexible Interaction:** Synchronous request/response, SSE streaming, asynchronous push notifications
✅ **Rich Data Exchange:** Text, files, structured JSON data
✅ **Enterprise-Ready:** Security, authentication, observability by design
✅ **Framework Agnostic:** Works with LangGraph, CrewAI, Marvin, Semantic Kernel, AG2, MindsDB, LlamaIndex, Google ADK, and more

---

## Technology Stack

### Backend (Python)
- **Language:** Python 3.11+ (minimum requirement)
- **Web Framework:** FastAPI + Starlette
- **Server:** Uvicorn (ASGI)
- **Data Validation:** Pydantic 2.x
- **HTTP Client:** httpx with SSE support (httpx-sse)
- **Security:** jwcrypto, PyJWT
- **Performance:** uvloop (optional)

### Frontend/Demo
- **UI Framework:** Mesop (Python-based, v1.0.0+)
- **AI APIs:** Google Generative AI SDK, Google ADK
- **Data Processing:** Pandas

### JavaScript/TypeScript
- **Language:** TypeScript 5.8+
- **AI Framework:** Genkit (v1.8.0)
- **Web Server:** Express.js
- **Target:** ES2022, NodeNext modules

### Supported Agent Frameworks
✅ LangGraph
✅ CrewAI
✅ Marvin
✅ LlamaIndex
✅ Semantic Kernel
✅ AG2 (AutoGen)
✅ Google ADK (Agent Development Kit)
✅ MindsDB
✅ Genkit (JavaScript/TypeScript)

### Build & DevOps
- **Python:** UV (modern package manager), Hatchling (build backend)
- **Node.js:** npm/pnpm
- **Linting:** Ruff (Python, Google Style Guide compliant)
- **Testing:** pytest, pytest-mock
- **Docs:** MkDocs + Material theme
- **CI/CD:** GitHub Actions (linter, spell check, link validation, docs deployment)

---

## Repository Structure

```
A2A/
├── specification/             # Protocol specification
│   └── json/a2a.json         # JSON Schema definition
├── samples/                   # Reference implementations
│   ├── python/
│   │   ├── common/            # Shared client/server SDK
│   │   ├── agents/            # Framework-specific examples
│   │   └── hosts/             # Host/orchestrator examples
│   └── js/                    # TypeScript/JavaScript samples
├── demo/                      # Mesop web UI demo application
├── docs/                      # MkDocs documentation site
│   ├── specification.md       # Full protocol spec (99KB)
│   ├── topics/                # Concept guides
│   └── tutorials/             # Multi-part Python tutorial
├── tests/                     # Test suite
├── .github/                   # CI/CD workflows
├── mkdocs.yml                 # Doc site configuration
├── .ruff.toml                 # Linter configuration
└── noxfile.py                 # Build automation
```

---

## What's Been Done (Recent Work)

### Latest Developments (Last 30 Commits)
1. **CI/CD Improvements:**
   - Cleaned up GitHub Actions to only run on Pull Requests (#568) - Reduced CI overhead
   - Added conventional commit linting (#554) - Enforces commit message standards
   - Protected 'links' workflow against failing runs on forks (#498)
   - Added CODEOWNERS file (#537) - Code review accountability

2. **Documentation & Content:**
   - Updated partners.md with community partners (#566, #564, #540, #512, #509, #508)
   - Refactored Python Tutorial (#474) - Multi-part comprehensive walkthrough
   - Fixed markdown syntax errors (#549) - Improved documentation quality
   - Added link redirects for better navigation (#523, #526)
   - Moved llms.txt to docs site (#525)

3. **Python SDK Migration:**
   - Moved SDK to dedicated repository (#518) - Better separation of concerns
   - Python samples now reference external A2A-Python SDK

4. **Bug Fixes & Features:**
   - Fixed broken ADK agent tool functions (#510)
   - Support for multiple file attachments in CLI (#542)
   - Optimized camelCase naming in specification (#534)

5. **Version Updates:**
   - Upgraded Python requirement to 3.11 (#558)
   - Updated Genkit to v1.8.0 (#477)

6. **Community:**
   - Added spelling allowlist updates (#519)
   - Enhanced partner ecosystem visibility

---

## What's Worked Well

### ✅ **Protocol Design & Specification**
- Clear, comprehensive JSON Schema definition (a2a.json) that covers all interaction patterns
- Well-documented specification (99KB) with examples
- Multiple reference implementations across Python and JavaScript
- Support for diverse frameworks indicates protocol flexibility

### ✅ **Documentation & Learning Resources**
- Comprehensive MkDocs site with Material theme
- Step-by-step Python tutorial series (8 parts) covering setup to advanced topics
- Multiple sample agents demonstrating integration with real frameworks
- Clear topic guides (what-is-a2a, key-concepts, enterprise-ready, etc.)

### ✅ **Sample Implementations**
- Multiple working examples across different agent frameworks
- Practical demos (CLI, web UI, multi-agent orchestrator)
- Clear code organization with common client/server libraries
- Runnable examples that developers can learn from

### ✅ **Community & Open Source**
- Active GitHub presence with issues and discussions enabled
- Contribution guidelines and code of conduct in place
- Partner ecosystem growing (multiple organizations listed)
- Open to community contributions with CLA requirements

### ✅ **Build & Development Process**
- Modern tooling (UV for Python, ruff for linting)
- Automated CI/CD pipelines for quality assurance
- Link validation, spell checking, and linting enforced
- Multiple workflows for different aspects (docs, linting, PRs)

---

## What Hasn't Worked (or Challenges)

### ⚠️ **SDK Repository Split**
- **Issue:** Python SDK was moved to a separate repository (#518)
- **Impact:** Sample code now has external dependency on a2a-python package
- **Status:** Transition appears complete but may cause initial friction for new developers

### ⚠️ **Framework Integration Depth**
- **Challenge:** Each framework (CrewAI, LangGraph, etc.) requires custom integration code
- **Why:** Agents have different architectures, task models, and memory systems
- **Potential:** Still discovering patterns for cleaner integrations
- **Evidence:** TODO comment in CrewAI agent about convoluted memory handling logic

### ⚠️ **Client-Side Method Support**
- **Gap:** Current implementation focuses on server-side methods (agent receives calls)
- **Limitation:** Roadmap indicates need to explore client-initiated methods
- **Status:** Not yet implemented - identified for future work

### ⚠️ **Dynamic UX Negotiation**
- **Limitation:** UX negotiation happens at task start, not mid-conversation
- **Challenge:** Would require protocol changes to support dynamic modality switching
- **Status:** Listed as "Task Lifecycle & UX" enhancement for future

### ⚠️ **Streaming Reliability**
- **Challenge:** Streaming (SSE) and push notification mechanisms need improvements
- **Status:** Known issue, roadmap item for enhancement
- **Scope:** Not well-defined yet - may require empirical testing

### ⚠️ **QuerySkill() Method**
- **Concept:** Dynamically check for unsupported/unanticipated skills at runtime
- **Status:** Proposed but not yet implemented
- **Reason:** Requires careful design to avoid over-fetching and maintain security

---

## What's Next (Roadmap)

### 🔄 **Protocol Enhancements**

#### 1. Agent Discovery Improvements
- **Goal:** Formalize inclusion of authorization schemes within AgentCard
- **Why:** Better security and credential management
- **Status:** Identified, design phase

#### 2. Agent Collaboration Features
- **Goal:** Implement `QuerySkill()` method for dynamic capability checking
- **Why:** Enable agents to discover capabilities at runtime, not just at card publication
- **Timeline:** Research phase

#### 3. Task Lifecycle & UX
- **Goal:** Support dynamic UX negotiation within a task
- **Why:** Agent can add audio/video or change formats mid-conversation
- **Challenge:** Protocol changes required, may affect backward compatibility
- **Timeline:** Design phase

#### 4. Client Methods & Transport
- **Goal:** Extend support to client-initiated methods (agent calls host)
- **Why:** Enable bidirectional agent-to-agent communication patterns
- **Goal:** Improve streaming reliability and push notification mechanisms
- **Why:** More robust long-running task support
- **Timeline:** Implementation phase

### 📚 **Documentation & Samples**

#### 1. Additional Framework Samples
- Potentially more LLM frameworks and integrations
- Enterprise deployment patterns

#### 2. Advanced Tutorial Content
- Streaming patterns and best practices
- Security and authentication deep dives
- Multi-agent orchestration patterns

#### 3. Specification Clarifications
- Response error handling patterns
- Rate limiting and throttling guidelines
- Timeouts and reliability patterns

### 🔒 **Security & Enterprise**

- Enhanced authorization scheme documentation
- Better credential handling patterns
- Observability and monitoring best practices

### 🧪 **Testing & Validation**

- Expand test suite (currently 27KB of spec tests)
- Add integration tests with live agent frameworks
- Performance benchmarking

### 🌍 **Community & Adoption**

- Growing partner ecosystem
- More real-world use cases and case studies
- Tool builders integrating A2A support

---

## Project Health Indicators

### ✅ Healthy Signs
- Regular commits (50+ total, active through Nov 2025)
- Multiple PR merges per week
- Good documentation quality and updates
- CI/CD automation working well
- Clear, organized codebase

### ⚠️ Areas to Monitor
- Small core maintenance team (implied by commit patterns)
- SDK moved out - may affect sample project cohesion
- Some unresolved design questions (streaming, QuerySkill, etc.)
- Limited external contributions visible (mostly Google)

### 📊 Metrics
- **Total Commits:** 50
- **Supported Frameworks:** 8+ (LangGraph, CrewAI, Marvin, Semantic Kernel, AG2, MindsDB, LlamaIndex, Google ADK, Genkit)
- **Documentation Pages:** 15+
- **Sample Agents:** 9+ working examples
- **Test Coverage:** Comprehensive spec tests included

---

## Getting Started for Contributors

### Prerequisites
```bash
Python 3.11+
Node.js 18+
UV (Python package manager)
Git
```

### Local Setup
```bash
# Clone and navigate
git clone https://github.com/google/A2A
cd A2A

# Python samples
cd samples/python
uv sync

# Run tests
uv run pytest -v -s

# Run CLI host
uv run python -m hosts.cli

# JavaScript samples
cd ../js
npm install
npm run build
npm run start
```

### Before Contributing
1. Read CONTRIBUTING.md
2. Sign Google CLA
3. Review CODE_OF_CONDUCT.md
4. Check current GitHub Issues
5. Run linter: `nox -s format`

---

## Key Contacts & Resources

- **GitHub Issues:** https://github.com/google/A2A/issues
- **Discussions:** https://github.com/google/A2A/discussions
- **Feedback Form:** https://goo.gle/a2a-feedback
- **Partner Program:** https://goo.gle/a2a-partner
- **Documentation:** https://google.github.io/A2A/
- **Specification:** https://google.github.io/A2A/specification/

---

## Summary

The A2A Protocol project is a well-maintained, thoughtfully-designed open standard for agent-to-agent communication. It has clear vision and roadmap, comprehensive documentation, and working implementations across multiple frameworks. The project is actively managed by Google and the community, with regular updates and a growing partner ecosystem.

The main opportunities for the future are enhancing the protocol itself (dynamic UX, client methods, better streaming), deepening framework integrations, and growing the partner ecosystem. The codebase is clean, well-documented, and accessible for contributors who follow the CLA process.

---

*This CLAUDE.md file provides a snapshot of the A2A protocol project as of November 16, 2025. For the latest updates, visit the GitHub repository or documentation site.*
