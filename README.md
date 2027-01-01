# AppIn AI connector

The AppIn plugin for AI assistants. Your assistant turns the pages and documents of your shop into
knowledge files for your [AppIn](https://app-in.io) shop chatbot, checks them and uploads them.

- [What it does](#what-it-does)
- [What you need](#what-you-need)
- [Install in Claude Code](#install-in-claude-code) (terminal, and the **Code** tab of the Claude apps)
- [Install in the Claude chat](#install-in-the-claude-chat) (claude.ai, and the chat of the Claude apps)
- [Install in Codex](#install-in-codex)
- [Install in ChatGPT](#install-in-chatgpt)
- [Install in Gemini CLI](#install-in-gemini-cli)
- [Use](#use)
- [What the server checks](#what-the-server-checks)
- [Update](#update)
- [Problems](#problems)
- [Privacy, terms and support](#privacy-terms-and-support)
- [For maintainers](#for-maintainers)

## What it does

The plugin holds two things:

- **The AppIn MCP server** (`https://mcp.app-in.io/mcp`). It gives the assistant six tools:

  | Tool | What it does |
  |---|---|
  | `list-sites` | Lists your AppIn sites and says which of them keep knowledge files. |
  | `knowledge-guide` | Gives the rules and the file format for knowledge files. |
  | `check-knowledge-file` | Checks one file. It stores nothing. |
  | `upload-knowledge-file` | Uploads one checked file to a site. |
  | `list-knowledge-files` | Lists the knowledge files of a site and their status. |
  | `delete-knowledge-file` | Deletes one knowledge file for good. |

- **The skill `appin-knowledge`**. It tells the assistant the order of work: read the guide, prepare the
  files, check them, show them to you, upload them after your yes.

The rules for the files come from the server, so the assistant always works with the current rules.
An assistant without skills (for example a custom MCP server in ChatGPT) gets the same rules from the
`knowledge-guide` tool.

## What you need

- An AppIn account. You sign in once with it, in your browser.
- A site of the type **Chatbot** in that account. Other site types keep no knowledge files.
- The sources: pages of your shop (delivery, payment, returns, FAQ), documents, answers of your support team.

The assistant sees only the sites that your account can open in the AppIn panel.

## Install in Claude Code

This covers the `claude` command in a terminal and the **Code** tab of the Claude apps.

1. Add the marketplace:

   ```bash
   claude plugin marketplace add app-in-io/appin-ai-connector
   ```

2. Install the plugin:

   ```bash
   claude plugin install appin@appin
   ```

3. Sign in: run `/mcp` in a Claude Code session, select `plugin:appin:appin` and sign in with your AppIn account.

## Install in the Claude chat

This covers claude.ai and the chat of the Claude apps (not the **Code** tab).

With the plugin:

1. Open **Customize > Plugins**. Add the marketplace `app-in-io/appin-ai-connector` from GitHub.
2. Install **AppIn**.
3. On the **Connectors** tab of the plugin, connect the server `appin` and sign in.

Without the plugin, the server alone:

1. Open **Customize > Connectors** and add a custom connector.
2. Enter the address `https://mcp.app-in.io/mcp`.
3. Connect it and sign in with your AppIn account.

## Install in Codex

1. Add the marketplace:

   ```bash
   codex plugin marketplace add app-in-io/appin-ai-connector
   ```

2. Add the plugin:

   ```bash
   codex plugin add appin@appin
   ```

3. Sign in:

   ```bash
   codex mcp login appin
   ```

## Install in ChatGPT

For everyone, the server alone:

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins).
2. Select the plus button, then **Add custom MCP server**.
3. Enter a name (AppIn), a description and the address `https://mcp.app-in.io/mcp`.
4. Choose OAuth as the authentication and confirm.
5. Select **Create as a plugin** and review the six tools.
6. Install the plugin, sign in with your AppIn account and start a new chat. Select the plugin with `@`.

For Business, Enterprise and Edu workspaces, the whole plugin. A workspace admin adds it:

1. Open **Admin > Plugins > Add > Import marketplace**.
2. Enter `https://github.com/app-in-io/appin-ai-connector`.
3. Make **AppIn** available to the workspace.

Each member then installs the plugin and signs in to the `appin` server.

## Install in Gemini CLI

1. Install the extension. Run this in a terminal, not inside a Gemini CLI session:

   ```bash
   gemini extensions install https://github.com/app-in-io/appin-ai-connector
   ```

2. Start Gemini CLI and sign in:

   ```text
   /mcp auth appin
   ```

## Use

Ask in your own words. Examples:

- "Turn my delivery and returns pages into knowledge files for my shop chatbot."
- "Check this FAQ document and upload it to my chatbot."
- "List the knowledge files of my site and show the ones that failed."

The assistant shows you the files, or their titles and summaries when there are many, and waits for your yes before an upload. A file is in the chatbot when its status is `indexed`.
That takes about a minute.

## What the server checks

- **The format.** Each file is `.md` or `.txt` text with a short header: title, the link of the page, the
  language, a category and a summary. The server refuses a file without them.
- **Personal data.** The server looks for email addresses, phone numbers, social handles and payment card
  numbers in the text. It refuses a file that has one. The contacts that your shop publishes for its
  customers are accepted when the assistant lists them and you confirm them. A payment card number is never accepted.
- **Your sites only.** A tool works only on the sites of your account.
- **Deletes.** A delete needs the file name a second time, as a confirmation.

The server does not find names and home addresses. Read the files before you say yes.

## Update

- Claude Code:

  ```bash
  claude plugin marketplace update appin
  ```

  ```bash
  claude plugin update appin@appin
  ```

- Claude chat: in **Customize > Plugins**, select **Check for updates** for the marketplace.

- Codex:

  ```bash
  codex plugin marketplace upgrade appin
  ```

- Gemini CLI:

  ```bash
  gemini extensions update appin
  ```

## Problems

- **The sign-in page asks for an account that you do not have.** Create an AppIn account first, at
  [app-in.io](https://app-in.io).
- **`list-sites` says that a site keeps no knowledge files.** Only a site of the type "Chatbot" keeps them. The tool gives the reason.
- **An upload is refused.** The answer lists every problem. The assistant corrects the file and tries again.
- **The status of a file is `failed`.** `list-knowledge-files` says what to do. The AppIn panel shows the reason. Delete the file, correct it, upload it again.
- **"More than one site has the domain".** Give the assistant the site id from `list-sites`.

## Privacy, terms and support

- Privacy: <https://app-in.io/privacy>
- Terms: <https://app-in.io/terms>
- Support: <support@app-in.io>

The text of a file goes from your assistant to the AppIn server only when the assistant calls
`check-knowledge-file` or `upload-knowledge-file`.

## For maintainers

- The version is in three files: `.claude-plugin/plugin.json`, `plugin.json` and `gemini-extension.json`. Change all three.
- The icon is the PNG file in the folder `assets`: a square of 1024 px with a background that is not transparent. Three fields name it:
  `icon` in `.claude-plugin/plugin.json`, and `logo` and `composerIcon` in `plugin.json`.
- The server address is in three files: `.mcp.json`, `mcp.json` and `gemini-extension.json`.
- The OAuth addresses in `mcp.json` must equal the ones in
  `https://mcp.app-in.io/.well-known/oauth-authorization-server`.
- The skill must not name an AI product, and the listing texts must not name a price or another product.
- Check that every manifest is valid JSON before a release:

  ```bash
  for f in .claude-plugin/*.json .agents/plugins/*.json *.json .mcp.json; do python3 -m json.tool "$f" > /dev/null && echo "ok $f"; done
  ```
