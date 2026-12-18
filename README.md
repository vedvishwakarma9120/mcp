# GitHub MCP Server

Search GitHub, investigate issues, and review pull requests from **VS Code, Cursor, or Claude Desktop**. This Python server connects your chat client to GitHub through the [Model Context Protocol](https://modelcontextprotocol.io/).

![Your MCP client talks to a local Python server over stdio. The server requests repository data from GitHub over HTTPS.](docs/images/architecture.svg)

**Read-only by default** · Public repositories work without a token · AI summaries are optional

[Quick start](#quick-start) · [Use cases](#use-cases) · [How it works](#how-it-works) · [Configuration](#configuration) · [Tool reference](#tool-reference) · [Development](#development) · [Troubleshooting](#troubleshooting)

## Quick start

Install [Git](https://git-scm.com/downloads) and [uv](https://docs.astral.sh/uv/getting-started/installation/), then open a new terminal.

```sh
git --version
uv --version
uvx --version
```

Choose your client below. If you already have a configuration, merge only the `github` entry into the existing server map. The first launch downloads the project and dependencies. uv can also install Python 3.12 if needed.

### VS Code

Save this as `.vscode/mcp.json` in your workspace. Select **Start** above the `github` server in the configuration. [VS Code setup guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

```json
{
  "servers": {
    "github": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--python", "3.12",
        "--from", "git+https://github.com/vedvishwakarma9120/mcp.git",
        "github-mcp-server"
      ]
    }
  }
}
```

### Cursor and Claude Desktop

- **[Cursor](https://cursor.com/docs/mcp)** uses `~/.cursor/mcp.json` globally or `.cursor/mcp.json` for one project.
- **[Claude Desktop](https://modelcontextprotocol.io/docs/develop/connect-local-servers)** opens `claude_desktop_config.json` from **Settings → Developer → Edit Config**. Quit and reopen the app after saving.

```json
{
  "mcpServers": {
    "github": {
      "command": "uvx",
      "args": [
        "--python", "3.12",
        "--from", "git+https://github.com/vedvishwakarma9120/mcp.git",
        "github-mcp-server"
      ]
    }
  }
}
```

### Try your first request

> Use the GitHub MCP server to list five open issues in fastapi/fastapi. Show the issue number and title for each.

Look for a call to `list_open_issues` with `owner="fastapi"`, `repo="fastapi"`, and `limit=5`. You should see up to five issues. The server filters out pull requests, so the list may be shorter.

<details>
<summary>Optional · Install the command once with uv</summary>

```sh
uv tool install --python 3.12 "git+https://github.com/vedvishwakarma9120/mcp.git"
uv tool update-shell
```

Restart your terminal and client. In the configuration above, change `command` to `"github-mcp-server"` and `args` to `[]`. The command waits for MCP messages on standard input. [uv tool guide](https://docs.astral.sh/uv/guides/tools/)

</details>

## Use cases

### Pick a bug to investigate

Ask for a short list, then use the issue number to read the discussion. The example below uses fictional data.

![Example showing a client listing issues, reading issue 42 and finding a two-row reproduction case for a CSV export bug.](docs/images/triage.svg)

Try this follow-up on a real issue from your list.

> Read the first issue and its recent comments. Separate confirmed reproduction steps from guesses. What information is still missing?

### More prompts to try

| Goal | Ask your client | What happens |
| --- | --- | --- |
| Choose a library | Find three repositories matching `topic:cli language:python stars:>1000`. Compare their stated purposes. | The client searches GitHub and can read the README resource for each result. |
| Set up a project | Read `pyproject.toml` in `fastapi/fastapi`. Which Python versions does it declare? | The server fetches the requested text file without cloning the project. |
| Clean up a backlog | Find open issues in `fastapi/fastapi` with no updates for 60 days. Which ones need more information? | The client can inspect comments on selected stale issues. |
| Prepare for review | List three open PRs in `fastapi/fastapi`. Summarize the first one and suggest tests for the changed behavior. | Listing works by default. The summary tool requires an AI provider. |
| Report a bug | Draft an issue with steps, expected behavior, and actual behavior. Wait for my approval before posting. | Drafting happens in chat. Posting requires the optional write tool and GitHub permission. |

## How it works

Your client starts the server as a local process. The client translates your request into tool arguments. The server reads those arguments over standard input, calls GitHub, and returns the result over standard output. The client turns that result into a chat response.

```mermaid
sequenceDiagram
    actor U as User
    participant C as MCP client
    participant S as Local server
    participant G as GitHub API
    U->>C: List five open issues
    C->>S: list_open_issues(fastapi, fastapi, 5)
    S->>G: Request open issues
    G-->>S: Issues and pull requests
    S->>S: Filter out pull requests
    S-->>C: Return up to five issues
    C-->>U: Show numbers and titles
    opt User asks about one issue
        U->>C: What did maintainers say?
        C->>S: get_issue_details(owner, repo, number)
        S->>G: Fetch issue and comments
        G-->>S: Issue discussion
        S-->>C: Body and up to ten recent comments
        C-->>U: Explain the discussion
    end
```

### What happens during a PR summary?

```mermaid
flowchart TD
    A["Request a PR summary"] --> B{"All three AI settings supplied?"}
    B -->|No| C["Report missing configuration"]
    B -->|Yes| D["Read PR metadata and diff from GitHub"]
    D --> E["Send metadata and up to 12,000 diff characters"]
    E --> F{"Configured endpoint"}
    F -->|Local| G["Local model, such as Ollama"]
    F -->|Remote| H["External AI provider"]
    G --> I["Return summary to the client"]
    H --> I
```

> [!IMPORTANT]
> Private PRs follow the same path. Check the provider before summarizing sensitive code. A long diff may be truncated, so review the full changes before merging. Leaving the AI settings empty disables server-side summaries. Your chat client has its own data handling settings.

## Configuration

Start with the default setup. Add only the settings you need to the server process, then restart it.

| Variable | Purpose |
| --- | --- |
| `GITHUB_TOKEN` | Access selected private repositories or increase GitHub API limits. |
| `ENABLE_WRITE_TOOLS` | Set to `true` to register `create_issue`. Disabled by default. |
| `LLM_API_KEY` | Provider key. For local Ollama, use a nonempty value such as `ollama`. |
| `LLM_BASE_URL` | OpenAI-compatible endpoint, such as `http://localhost:11434/v1`. |
| `LLM_MODEL` | Provider model ID or an installed model name from `ollama list`. |

For a Git-based install, use your client's secret input feature or the `github` entry's `env` object in a private user configuration. For a local checkout, use the [example environment file](.env.example). Keep tokens and API keys out of committed files.

### GitHub permissions

Create a [fine-grained personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) for the intended owner and repositories. Select permissions by task.

| Task | Repository permission |
| --- | --- |
| Read files and READMEs | Contents — Read |
| Read issues and comments | Issues — Read |
| Read pull requests and diffs | Pull requests — Read |
| Create an issue | Issues — Read and write |

```mermaid
flowchart LR
    A{"ENABLE_WRITE_TOOLS=true?"} -->|No| B["create_issue unavailable"]
    A -->|Yes| C["Register create_issue"]
    C --> D{"Token can write issues in this repo?"}
    D -->|No| E["GitHub denies the request"]
    D -->|Yes| F["Submit issue to GitHub"]
```

Enabling writes makes the tool available to the client. Configure approval prompts in your client if you want to review each submission.

## Tool reference

| Tool | Result or limit |
| --- | --- |
| `search_repositories(query, limit=5)` | Repository matches for keywords or GitHub search qualifiers. |
| `list_open_issues(owner, repo, limit=10)` | Open issues with pull requests filtered out. |
| `get_issue_details(owner, repo, number)` | Issue body and up to 10 recent comments. |
| `find_stale_issues(owner, repo, days=30)` | Inactive open issues among up to 100 results ordered by oldest update. Larger backlogs may have more. |
| `get_file_contents(owner, repo, path)` | Up to 12,000 characters from a text file. |
| `list_pull_requests(owner, repo, state="open", limit=10)` | Pull requests in the `open`, `closed`, or `all` state. |
| `summarize_pull_request(owner, repo, number)` | AI summary of purpose, changes, and risks. Requires all three AI settings. |
| `create_issue(owner, repo, title, body)` | Opens a real issue when writes are enabled and authorized. |

**README resource** · Clients that support MCP resources can read `repo://{owner}/{repo}/readme`. For example, use `repo://fastapi/fastapi/readme` to load the FastAPI README.

## Development

### Run the demo

```sh
git clone https://github.com/vedvishwakarma9120/mcp.git github-mcp-server
cd github-mcp-server
uv sync --locked --python 3.12 --extra dev
uv run --no-sync python examples/client.py
```

The demo lists available tools. With `GITHUB_TOKEN` configured, it also runs a sample repository search.

To configure the checkout, copy `.env.example` to `.env` in the project root and edit the values. Use `Copy-Item .env.example .env` in PowerShell or `cp .env.example .env` on macOS and Linux.

To use this checkout in a desktop client, replace `command` with the absolute path to the interpreter below. Set `args` to `["-m", "github_mcp.server"]`.

| Platform | Interpreter relative to the project root |
| --- | --- |
| Windows | `.venv/Scripts/python.exe` |
| macOS or Linux | `.venv/bin/python` |

Use forward slashes or escaped backslashes in Windows JSON paths.

### Inspect a tool call

With a supported Node.js version installed, launch [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) from the checkout.

```sh
npx -y @modelcontextprotocol/inspector uv run --no-sync python -m github_mcp.server
```

Open the printed local URL, connect over **STDIO**, then select **Tools → list_open_issues**. Run it with these arguments and compare the result with your first chat request.

```json
{
  "owner": "fastapi",
  "repo": "fastapi",
  "limit": 5
}
```

### Run tests and lint checks

```sh
uv run --no-sync pytest
uv run --no-sync ruff check .
```

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Client cannot find the command | Restart the client after installation. Locate `uvx` with `Get-Command uvx` in PowerShell or `command -v uvx` on macOS or Linux. Use the absolute path if needed. |
| First launch cannot fetch the project | Check `git --version`, the repository URL, and the `git+` prefix in the uv argument. Private source repositories also need Git credentials. |
| Terminal appears idle | The server waits for stdio messages. Connect with a client or Inspector. |
| GitHub returns 401, 403, or 404 | Check the owner, repository spelling, token expiry, selected repositories, and permissions. A 403 can also indicate a rate limit. |
| Issue creation is missing | Set `ENABLE_WRITE_TOOLS=true` and restart the server. If posting fails, check issue write access. |
| AI is unconfigured | Provide all three `LLM_` settings to the server process and restart it. For Ollama, check the installed model name. |

[Back to top](#github-mcp-server)
