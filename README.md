# Cortex Marketing

Draft social posts for your brands from Claude, ChatGPT, Codex, Cursor, OpenCode or Grok Bot. Describe a post in a sentence and your assistant saves it as a draft in your Cortex Marketing workspace: the caption and your saved brand artwork. You can find and edit earlier drafts from any session.

Nothing is scheduled or published from your assistant. Your team reviews and publishes each post in Cortex.

You need a Cortex Marketing account. Start at [marketing.cortexkernel.com](https://marketing.cortexkernel.com).

## Install

**Claude Code**

```
/plugin marketplace add Cortex-Kernel/cortex-plugin
/plugin install cortex-marketing@cortex
```

Then run `/mcp`, choose `cortex` and sign in with your Cortex account.

**Grok Bot**

In **Connect apps**, choose **Add a custom connector**, then **Remote HTTPS**:

- Server URL: `https://marketing-api.cortexkernel.com/mcp`
- OAuth Client ID: `client_01M8PAK28N0W6VZ42407FGDZQZ`

Choose **Add plugin** and sign in with your Cortex account.

**Other setup guides**

Choose your assistant. [Claude](https://marketing.cortexkernel.com/mcp) · [ChatGPT](https://marketing.cortexkernel.com/mcp/chatgpt) · [Codex](https://marketing.cortexkernel.com/mcp/codex) · [Cursor](https://marketing.cortexkernel.com/mcp/cursor) · [OpenCode](https://marketing.cortexkernel.com/mcp/opencode)

## What it can do

| Tool | What it does |
|---|---|
| `find_brands` | Lists the brands your account can use |
| `find_media_assets` | Finds saved artwork in a brand's library |
| `find_post_drafts`, `get_post_draft` | Finds and reads saved drafts |
| `create_post_draft` | Saves a new draft for review |
| `update_post_draft_caption` | Replaces a draft's caption |
| `preview_post_draft_media` | Links saved artwork to a draft for you to review |

## Access

When you sign in, Cortex asks to read your marketing workspace and to edit drafts. Your role in the Cortex account still applies, so the assistant can never do more than you can. Disconnect anytime from your assistant's settings.

- [Privacy policy](https://cortexkernel.com/privacy)
- [Terms](https://cortexkernel.com/terms)
- [Support](https://github.com/Cortex-Kernel/cortex-plugin/issues)

## Development

The Claude plugin lives in `claude/`, so the Claude directory scans only that folder. The root holds the ChatGPT and Cursor manifests, which use the same skill from `claude/skills/`.

`claude plugin validate ./claude --profile directory` checks the manifests. `claude plugin eval claude` runs the skill's eval suite in `claude/evals/` against mocked Cortex tools (add `--ablation none` to skip the no-plugin comparison).

## OpenAI submission

Upload through the [OpenAI plugin portal](https://platform.openai.com/plugins) with the remote MCP server included. Build the package from the repository root: `mkdir stage && cp -R plugin.json mcp.json assets README.md LICENSE stage/ && cp -R claude/skills stage/skills && (cd stage && zip -r ../cortex-marketing.zip .)`. The portable manifests supply the OpenAI configuration; no additional Codex manifest is needed.

`plugin.json` includes five positive and three negative review scenarios and release notes. Run these scenarios against a dedicated demo account before submitting; the saved-artwork cases use `cold-brew-bottle-on-counter.jpg` and an editable Instagram cold brew draft. The negative scenarios need both an account with no brand access and a multiple-brand account with no brand selected. Mock eval results do not verify production OAuth, permissions or persistence.

Before final submission, add a reviewer-accessible walkthrough as `extensions.com.openai.review.demo_recording_url`, enter the demo credentials and sign-in instructions privately in the portal, complete domain verification, and resolve the live MCP and skill scan findings. Keep credentials out of the package. See [OpenAI's submission requirements](https://developers.openai.com/plugins/deploy/submission).
