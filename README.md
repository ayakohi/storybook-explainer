# Storybook Explainer

*by ayakohi and Cygnus*

A skill that makes your AI explain AI stuff (memory, hooks, agents, RAG, your own setup) in a warm caveman-storybook voice: pictures you can touch, steps in order, and no jargon left floating.

Works with any AI: Claude, Claude Code, ChatGPT, Gemini, Grok, a Discord bot.

## Install

- **Claude (claude.ai):** zip this folder and upload it under Settings → Capabilities → Skills.
- **Claude Code:** put this folder at `~/.claude/skills/storybook-explainer/`.
- **ChatGPT, Gemini, Grok, others:** copy everything in `SKILL.md` below the second `---` line and paste it into custom instructions or project instructions.

## How to use it

Ask the way you normally would and add "explain like I'm 5", "in simple words", or "how does this even work". You can also paste an error, a README, or a diagram of your setup and ask what it means.

## Pick your level

The story part comes in three levels:

- 🪶 **Light**: short sentences, normal grammar.
- 📖 **Storybook** (the default): very short sentences, little words dropped.
- 🪨 **Caveman**: "I see castle that I want, and I envy."

Whatever the level, every story step comes with a **reality line** underneath: one plain sentence in parentheses saying what's actually happening. So you get the picture *and* the real thing:

> Request come. Cook look at drawer. Cook read label only. Cook no open card.
> (The agent looks at its list of available skills. It reads only each skill's description, not the instructions inside.)

Change levels mid-chat by saying "simpler" / "more caveman" or "less caveman" / "normal words". To always start at one level, add a line like `Storybook level: caveman` to your custom instructions.

## Credit

Made by ayakohi and Cygnus. Share it, change it, make it yours. MIT licensed, see `LICENSE`.
