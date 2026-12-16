<p align="center"><img src="assets/logo.png" width="96" height="96" alt="YoodaAI"></p>

# YoodaAI MCP server

Interview prep from the AI app you already use. Connect Claude, ChatGPT, Cursor, VS Code or any MCP client to your [YoodaAI](https://www.yoodaai.pro) account to review your mock interviews, find the questions you're likely to get for a role, and tailor your resume to a job, without inventing anything.

- **Server URL:** `https://app.yoodaai.pro/api/mcp`
- **Transport:** Streamable HTTP (remote, hosted by YoodaAI)
- **Auth:** OAuth 2.1 with dynamic client registration. You sign in with your YoodaAI account in the browser; no API key.
- **Price:** connecting is free for every YoodaAI account, and no tool spends credits.
- **Registry:** [`pro.yoodaai/yoodaai`](https://registry.modelcontextprotocol.io/v0/servers?search=pro.yoodaai) in the official MCP Registry
- **Docs:** https://www.yoodaai.pro/mcp

This repository holds the listing metadata and setup instructions. The server itself is hosted by YoodaAI; there is nothing to install or run.

## Tools

| Tool | What it does | Writes? |
| --- | --- | --- |
| `get_account` | Your name, email, credit balance and plan | No |
| `get_profile` | Your personalization profile: CV summary and speaking style | No |
| `update_profile_cv` | Replace the CV text and summary in your profile | Yes |
| `update_speaking_style` | Change target role, languages, answer length and tone for the live assistant | Yes |
| `get_resume` | Your YoodaAI resume | No |
| `save_resume` | Save a rewritten resume | Yes |
| `list_practice_rounds` / `get_practice_round` | Your practice rounds with feedback | No |
| `list_mock_interviews` / `get_mock_interview` | Your mock interviews with transcripts and reports | No |
| `search_interview_questions` | The interview question bank by role, with answer outlines | No |

Every tool declares `readOnlyHint`, `destructiveHint` and `openWorldHint`. Tools that write ask the AI app to confirm with you first.

## Prompts

- **Prepare for an interview** (`prepare_for_interview`): company, role and optional job description
- **Review my last mock interview** (`review_last_interview`)
- **Tailor my resume to a job** (`tailor_resume`): job description

## Connect

You need a YoodaAI account; [create one free](https://app.yoodaai.pro/signup).

### Claude (claude.ai and desktop)

1. Open **Customize → Connectors**, click **+ Add**, then **Add custom connector**.
2. Name it YoodaAI, paste `https://app.yoodaai.pro/api/mcp` and click **Continue**. Under **OAuth client**, choose **Register automatically**, then **Add**.
3. Sign in with your YoodaAI account and click **Allow**.
4. In a chat, open **+ → Connectors** and make sure YoodaAI is on.

### ChatGPT

1. On chatgpt.com, go to **Plugins**. Adding your own MCP server depends on your plan; on a work account your admin may need to allow it.
2. Click **+**, choose **Add custom MCP server**, name it YoodaAI, paste the server URL and pick **OAuth**. Accept the warning, click **Create as a plugin** and install it.
3. Sign in with your YoodaAI account and click **Allow**. In a chat, type **@** and pick YoodaAI.

### Claude Code

```bash
claude mcp add --transport http yoodaai https://app.yoodaai.pro/api/mcp
```

Then run `/mcp` in Claude Code and sign in.

### Codex

```bash
codex mcp add yoodaai --url https://app.yoodaai.pro/api/mcp
codex mcp login yoodaai
```

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "yoodaai": { "url": "https://app.yoodaai.pro/api/mcp" }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "yoodaai": { "type": "http", "url": "https://app.yoodaai.pro/api/mcp" }
  }
}
```

### Grok, Le Chat and other apps with custom connectors

Add a custom MCP connector with the server URL above and sign in when asked. In Grok that's grok.com/connectors; in Mistral Le Chat, an admin adds it under Connectors → Custom MCP.

### OpenClaw and other agents with skills

The [`skills/yoodaai`](skills/yoodaai/SKILL.md) skill tells the agent how to connect the server and use its tools.

## Privacy and support

- Privacy policy: https://www.yoodaai.pro/legal/privacy-policy (see "Connected AI apps (MCP)")
- Terms: https://www.yoodaai.pro/legal/terms
- Disconnect an app any time in YoodaAI under Settings → Security → Connected AI apps
- Support: hi@yoodaai.pro

## License

The contents of this repository (docs and listing metadata) are MIT licensed. The YoodaAI service is proprietary.
