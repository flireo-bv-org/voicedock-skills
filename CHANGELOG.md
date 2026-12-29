# Changelog

## 1.2.0

- Connecting the user's own phone system (3CX, FreePBX, Asterisk, Yeastar and others) or a number at Voys: when to choose it, what to check first, what the user does in the dashboard, and what the assistant needs for outbound calls and transfers.
- The transfer tool works on incoming calls only; the skills now say so.

## 1.1.7

- Correction: an unknown model or voice name on an assistant is not refused on save; the call is rejected when it starts. The skills now say where the valid names are listed and to test after a change.
- The skills ask for a recording notice in the greeting, next to the AI notice, when other people call the assistant.

## 1.1.6

- Skills no longer point to `listVoices`, which is deprecated and returns an empty list. They say where voices are set per provider, and to place a test call after a voice change, because an unsupported voice makes the call fail.

## 1.1.5

- Also packaged for the ChatGPT and Codex plugin directory (`voicedock-openai-plugin.zip`, built from the same skills).

- Setting a SIP trunk, WhatsApp calling or your own provider API keys now happens outside the conversation: the connector no longer takes those secrets. The skill says where to do it in the dashboard, and which docs page covers doing it through the API yourself.

## 1.1.4

- Skills no longer tell Claude to fetch instructions from the docs site; voices come from `listVoices` and an unknown model name is refused with the valid list. Doc links stay as reading for the user.

## 1.1.3

- The plugin now lives in its own folder, `plugins/voicedock`. Installing from the marketplace works as before.
- Adding and testing your own MCP servers is done in the VoiceDock dashboard; the connector no longer offers those tools.

## 1.1.2

- The plugin now works only through the VoiceDock MCP server with OAuth sign-in. Skills no longer point to other endpoints or to API keys; actions that need them (outbound calls, live call control, campaigns, starting Arena runs) are done in the VoiceDock dashboard.
- The description says which services the plugin connects to and what it sends.

## 1.1.1

- `voicedock-whitelabel-partners`: how to handle the block with the customer's own frequently asked questions in the system prompt (leave it as it is; it is rebuilt from the customer's list on every save).

## 1.1.0

- New skill `voicedock-whitelabel-partners`: whitelabel partners now reach their customers' organisations through the connector. The skill covers finding the right customer organisation, passing `organization_id` on every call, copying a proven assistant from your own organisation, and what stays in the dashboard (creating customers, invites, numbers, billing).

## 1.0.1

- Each release now has a ready-to-upload `voicedock-plugin.zip` for Claude (web and desktop). The newest is always at https://github.com/flireo-bv-org/voicedock-skills/releases/latest/download/voicedock-plugin.zip
- README: install by uploading the zip.

## 1.0.0

- First release: the VoiceDock MCP server plus five skills (build a voice assistant, prompting per model with receptionist and webshop templates, model choice, tools and transfers, testing and review).
