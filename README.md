# all ysws(s)

A [#library](https://hackclub.enterprise.slack.com/archives/C078Q8PBD4G) type of bot found [here](https://hackclub.slack.com/archives/C0188CY57PZ/p1781969605263539)

## What it does

- Makes a crappy llm agent talk to its owner found in .env
- It can modify its own ysws.json
- Saves its own messages at `messages.json` for reposting and ast editing


## Setup

1. install python and nodejs
2. install dependencies:

```bash
pip install -r requirements.txt
npm install
```

3. create the `.env` from `.env.example` or use the guide:

```bash
python scripts/selfhost.py
```

4. start the bot:

```bash
python app.py
```
The slack bot uses socket mode
Use the `manifest.json` in the project root when making it
