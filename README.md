<p align="center"><img src="assets/logo.png" alt="Webstory" width="88" height="88"></p>

# Webstory Skills

The official [Webstory](https://getwebstory.com/) skill helps your AI assistant turn an idea into a website people can swipe through, one full-screen reel at a time. Visitors follow the main chapters, explore details on side paths and take action when they're ready.

Use it for a single script, a set of 3D product renders, an interactive sales letter or a complete customer onboarding guide. You can start without a Webstory account.

## Install the skill

With Node.js installed, run this command and choose your assistant when prompted.

```sh
npx skills add WebStory-App/webstory-skills --skill webstory
```

### Download a skill

| Assistant | Installation |
| --- | --- |
| Claude | [Download the Claude ZIP](https://github.com/WebStory-App/webstory-skills/releases/latest/download/Webstory-Skill-Claude.zip) and [upload it as a skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude). |
| Gemini | [Download the Gemini ZIP](https://github.com/WebStory-App/webstory-skills/releases/latest/download/Webstory-Skill-Gemini.zip) and choose [Skills → Create → Upload](https://support.google.com/gemini/answer/18977944?hl=en). |
| Other compatible assistants | Copy the entire [webstory folder](skills/webstory), including `references/`, into the assistant's skills directory. |

The two downloads contain the same instructions with the folder layout each app expects. You can also [find the skill on Skills.sh](https://skills.sh/webstory-app/webstory-skills/webstory).

### Gemini CLI

```sh
gemini skills install https://github.com/WebStory-App/webstory-skills.git --path skills/webstory
```

### Install the Claude Code plugin

For both the skill and a connection to Webstory, run this command in a recent version of Claude Code.

```text
/plugin install webstory --marketplace WebStory-App/webstory-skills
```

If you already installed the skill separately, choose one installation to avoid duplicate instructions. Use `/mcp` to sign in when you want to work in your account.

## Try it

**Sell a product through a demonstration**

> Write a Webstory video sales letter for a desk lamp. Plan three portrait 3D renders that show the light changing from reading to drawing. Give shoppers a side path to compare finishes.

**Help someone who already bought it**

> Turn the attached instructions into a Webstory for the QR code on our packaging. Show the first successful setup, with troubleshooting beside each step. Flag any details the instructions leave unclear.

**Build a draft from existing photos**

> Use my Webstory Library to make a draft for the spring collection. Give each collection a chapter and each product a side reel. Leave it unpublished for review.

## Connect your workspace

For the third example, connect [Webstory MCP](https://github.com/WebStory-App/webstory-mcp) in an assistant that supports remote MCP. Use `https://webstoryapp.com/mcp`, sign in with Webstory and choose a workspace and permissions. Installing the skill alone gives the assistant no account access. Media generation depends on the creative tools available in your assistant.

## Inside the skill

The [main instructions](skills/webstory/SKILL.md) point your assistant to four guides as needed.

| Guide | What it covers |
| --- | --- |
| [Story patterns](skills/webstory/references/story-patterns.md) | Chapter maps, interactive sales letters, shops, services and post-purchase guides |
| [Production](skills/webstory/references/production.md) | Scripts, filming, 3D scenes, media specifications and phone layouts |
| [Creator guide](skills/webstory/references/creator-guide.md) | The editor, branding, forms, shopping, sharing and analytics |
| [Connected work](skills/webstory/references/connected-work.md) | Using the MCP tools to build, review and publish with permission |

[Product docs](https://docs.webstoryapp.com/) · [Live example](https://webstory.app/) · [Support](https://getwebstory.com/contact) · [Privacy](https://getwebstory.com/privacy) · [MIT license](LICENSE)
