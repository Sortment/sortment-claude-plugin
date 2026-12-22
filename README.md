# Sortment plugin for Claude

Build audiences, email templates and campaign drafts in [Sortment](https://sortment.com) by asking Claude. One install adds the Sortment connector and the skills that teach Claude to use it well. Works in Claude Code and Claude Cowork.

Everything Claude creates is saved as a **draft**. It can't send, schedule or launch anything: you review and do that in Sortment.

## Install

**Claude Code**

```
/plugin marketplace add Sortment/sortment-claude-plugin
/plugin install sortment@sortment
```

Then type `/mcp`, choose the Sortment server and authenticate. Sign in to Sortment in the browser, pick your workspace and click **Allow**.

**Claude Cowork**

Add this repository as a marketplace (`Sortment/sortment-claude-plugin`), install **Sortment**, then connect Sortment under **Connectors**.

You need a Sortment account. What Claude can see and do follows your own Sortment role.

## Skills

Claude picks the right one from what you ask.

| Skill | Try asking |
| --- | --- |
| `build-audience` | "Build me an audience of users who bought twice" |
| `email-template` | "Write a win-back email with 15% off and save it as a template" |
| `campaign-draft` | "Set up a campaign to announce our new plan to paid users" |
| `analytics-question` | "What share of our users haven't been active in 30 days?" |
| `campaign-review` | "Check the spring sale campaign before I launch it" |

In Claude Code you can also call one directly, such as `/sortment:build-audience`.

## Good to know

- **Some tools depend on your data connection.** Where campaign drafts aren't available yet, Claude prepares the audience and the email, and you join them into a campaign in Sortment.
- **Unsubscribe links** have to be added in the Sortment editor for emails Claude drafts. Claude gives you the exact addresses. Don't send without them.
- **Opt-outs are the exception to drafts.** If you ask Claude to unsubscribe a list of people, that takes effect at once.

## More than one workspace

The plugin's connection covers one workspace: the one you pick when you sign in. To switch, clear the Sortment authentication in `/mcp` and sign in again.

If Sortment shows an address for your workspace under **Settings → Sortment AI → MCP**, you can connect several side by side. Add each as its own server, and the skills work with all of them:

```
claude mcp add --transport http --scope user sortment-<name> <workspace address>
```

## Privacy and support

The connector sends your requests to `https://mcp.sortment.com/mcp`. The plugin holds no keys and runs no code on your computer. See the [privacy policy](https://docs.sortment.com/data-and-security/privacy-policy) and [how it works](https://sortment.com/ai-assistants), or write to support@sortment.com.
