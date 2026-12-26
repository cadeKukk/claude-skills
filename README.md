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

Then type `/` in Claude Code and check that `unslop` shows up in the list. Claude Code watches the skills folders and picks up new skills without a restart. If a new skill doesn't appear, run `/reload-skills`.

### Update or remove

`cp` makes a separate copy, so a later `git pull` doesn't change the installed skill. From the folder you cloned into, pull and copy again (this overwrites any edits you made to the installed copy):

```sh
git -C claude-skills pull
cp -R claude-skills/unslop ~/.claude/skills/
```

Or link the folder instead of copying it, and `git pull` is enough from then on. Remove the installed copy first if you have one:

```sh
ln -s "$PWD/claude-skills/unslop" ~/.claude/skills/unslop
```

To remove the skill, delete `~/.claude/skills/unslop`.

## How Claude Code runs a skill

```mermaid
flowchart TD
    F["SKILL.md<br/>frontmatter + instructions"] --> M{"disable-model-invocation: true?"}
    M -- "no" --> D["Claude sees the name and description<br/>in every session"]
    M -- "yes, like unslop" --> H["Claude doesn't see it<br/>unless your message names it"]
    D --> A["Claude decides the skill fits<br/>what you asked"]
    S["You start a message with /name"] --> R
    P["You write /name after plain text"] --> J["Claude may run it while it answers,<br/>judging from your wording"]
    A --> R
    J --> R
    R["Claude Code reads SKILL.md and puts what you<br/>typed after the name into $ARGUMENTS"] --> C["The instructions enter the conversation as one message<br/>and stay for later turns. The file isn't read again."]
```

Until a skill runs, it costs at most its name and description. Once it runs, the whole file sits in the conversation, and if the conversation gets compacted, Claude Code keeps at most the first 5,000 tokens of it, so put the steps that matter most near the top.

## Using unslop

Start a message with `/unslop` and Claude Code runs it right away. Type it on its own after Claude has written something to clean up that text, or paste the text after the name. unslop's file has no `$ARGUMENTS` placeholder, so Claude Code adds whatever follows the name to the end of the instructions as `ARGUMENTS: <your text>`.

In the video (7:40) I put it at the end of a prompt instead:

```text
I want you to make a SwiftUI native Apple iOS app that ... like Duolingo. /unslop
```

Written after plain text, the name doesn't run the skill directly. It gives Claude permission to run it while answering that message, and Claude judges from your wording whether you asked it to. Start the message with `/unslop` when you want it to run for certain.

It's set to `disable-model-invocation: true`, so Claude never loads it unless your message names it.

### What it changes

The skill lists 31 patterns in seven groups (content, language, style, communication artifacts, filler, jargon and plain speech). A few of its own examples:

| Pattern (rule number in [`SKILL.md`](unslop/SKILL.md)) | Before | After |
| --- | --- | --- |
| Fancy ways to say "is" (8) | "serves as", "stands as", "boasts" | "is" or "has" |
| Filler phrases (23) | "In order to", "Due to the fact that" | "To", "Because" |
| Filler phrases (23) | "It is important to note that" | deleted |
| Excessive hedging (24) | "could potentially possibly be argued that it might" | "may" |
| Vague attributions (5) | "Experts believe" | the named source, or deleted |
| Active voice (29) | "queries are validated" | "the compiler validates queries" |
| Em dash overuse (13) | an em dash | a period or a comma |
| Prefer the plain word (31) | "utilize", "facilitate", "numerous" | "use", "help", "many" |

After the rewrite it asks itself what still makes the text read as AI-written and fixes that too.

## Make your own

1. Copy the template into your skills folder under a new name. The folder name becomes the command.

   ```sh
   cp -R claude-skills/skill-template ~/.claude/skills/my-skill
   ```

2. Open `~/.claude/skills/my-skill/SKILL.md`. Set `name` to match the folder, write a one-line `description`, and replace the instructions with your own steps.
3. Type `/my-skill` in Claude Code.

Keep the file to the steps you want Claude to follow. Long background reading makes a skill slower and less consistent. The template's comments explain each field, and the [frontmatter reference](https://code.claude.com/docs/en/skills) lists the rest.

## Using these skills outside Claude Code

Both skills use frontmatter fields that only Claude Code reads: `disable-model-invocation` in both, and `argument-hint` in the template. Uploading a skill to claude.ai, the Skills API, and `package_skill.py` from [anthropics/skills](https://github.com/anthropics/skills) accept only `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools`, and stop with an error like this on anything else:

```text
Unexpected key(s) in SKILL.md frontmatter: argument-hint. Allowed properties are: allowed-tools, compatibility, description, license, metadata, name
```

Delete those lines before uploading. These commands do it on a copy, so the installed skill keeps them, and zip the result with the skill's folder at the top, which is the [layout claude.ai expects](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills):

```sh
mkdir -p upload
cp -R claude-skills/unslop upload/
sed -e '/^disable-model-invocation:/d' -e '/^argument-hint:/d' claude-skills/unslop/SKILL.md > upload/unslop/SKILL.md
(cd upload && zip -r unslop.zip unslop)
```

For your own skill, change `unslop` to its folder name. [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) shows where to upload `upload/unslop.zip` and which setting has to be on.

Without `disable-model-invocation`, Claude may load `unslop` on its own when the description fits, instead of only when you type it. The [frontmatter reference](https://code.claude.com/docs/en/skills) has the full list of which fields work where.

## Credits

`unslop` is my adaptation of [humanizer](https://github.com/blader/humanizer) by Siqi Chen (MIT license, copy in [`unslop/humanizer-LICENSE.txt`](unslop/humanizer-LICENSE.txt)). Humanizer is based on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide. I added the jargon and plain-speech sections and stricter punctuation rules.

## License

MIT. See [LICENSE](LICENSE).
