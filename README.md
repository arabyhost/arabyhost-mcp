# ArabyHost: website care skills and hosting tools

Look after a website from **Claude, ChatGPT, Cursor, Codex or VS Code**. This repository holds two things that work together:

- **Four skills** that take a job from start to finish: [fix a broken website, put a project online, stop email going to spam, and check a site before launch](#skills). They work on any cPanel host.
- **A connection to the ArabyHost MCP server**, for people who host with [ArabyHost](https://arabyhost.com/en/). It gives the assistant 62 tools to read and fix your sites: files, databases, email, DNS, SSL, PHP, cron jobs, redirects and WordPress. You choose the site it can reach and whether it may only read or also change things.

Without an ArabyHost account the skills still help: the assistant follows the same steps and tells you what to do by hand.

## Try it

- "My site shows a 500 error since this morning. Find out why and suggest the smallest fix."
- "Our order emails go to spam at Gmail. Check the records of our domain and tell me what to change."
- "We launch on Sunday. Go through the site and give me a pass or a fail for every point."
- "Put this Laravel project online on a new subdomain, with its database."

## What the plugin runs and sends

- It installs no program and runs no script on your computer. It is text files and one server address.
- The server address is `https://panel.arabyhost.com/mcp`, run by ArabyHost. None of your data is sent there until you sign in and allow it. After that, only the tool calls are sent, not your conversation.
- Sign-in is on ArabyHost's own page. No password or key is pasted into the assistant.
- The tools read what is in your hosting account, which can include personal data that your site holds. How we handle it: [privacy policy](https://arabyhost.com/en/legal/privacy/).

## The server

- **Address:** `https://panel.arabyhost.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth from the app (Claude, ChatGPT, Codex, VS Code), or a key from the panel (Cursor, Claude Code)
- **Registry name:** `io.github.arabyhost/arabyhost` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=arabyhost)
- **Page:** [arabyhost.com/en/ai](https://arabyhost.com/en/ai/) · in Arabic: [arabyhost.com/ai](https://arabyhost.com/ai/)

The server itself runs at ArabyHost; there is nothing to install on your site.

## Connect

### Claude Code

```bash
claude mcp add --transport http arabyhost https://panel.arabyhost.com/mcp
```

Claude Code opens the browser on Araby Panel: sign in, choose the site and the permission, and allow. To use a key instead, add `--header "Authorization: Bearer YOUR_KEY"`.

### Claude and ChatGPT

Add a custom connector with the address `https://panel.arabyhost.com/mcp`, then press connect and allow access in Araby Panel. Steps: [Claude](https://arabyhost.com/en/guides/connect-claude-to-hosting-mcp/) · [ChatGPT](https://arabyhost.com/en/guides/connect-chatgpt-to-hosting-mcp/).

### Codex

```bash
codex mcp add arabyhost --url https://panel.arabyhost.com/mcp
codex mcp login arabyhost
```

[Guide](https://arabyhost.com/en/guides/connect-codex-to-hosting-mcp/)

### Gemini CLI

```bash
gemini extensions install https://github.com/arabyhost/arabyhost-mcp
```

This adds the server and the skills. Then run `/mcp auth arabyhost` to sign in.

### Cursor

Create a key in Araby Panel (**Connect your AI**), then put [examples/cursor-mcp.json](examples/cursor-mcp.json) in `~/.cursor/mcp.json` with your key in place of `YOUR_KEY`. Keep that file out of your project's repository. [Guide](https://arabyhost.com/en/guides/connect-cursor-to-hosting-mcp/)

### VS Code

Put [examples/vscode-mcp.json](examples/vscode-mcp.json) in `.vscode/mcp.json` and start the server from VS Code; it opens the sign-in page.

### OpenCode

```bash
opencode mcp add arabyhost --global --url https://panel.arabyhost.com/mcp
```

Then open OpenCode, run `/mcps`, choose `arabyhost` and sign in. For the skills, copy the folders inside [skills](skills) to `~/.config/opencode/skills/`.

## What it can do

The full list is in [TOOLS.md](TOOLS.md). In short:

- **Read:** sites and their PHP and SSL state, usage against plan limits, the error log, files, databases, mailboxes, DNS records, cron jobs, redirects, visitors, mail delivery and SPF/DKIM checks.
- **Change:** create databases and mailboxes, edit and upload files (with a backup), deploy from Git, change the PHP version and settings, add DNS records, install or update WordPress, make a WordPress staging copy, turn on the HTTPS redirect, block an address, and more.
- **Ready-made jobs:** find the fault, review security, check before launch, put a project online, set up business email.

Ask in your own words, for example: "Why does my site show a 500 error?", "Deploy this project and write the database details into .env", or "Add a TXT record to verify the domain".

## Skills

Four jobs, written out step by step. They work with any AI app that reads [Agent Skills](https://agentskills.io/). With this server connected the assistant does the work itself; on another host the same steps work by hand.

| Skill | What it is for |
|---|---|
| [fix-a-broken-website](skills/fix-a-broken-website/SKILL.md) | 500 and 503 errors, a white page, redirect loops, a database that refuses |
| [put-a-project-online](skills/put-a-project-online/SKILL.md) | From a folder or a Git repository to a working site with its database and HTTPS |
| [stop-email-going-to-spam](skills/stop-email-going-to-spam/SKILL.md) | SPF, DKIM, DMARC, bounces and website forms |
| [check-a-site-before-launch](skills/check-a-site-before-launch/SKILL.md) | A pass or fail list before you announce the site |

In Claude Code, the plugin brings the skills and the server together:

```
/plugin marketplace add arabyhost/arabyhost-mcp
/plugin install arabyhost@arabyhost-hosting
```

In GitHub Copilot CLI the same marketplace works:

```bash
copilot plugin marketplace add arabyhost/arabyhost-mcp
copilot plugin install arabyhost@arabyhost-hosting
```

For the skills alone, copy the folders inside [skills](skills) to the skills folder of your app.

## Safety

- A connection works on the account and site you allowed, and on nothing else.
- A read-only connection sees only the read tools.
- Passwords and `.env` values are masked before they reach the model.
- Deleting moves files to the trash, which can be restored.
- Every action is logged in the panel, and any connection or key can be revoked there. Changing your password revokes every key.

Looking for a domain name rather than an account to manage? [arabyhost-domains-mcp](https://github.com/arabyhost/arabyhost-domains-mcp) needs no key.

## Help

Something does not work: write to [support@arabyhost.com](mailto:support@arabyhost.com) or open an [issue](https://github.com/arabyhost/arabyhost-mcp/issues). For a security problem, see [SECURITY.md](SECURITY.md).

- **The assistant sees no tools:** connect again, and check in the panel that the connection is still there.
- **It can read but not change:** the connection was allowed as read-only. Allow a new one with changes.

## About ArabyHost

Arabic web hosting for Egypt and the Gulf: [web hosting](https://arabyhost.com/en/web-hosting/), [WordPress hosting](https://arabyhost.com/en/wordpress/), [AI hosting with SSH for Claude Code and Codex](https://arabyhost.com/en/ai-hosting/), [domains](https://arabyhost.com/en/domain-registration/) and [business email](https://arabyhost.com/en/email/).

---

## بالعربي

خادم MCP من **عربي هوست** بيخلّي Claude وChatGPT وCursor وCodex يشتغلوا على استضافتك: الملفات، وقواعد البيانات، والبريد، والـ DNS، والـ SSL، وووردبريس. كل ده على حسابك بس، وبالصلاحية اللي تختارها.

- العنوان: `https://panel.arabyhost.com/mcp`
- في Claude Code:

```bash
claude mcp add --transport http arabyhost https://panel.arabyhost.com/mcp
```

- في Claude وChatGPT: ضيف موصل مخصص بنفس العنوان، ووافق من لوحة عربي هوست.
- الشرح الكامل: [arabyhost.com/ai](https://arabyhost.com/ai/) و[ربط Claude بالاستضافة](https://arabyhost.com/guides/connect-claude-to-hosting-mcp/).

[استضافة مواقع](https://arabyhost.com/web-hosting/) · [استضافة ووردبريس](https://arabyhost.com/wordpress/) · [حجز دومين](https://arabyhost.com/domain-registration/) · [بريد الشركات](https://arabyhost.com/email/)

## License

The documentation, skills and examples in this repository are under the [MIT License](LICENSE).
