# Agent Desk

A Windows desktop app for the **Command Code CLI**: chats with tool cards and diffs, usage and context meters, accounts per chat, sub-agents and a team of agents.

This repository holds only the **installers** (see [Releases](../../releases)). Agent Desk updates itself from here.

## Install

1. Download `Agent Desk Setup x.y.z.exe` from the newest release and run it.
   - The app is not code-signed. If Windows says "Windows protected your PC", click **More info → Run anyway**.
2. On the first start Agent Desk checks your PC. If Node.js, Command Code or Git is missing, it downloads them from the official sites (nodejs.org, npm, Git for Windows) into its own folder. No admin rights needed. This takes a few minutes once.
3. Click **Sign in with Command Code**. Your browser opens the Command Code sign-in page.
4. Open a project folder and start a chat.

## Rules

- **Use your own Command Code account.** Command Code allows **one account per person**. Sharing a login or using extra accounts to get more usage can get the account banned for life.
- Agent Desk uses only official Command Code features (its CLI, its ACP mode and its mod API).
- Agent Desk is not made by Command Code.

## Licenses

Third-party licenses are in `THIRD-PARTY-NOTICES.txt` inside the installed app (`resources\app.asar` → `dist`). The team feature uses ideas and two prompts from [Pirun](https://github.com/SinaYa/Pirun) (MIT).
