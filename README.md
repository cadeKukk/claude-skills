# claude-skills

Skills I use with [Claude Code](https://code.claude.com/docs/en/overview), shared from my video on building iOS apps with AI agents. More of my work is at [cadekukk.com](https://cadekukk.com).

A skill is a folder with a `SKILL.md` file inside. Claude Code reads it, and you run it by typing a slash and the skill's name, like `/unslop`. The official guide is [Extend Claude with skills](https://code.claude.com/docs/en/skills).

| Skill | What it does |
| --- | --- |
| [`unslop`](unslop/SKILL.md) | Edits writing to remove AI tells (puffery, filler, em dashes, chatbot phrases, vague attributions) and puts a human voice back in. |
| [`skill-template`](skill-template/SKILL.md) | A commented starter file for writing your own skill. |

## Install

Skills in `~/.claude/skills/` work in every project on your machine. Skills in a project's `.claude/skills/` folder only work in that project, and you can commit them so your team gets them too.

```sh
git clone https://github.com/cadeKukk/claude-skills.git
mkdir -p ~/.claude/skills
cp -R claude-skills/unslop ~/.claude/skills/
```

Then type `/` in Claude Code and check that `unslop` shows up in the list. Claude Code picks up new skills without a restart. If you just created the `~/.claude/skills` folder for the first time, run `/reload-skills` once.

## Using unslop

Add `/unslop` to the end of a prompt, the way I did at 7:40 in the video:

```text
I want you to make a SwiftUI native Apple iOS app that ... like Duolingo. /unslop
```

You can also run it on its own after Claude has written something (`/unslop`) to clean up that text.

It's set to `disable-model-invocation: true`, so Claude never loads it on its own. It runs only when you type it.

## Make your own

1. Copy the template into your skills folder under a new name. The folder name becomes the command.

   ```sh
   cp -R claude-skills/skill-template ~/.claude/skills/my-skill
   ```

2. Open `~/.claude/skills/my-skill/SKILL.md`. Set `name` to match the folder, write a one-line `description`, and replace the instructions with your own steps.
3. Type `/my-skill` in Claude Code.

Keep the file to the steps you want Claude to follow. Long background reading makes a skill slower and less consistent. The template's comments explain each field, and the [frontmatter reference](https://code.claude.com/docs/en/skills) lists the rest.

## Credits

`unslop` is my adaptation of [humanizer](https://github.com/blader/humanizer) by Siqi Chen (MIT license, copy in [`unslop/humanizer-LICENSE.txt`](unslop/humanizer-LICENSE.txt)). Humanizer is based on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide. I added the jargon and plain-speech sections and stricter punctuation rules.

## License

MIT. See [LICENSE](LICENSE).
