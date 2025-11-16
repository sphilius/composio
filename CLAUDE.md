# Composio - AI Agent Integration Platform

## Overview

Composio is a production-ready integration and tooling platform for AI agents and LLM applications. This repository contains the complete implementation including Python SDK, JavaScript SDK, MCP (Model Context Protocol) servers, and comprehensive documentation.

**Current Versions:**
- Python SDK: 0.7.18
- JavaScript SDK: 0.5.0
- MCP: 1.0.3-0

**License:** Elastic License 2.0 (ELv2) - Open source with restrictions on providing as hosted/managed service

## Repository Structure

```
composio/
├── python/                    # Python SDK (v0.7.18)
│   ├── composio/             # Core Python package
│   │   ├── cli/              # Command-line interface
│   │   ├── client/           # API client and collections
│   │   ├── tools/            # Tool implementations (local, base, env)
│   │   ├── storage/          # Data storage layer
│   │   └── utils/            # Utility functions
│   ├── plugins/              # 22 framework integrations
│   │   ├── openai/           # OpenAI integration
│   │   ├── langchain/        # LangChain integration
│   │   ├── crew_ai/          # CrewAI integration
│   │   ├── autogen/          # AutoGen integration
│   │   └── [18 more...]
│   ├── swe/                  # Software Engineering Kit
│   ├── examples/             # Python examples (55+)
│   └── tests/                # Test suites
│
├── js/                       # JavaScript/TypeScript SDK (v0.5.0)
│   ├── src/
│   │   ├── sdk/              # Core SDK implementation
│   │   ├── frameworks/       # Framework integrations
│   │   └── cli/              # CLI implementation
│   ├── examples/             # JS examples (24+)
│   └── tests/                # Test suites
│
├── mcp/                      # Model Context Protocol (v1.0.3-0)
│   └── src/
│       ├── cli/              # MCP CLI
│       └── utils/            # MCP utilities
│
├── fern/                     # Documentation (Fern-based)
│   ├── getting-started/      # Onboarding guides
│   ├── frameworks/           # Framework-specific docs
│   ├── tools/                # Tool documentation (auto-generated)
│   ├── authentication/       # Auth guides
│   ├── triggers/             # Event trigger docs
│   ├── api/                  # OpenAPI specifications
│   └── generators/           # Doc auto-generation scripts
│
├── cookbook/                 # Community examples and recipes
└── .github/workflows/        # CI/CD pipelines (15+ workflows)
```

## Key Features

### 1. Tool Integration (250+ Tools)
- **Software Apps:** GitHub, Notion, Linear, Gmail, Slack, Salesforce, HubSpot, etc.
- **OS Operations:** File management, shell execution, code analysis
- **Search:** Google, Perplexity, Tavily, Exa
- **Local Tools:** Browser automation, web scraping, RAG, SQL, clipboard, image analysis
- **Extensibility:** Pluggable architecture for custom tools

### 2. Framework Support (20+ Frameworks)
**Python:** OpenAI, LangChain, LangGraph, CrewAI, Autogen, LlamaIndex, Claude, Gemini, Griptape, Julep, Lyzr, PraisonAI, PydanticAI, SmolAgent, TogetherAI, and more

**JavaScript:** OpenAI, LangChain, LangGraph, Vercel AI SDK, Cloudflare Workers

### 3. Authentication Management
- OAuth 2.0 flow handling
- API key management
- Basic and JWT authentication
- White-label authentication solutions
- Secure credential storage and injection

### 4. Workspace Environments
- **Host:** Local machine execution
- **Docker:** Isolated container environments
- **E2B:** Cloud-based sandboxes
- **FlyIO:** Distributed cloud machines

### 5. Event Triggers
- Listen to external events from integrated apps
- Trigger agent workflows automatically
- Real-time event processing via Pusher

### 6. SWE Kit (Software Engineering Kit)
- Build software engineering agents
- Scaffold agents with framework choice
- SWE-Bench benchmark support
- PR review agents and code analysis

### 7. MCP Support (Recently Launched)
- Integration with Claude Desktop
- Cursor IDE support
- Windsurf integration
- 100+ fully-managed MCP servers with built-in auth

## Technology Stack

### Python
- **Core:** Python 3.9-3.11, Pydantic, FastAPI
- **HTTP:** requests, aiohttp
- **CLI:** click, rich
- **Validation:** jsonschema, semver
- **Testing:** pytest, tox
- **Code Quality:** black, isort, mypy, pylint, flake8

### JavaScript/TypeScript
- **Runtime:** Node.js >=18.0.0, TypeScript 5.4.5
- **Build:** Rollup, Webpack
- **HTTP:** axios
- **Validation:** zod
- **CLI:** commander, inquirer
- **Testing:** Jest
- **Code Quality:** ESLint, Prettier

### Infrastructure
- **CI/CD:** GitHub Actions (15+ workflows)
- **Containerization:** Docker
- **Sandboxes:** E2B
- **Error Tracking:** Sentry
- **Documentation:** Fern, TypeDoc

## Recent Development Activity

### Latest Release Highlights (Nov 2025)
- **v0.7.18 (Python):** Added scopes parameter to action model, MCP improvements
- **MCP Launch:** Rolled out support for Claude, Cursor, and Windsurf
- **Claude Integration:** Added Claude PR review workflow
- **Documentation:** Composio Error Codes documentation, improved banners
- **Improvements:** Removed deprecated AgentOps logic, fixed multiline param parsing
- **LangGraph:** Removed dependency restrictions for better compatibility

### Recent Commits (Last 30 days)
1. MCP streamable HTTP support and CLI improvements
2. Error codes documentation
3. Claude workflow enhancements
4. Documentation improvements
5. Bug fixes for multiline parameters
6. Framework compatibility updates

## Development Workflow

### Setting Up Development Environment

**Python Development:**
```bash
# Install uv
pip install uv

# Create and activate virtual environment
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install core package
uv pip install -e python/

# Install plugins as needed
uv pip install -e python/plugins/openai
uv pip install -e python/plugins/langchain
# ... etc
```

**JavaScript Development:**
```bash
# Install dependencies
cd js
npm install

# Run tests
npm test

# Build
npm run build
```

### Code Quality Checks

**Before pushing code:**
```bash
make clean
make format-code
make check-code
```

**Individual checks:**
- `tox -e isort` / `tox -e black` - Format code
- `tox -e isort-check` / `tox -e black-check` - Check formatting
- `tox -e flake8` / `tox -e pylint` - Lint code
- `tox -e mypy` - Type checking

### Documentation Development

```bash
# Install Fern globally
npm install -g fern-api

# Generate tool documentation
make tools-generate

# Generate SDK documentation
make sdk-generate

# Start docs server
make docs-dev  # or fern docs dev

# Check for broken links
fern docs broken-links
```

### Testing

**Python:**
```bash
cd python
pytest
```

**JavaScript:**
```bash
cd js
npm test
npm run test:coverage
```

## CI/CD Pipelines

The repository has comprehensive automation:

1. **Code Quality:**
   - `common.yml` - Linting, type checking, formatting
   - `lint_js.yml` - JavaScript linting

2. **Testing:**
   - `run_js_test.yml` - JavaScript test suite
   - Python tests run in common workflow

3. **Examples:**
   - `examples.yml` / `run_examples.yml` - Python examples
   - `examples_js.yml` / `run_examples_js.yml` - JavaScript examples

4. **Releases:**
   - `release.yaml` - Multi-package Python release
   - `release_js_sdk.yml` - JavaScript SDK release
   - `release_check.yml` - Pre-release validation

5. **Documentation:**
   - `preview_docs.yml` - Preview documentation PRs
   - `publish_docs.yml` - Publish to production

6. **Claude Integration:**
   - `claude.yml` - Claude automation for issues
   - `claude-review.yml` - Claude PR reviews

7. **Misc:**
   - `pr_title.yml` - Validate PR titles

## Release Process

### Python Package Release

1. **Bump Version:**
   ```bash
   python scripts/bump.py --pre  # For RC versions
   ```

2. **Create Release Branch:**
   ```bash
   git checkout -b release/v0.7.x
   git commit -m "Bump version to 0.7.x"
   ```

3. **Update CHANGELOG.md** with release notes

4. **Create GitHub Release:**
   ```bash
   git tag v0.7.x
   git push origin v0.7.x
   gh release create v0.7.x --title "v0.7.x" --notes "Release notes"
   ```

5. **Automated Publishing:** The `release.yaml` workflow automatically:
   - Publishes core package to PyPI
   - Publishes all plugin packages
   - Publishes SWE toolkit
   - Builds CLI executables
   - Publishes Docker images
   - Publishes E2B template

### JavaScript Package Release

Handled by `release_js_sdk.yml` workflow when a release is created.

## Key Commands

### CLI Usage
```bash
# Login to Composio
composio login

# Add an integration
composio add github

# List available apps
composio apps

# List available actions
composio actions

# Execute an action
composio execute

# Manage triggers
composio triggers

# Start local server
composio serve
```

### Development Commands
```bash
# Format code
make format-code

# Check code quality
make check-code

# Clean build artifacts
make clean

# Generate documentation
make docs-generate

# Start documentation server
make docs-dev

# Run tests
make test
```

## Contributing Guidelines

### Before Contributing
1. Read [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
2. Check [Issues](https://github.com/composiohq/composio/issues) for "good first issue" labels
3. Discuss features in issues before implementation
4. Ensure backwards compatibility

### Pull Request Process
1. **Branch Naming:** `[username]/[feature-description]`
2. **Commit Format:** `[type]: [message]`
   - Types: feat, fix, docs, style, refactor, test, chore
3. **Target Branch:** Open PRs against `development`, not `master`
4. **Tests Required:** Include unit tests for new features
5. **Code Quality:** Run `make format-code` and `make check-code`
6. **Documentation:** Update docs for user-facing changes

### Creating a PR
```bash
git checkout -b username/feature-description
git add [files]
git commit -m "feat: add feature description"
git push -u origin username/feature-description

gh pr create --title "feat: add feature" --body "$(cat <<'EOF'
## Summary
Brief description of changes

## Test plan
How to verify changes

🤖 Generated with Claude Code
EOF
)"
```

## Project Status & Health

### What's Working Well
- ✅ Production-ready platform with 250+ tools
- ✅ 20+ framework integrations maintained
- ✅ Comprehensive authentication system
- ✅ Active community and contributors (100+)
- ✅ Regular releases and updates
- ✅ Extensive documentation and examples (70+)
- ✅ Strong CI/CD automation
- ✅ MCP integration launched successfully

### Known Issues & Limitations
- ⚠️ CHANGELOG.md is mostly TODO (needs updating)
- ⚠️ Multiple CLAUDE.md files with different purposes
- ⚠️ Some examples may lag behind framework updates
- ⚠️ Documentation consistency across SDKs

### What's Next
1. **MCP Expansion:** Continue adding MCP server integrations
2. **Framework Support:** Keep pace with AI framework ecosystem
3. **Tool Catalog:** Expand beyond 250+ tools
4. **Performance:** Continue optimizing tool call accuracy
5. **Documentation:** Improve onboarding and advanced guides
6. **Enterprise Features:** Enhance white-label and security features
7. **SWE Kit:** Expand code generation capabilities
8. **Community:** Grow cookbook and example contributions

## Resources

### Documentation
- **Main Docs:** https://docs.composio.dev
- **API Reference:** https://docs.composio.dev/api-reference
- **MCP Guide:** https://docs.composio.dev/mcp/overview

### Community
- **Discord:** https://dub.composio.dev/JoinHQ
- **GitHub:** https://github.com/composiohq/composio
- **Twitter:** https://twitter.com/composiohq
- **LinkedIn:** https://www.linkedin.com/company/composio-dev
- **YouTube:** https://www.youtube.com/@Composio

### Support
- **Bug Reports:** [GitHub Issues](https://github.com/composiohq/composio/issues/new?template=bug_report.yml)
- **Feature Requests:** [GitHub Issues](https://github.com/composiohq/composio/issues/new?template=feature_request.yml)
- **Discussions:** [Discord Community](https://discord.com/channels/1170785031560646836/1247166813205303379)

## Quick Start Examples

### Python with OpenAI
```python
from openai import OpenAI
from composio_openai import ComposioToolSet, Action

openai_client = OpenAI(api_key="YOUR_KEY")
composio_tool_set = ComposioToolSet()

# Get GitHub tools
actions = composio_tool_set.get_actions(
    actions=[Action.GITHUB_STAR_A_REPOSITORY_FOR_THE_AUTHENTICATED_USER]
)

# Create assistant
assistant = openai_client.beta.assistants.create(
    name="GitHub Assistant",
    instructions="You are a helpful assistant",
    model="gpt-4-turbo",
    tools=actions,
)
```

### JavaScript with OpenAI
```javascript
import { OpenAIToolSet } from "composio-core";
import OpenAI from "openai";

const toolset = new OpenAIToolSet({ apiKey: process.env.COMPOSIO_API_KEY });
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

const tools = await toolset.getTools({
  actions: ["GITHUB_STAR_A_REPOSITORY_FOR_THE_AUTHENTICATED_USER"]
});

const assistant = await openai.beta.assistants.create({
  name: "Github Assistant",
  tools: tools,
  model: "gpt-4o"
});
```

## Architecture Highlights

### Plugin System
Each framework has a dedicated plugin that:
- Wraps the core Composio SDK
- Provides framework-specific tool formats
- Handles authentication injection
- Manages action execution
- Supports triggers and events

### Tool System
Tools are organized hierarchically:
- **Remote Tools:** 250+ app integrations via API
- **Local Tools:** File, shell, browser, code analysis, etc.
- **Custom Tools:** User-defined tools via plugin system

### Authentication Flow
1. User initiates OAuth/API key connection
2. Composio manages auth flow and token storage
3. Tools automatically inject credentials at runtime
4. Refresh tokens handled automatically
5. White-label option for custom auth UI

## Performance & Scalability

- **Tool Call Accuracy:** 40% improvement through optimized design
- **Caching:** 15-minute cache for web fetches
- **Async Support:** Full async/await in Python and JavaScript
- **Workspace Isolation:** Docker/E2B for secure execution
- **Error Handling:** Sentry integration for production monitoring

## Security

- Secure credential storage
- OAuth token encryption
- Workspace sandboxing (Docker, E2B)
- Code execution isolation
- Regular security audits
- See [SECURITY.MD](./SECURITY.MD) for reporting vulnerabilities

---

**Last Updated:** November 16, 2025
**Branch:** claude/add-project-documentation-01HTTanQ6tJU81Dsj3vs6yz6
**Generated by:** Claude Code (Anthropic)
