# VoiceDock for Claude

A plugin that lets Claude build, test and improve phone and web voice assistants on [VoiceDock](https://voicedock.ai). It connects Claude to your VoiceDock account through the VoiceDock MCP server and adds skills with what we learned building voice assistants: how to prompt each voice model, which model to pick, how to make tools and transfers actually happen, and how to test before real callers do.

## Install

**Claude Code**

```
/plugin marketplace add flireo-bv-org/voicedock-skills
/plugin install voicedock@voicedock
```

Then run `/mcp` and sign in with your VoiceDock account.

**Claude (web and desktop)**

Two ways, both under **Customize → Plugins**:

- **Add marketplace** and paste `https://github.com/flireo-bv-org/voicedock-skills`, then install VoiceDock. New versions show up as updates.
- **Upload** the zip: download [voicedock-plugin.zip](https://github.com/flireo-bv-org/voicedock-skills/releases/latest/download/voicedock-plugin.zip) (always the newest release) and upload it. Upload a new zip to update.

Then connect the VoiceDock connector and sign in with your VoiceDock account. On a Team or Enterprise plan, an owner can add the plugin for the whole organisation.

**Other agents (Cursor, Codex, Gemini CLI)**

```bash
npx skills add flireo-bv-org/voicedock-skills
```

and add the MCP server `https://mcp.voicedock.ai/mcp` in your agent's MCP settings.

## What's inside

| Skill | What Claude can do with it |
|---|---|
| `voicedock-voice-assistant` | Build or change an assistant end to end: requirements, model, prompt, number, transfers, outcome, test |
| `voicedock-prompting` | Write a prompt for the model it runs on, with templates for a receptionist and a webshop customer service line |
| `voicedock-model-choice` | Pick pipeline or speech-to-speech, provider, voice and EU data residency |
| `voicedock-tools-and-transfers` | Transfers, ending the call, own tools, and where the outcome of a call goes |
| `voicedock-test-and-review` | Test with web calls and Arena, read calls back, and improve in small steps |
| `voicedock-whitelabel-partners` | For whitelabel partners: work in the right customer organisation, copy a proven assistant, and know what stays in the dashboard |

The MCP server is `https://mcp.voicedock.ai/mcp`. It signs in with your own VoiceDock account and only reaches the organisations you belong to. Actions that change your account are marked as such, so Claude can ask you before running them.

## Security and privacy

- The plugin contains only instructions (skills) and the address of the VoiceDock MCP server. It runs no code on your computer: no hooks, no scripts, no local servers.
- The MCP server uses OAuth: you sign in with your VoiceDock account in your browser. No API key is stored in the plugin or in your Claude settings.
- It connects only to VoiceDock's own MCP server (`mcp.voicedock.ai`) and reads public documentation on `doc.voicedock.ai`. It sends only the assistant configuration and the requests you ask for, to your own VoiceDock account.
- It reaches only the organisations your account belongs to, and every answer names the organisation it came from.
- Every tool is marked as reading or changing, so Claude can ask for your approval before it creates, changes or deletes anything. Calls that cost credits (test runs) are only started when you ask.
- Privacy policy: https://trust.voicedock.ai/legal/privacy-policy

## Updating and removing

- Claude Code: `/plugin` shows an update when a new version is out; enable auto-update for the `voicedock` marketplace if you want it automatically.
- Remove with `/plugin uninstall voicedock@voicedock`, or under Customize, Plugins in Claude. Your assistants and calls stay as they are.

## Support

Questions or a lesson that is missing: info@voicedock.ai, or open an issue in this repository.

## Documentation

- Docs: https://doc.voicedock.ai
- For agents: https://doc.voicedock.ai/llms.txt

## License

MIT
