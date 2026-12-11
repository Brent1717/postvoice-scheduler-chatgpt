# PostVoice Scheduler for ChatGPT and Codex

Find your connected social channels, reuse media, schedule posts, and check publishing status from the conversation. The plugin bundles a scheduling skill and an OAuth connection to PostVoice. PostVoice enforces workspace access and posting approvals.

## Connect in ChatGPT

For personal testing, open **Plugins**, select **Add custom MCP server**, and enter `https://app.postvoice.co/api/mcp` with OAuth. Sign in as a PostVoice workspace owner and select your workspace. This connects the server's tools for testing. The bundle adds the scheduling skill when installed as a plugin. [ChatGPT plugin quickstart](https://developers.openai.com/plugins/quickstart)

Try “Which social accounts are connected?” or “Show my upcoming scheduled posts.” Confirm the caption, channels, media, and local time before submitting a schedule. Approve any posts awaiting approval in PostVoice. Use the PostVoice web composer for TikTok scheduling.

## Data and access

ChatGPT sends inputs such as captions, selected account and media IDs, and schedule times to `https://app.postvoice.co/api/mcp`. PostVoice returns matching workspace data such as account names, media records, and post states. If you authorize a media upload or public URL import, PostVoice fetches the supplied file. Revoke the assistant connection in PostVoice workspace settings. [Privacy policy](https://app.postvoice.co/privacy) · [Support](https://app.postvoice.co/support)

## Directory submission

ZIP the contents of this directory with `.codex-plugin/plugin.json` and `.mcp.json` at the documented paths. Upload the ZIP in the OpenAI developer dashboard, verify the MCP domain, and connect and scan the server. The manifest supplies review scenarios. Run them with a dedicated review workspace and provide a walkthrough recording and reviewer access through the dashboard. [OpenAI submission guide](https://developers.openai.com/plugins/deploy/submission)
