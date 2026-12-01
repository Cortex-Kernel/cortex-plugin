# Cortex Marketing

Draft social posts for your brands from Claude, ChatGPT, Codex, Cursor or Grok Bot. Describe a post in a sentence and your assistant saves it as a draft in your Cortex Marketing workspace: the caption, your saved brand artwork, or a new image, carousel or video prepared in Cortex Studio. You can find and edit earlier drafts from any session.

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

**Claude, ChatGPT, Codex and Cursor apps:** follow the steps for your assistant at [marketing.cortexkernel.com/mcp](https://marketing.cortexkernel.com/mcp).

## What it can do

| Tool | What it does |
|---|---|
| `list_brands` | Lists the brands your account can use |
| `find_media_assets` | Finds saved artwork in a brand's library |
| `find_post_drafts`, `get_post_draft` | Finds and reads saved drafts |
| `create_post_draft` | Saves a new draft for review |
| `update_post_draft` | Replaces a draft's caption |
| `prepare_draft_media` | Prepares an image, carousel or video in Cortex Studio for you to start |
| `review_draft_media` | Links saved artwork to a draft for you to review |

## Access

When you sign in, Cortex asks for three permissions: read your marketing workspace, edit drafts, and prepare Studio projects. Your role in the Cortex account still applies, so the assistant can never do more than you can. Disconnect anytime from your assistant's settings.

- [Privacy policy](https://cortexkernel.com/privacy)
- [Terms](https://cortexkernel.com/terms)
- [Support](https://github.com/Cortex-Kernel/cortex-plugin/issues)

## Development

`claude plugin validate . --profile directory` checks the manifests. `claude plugin eval .` runs the skill's eval suite in `evals/` against mocked Cortex tools (add `--ablation none` to skip the no-plugin comparison).
