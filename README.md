# all ysws(s)

A Slack bot for maintaining a small Hack Club YSWS catalog and posting a generated YSWS roundup to a configured Slack channel.

## What it does

- Watches the owner DM configured in `.env`.
- Lets the owner ask an LLM agent to read or modify `ysws.json`.
- Can regenerate the Slack roundup in `messages.json` from `ysws.json`.
- Can delete and repost the configured channel messages when the agent calls the update tool.

## Setup

1. Install Python and Node.js.
2. Install dependencies:

```bash
pip install -r requirements.txt
npm install
```

3. Create `.env` from `.env.example`, or run the guided setup:

```bash
python scripts/selfhost.py
```

4. Start the bot:

```bash
python app.py
```

The Slack app should use Socket Mode. `manifest.json` contains the app manifest this repo expects.

## Important files

- `ysws.json`: editable YSWS catalog.
- `messages.json`: tracks the Slack message timestamps and generated message text.
- `prompts/agent.md`: owner-DM agent instructions.
- `prompts/generate.md`: newsletter generation prompt.
- `components/slack.py`: Slack event handlers.
- `components/generate.py`: LLM/tool loop.
- `components/slack_updatemessages.py`: channel message refresh logic.

## AI declaration

I mostly used `Minimax m2.7` with GitHub Copilot as the harness to generate these things.

- `prompts/agent.md` and `prompts/generate.md` are mostly AI generated, except little snippets out of pure frustration.
- `components/generate.py` is mostly not AI generated, except fixes for edge cases and making the tools clearer for the LLM to use.