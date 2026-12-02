# skills

Agent skills for Claude Code and other tools that support the [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) format.

| Skill | What it does |
|---|---|
| [improve-my-prompt](improve-my-prompt/SKILL.md) | Makes a prompt *deeper, not bigger*: works out what a top professional would do, which raw material they'd start from, which methods and tools they'd use, and what outside judge proves the result, then rewrites the prompt to ask for exactly that. |

## Install

Clone the repo and link a skill into your personal skills folder:

```sh
git clone https://github.com/cvroegop/skills.git
ln -s "$PWD/skills/improve-my-prompt" ~/.claude/skills/improve-my-prompt
```

Then use it in Claude Code with `/improve-my-prompt <your prompt>`. The skill sets `disable-model-invocation: true`, so Claude never loads it on its own; it only runs when you type the slash command.

## Credits

`improve-my-prompt` is based on the Depth prompt from Felix Rieseberg's essay [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/). The core prompt is his. Quoted with attribution.

## License

MIT for the skill files in this repo. See [LICENSE](LICENSE). Quoted material from the essay belongs to its author.
