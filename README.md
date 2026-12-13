<p align="center"><img src="logo.png" width="96" alt="PostPen logo"></p>

# PostPen MCP Server

[![PostPen MCP connector](https://glama.ai/mcp/connectors/ai.postpen/postpen/badges/score.svg)](https://glama.ai/mcp/connectors/ai.postpen/postpen)

Schedule and publish posts to LinkedIn, X, Facebook, Instagram, Threads and YouTube from your AI agent through [PostPen](https://postpen.ai).

PostPen is social media scheduling built for AI agents. Your agent writes the post; PostPen holds your network connections, saves drafts, attaches images, video and PDF carousels, schedules posts for the time you choose and publishes them to LinkedIn, X, Facebook, Instagram, Threads and YouTube. It also reads post stats and account insights, and gives the agent a library of prompts and inspiration to draft from.

You sign in to PostPen through your browser using OAuth, so the agent never sees your network tokens. Every post appears on your PostPen calendar, where you can review, edit or move it before it goes out, and publishing or deleting needs an explicit confirmation.

PostPen runs as a hosted remote MCP server at https://mcp.postpen.ai with 16 tools, and the same tools work over an API key. A free plan covers 10 posts a month on one network.

This is a hosted remote server. There is nothing to install or run locally.

**Supported networks:** LinkedIn (profile and company pages), X, Facebook, Instagram, Threads, YouTube.

## Connect

- **Server URL:** `https://mcp.postpen.ai`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.0 (sign in to PostPen in your browser; dynamic client registration supported)
- **Official MCP Registry:** `ai.postpen/postpen` (v1.1.0)

### Cursor / VS Code / Windsurf / other JSON-config clients

```json
{
  "mcpServers": {
    "postpen": {
      "url": "https://mcp.postpen.ai"
    }
  }
}
```

### Gemini CLI

```sh
gemini extensions install https://github.com/vikashsparxit/postpen-mcp
```

This uses the `gemini-extension.json` file in this repository. Sign in to PostPen when prompted.

### Claude, ChatGPT, Grok and other apps with custom connectors

Add a custom connector and paste `https://mcp.postpen.ai`, then sign in to PostPen when prompted.

## Tools

| Tool | What it does |
|---|---|
| `list_destinations` | List the profiles, pages, accounts and channels you can post to |
| `list_posts` | List drafts, scheduled posts or sent posts |
| `get_post_stats` | Read engagement numbers for one published post |
| `get_insights` | Compare recent account results with the previous period |
| `save_draft` | Create or update a draft for one or more networks |
| `create_upload` | Get an upload URL for an image, video or PDF |
| `schedule_post` | Schedule a saved draft for a future time |
| `unschedule_post` | Move a scheduled post back to drafts (requires confirmation) |
| `publish_now` | Publish a saved post to its networks now (requires confirmation) |
| `delete_draft` | Permanently delete an unpublished draft (requires confirmation) |
| `list_comments` | List comments on a published LinkedIn company page post |
| `list_tags` | List the people and organisations in your tag list |
| `list_prompts` | List your social prompts and the public prompt library |
| `get_prompt` | Read one social prompt's full instructions |
| `list_inspiration` | List curated well-performing posts from the Inspiration Hub |
| `get_inspiration` | Read one Inspiration Hub post with its full text |

## Plans

A PostPen account with at least one network connected.

Free 10 posts/month on one network · Personal $9/month (two networks) · Organization $29/month (all six networks plus 2 LinkedIn company pages)

## Links

- Website: https://postpen.ai
- Connect an agent: https://app.postpen.ai/agents
- Support: https://postpen.ai/support
- Privacy: https://postpen.ai/privacy-policy
- Terms: https://postpen.ai/terms-of-service
- Contact: hello@postpen.ai
- Glama: https://glama.ai/mcp/connectors/ai.postpen/postpen

PostPen is built by SparxIT (Sparx IT Solutions Private Limited). LinkedIn, X, Facebook, Instagram, Threads and YouTube are trademarks of their respective owners; PostPen is not affiliated with or endorsed by them.

This repository is the PostPen plugin package and install documentation (Cursor plugin and Gemini CLI extension manifests, MCP config, docs and logos), released under the MIT License. The hosted PostPen server and app at mcp.postpen.ai are proprietary and not covered by this license.
