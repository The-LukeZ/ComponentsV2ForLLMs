# Discord: Message Components V2 (for LLMs)

> [!WARNING]
> **This repository is deprecated and no longer maintained.**
> Use [discord-docs-mcp](https://github.com/The-LukeZ/discord-docs-mcp) instead: an MCP server that gives AI assistants access to the whole Discord developer documentation, including Components V2, refreshed daily.
>
> Endpoint: `https://bugcord-mcp.dev/mcp` (no sign-in, no API key)
>
> Claude Code:
>
> ```bash
> claude mcp add --transport http discord-docs https://bugcord-mcp.dev/mcp
> ```
>
> Setup for other clients is in the [discord-docs-mcp README](https://github.com/The-LukeZ/discord-docs-mcp#connect).

> _State: 2026-08-12_

This repository contains a markdown documentation file [`docs.md`](/docs.md) designed for use with LLMs.

The goal is to provide a clear, structured reference for Discord's Message Components V2, making it easy for LLMs to answer questions or generate Components V2 JSON.

The source was the Components Reference documentation provided by Discord [here](https://github.com/discord/discord-api-docs/blob/main/developers/components/reference.mdx).
I just stripped it down to the essentials.

## Features

- **LLM-friendly format:** Optimized for parsing and understanding by AI models.
- **Comprehensive coverage:** Includes details on all message components V2, without unnecessary details.
- **Easy integration:** Simply provide [`docs.md`](/docs.md) as input to your LLM for enhanced Discord bot development support.

## Usage

1. Download the [`docs.md`](/docs.md) file.
2. Use the file as a reference or input for your LLM-powered tools.

   You can also give it the raw link [here](https://raw.githubusercontent.com/The-LukeZ/ComponentsV2ForLLMs/main/docs.md).

3. Get help with anything components V2 related.

## Contributing

Contributions are welcome! Please open issues or pull requests to suggest improvements or updates to the documentation.

## License

MIT - see [LICENSE](LICENSE) for details. Do whatever you want with the code, but don't blame me if it breaks something.

---

## AI Guides

<details>
    <summary>Google Gemini</summary>

1. **Create a Gem**: Go to Gemini, and start a new Gem.
2. **Upload the file as knowledge**: Add [`docs.md`](./docs.md) to your Gem’s knowledge base.
3. **Add a single line of instructions**: "You are assisting the user with Components V2. Use the documentation."
4. **Start chatting**: Gemini anything about Message Components V2 - get instant answers or JSON examples!

</details>

<details>
    <summary>Claude Web</summary>

1. Download [`SKILL.md`](./SKILL.md).
2. Go to [claude.ai → Customize → Skills](https://claude.ai/customize/skills)
3. Make sure Code Execution is enabled under [Settings → Capabilities](https://claude.ai/settings/capabilities)
4. Create a new Skill:
   ![Create Claude Skill](assets/create-claude-skill.png)

</details>

<details>
    <summary>Claude Code</summary>

Since this is only a skill and not a plugin of some sort, you have to add it by downloading the file and adding it to the global `~/.claude/skills/` directory.  
Below is the command that does this for you.

```bash
mkdir -p ~/.claude/skills/discord-components-v2 && \
curl -sL https://raw.githubusercontent.com/The-LukeZ/ComponentsV2ForLLMs/main/SKILL.md \
  -o ~/.claude/skills/discord-components-v2/SKILL.md
```

</details>

---

> [!NOTE]
> This repository is not affiliated with Discord. Use at your own risk.
>
> You're encouraged to contribute to the documentation and add more tutorials on how to use the file with other AIs and make it better!
