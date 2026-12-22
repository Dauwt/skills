# Skills

Skills I use every day with coding agents. A skill is a folder of instructions that an agent reads when the work calls for it.
They follow the [Agent Skills](https://agentskills.io) format, so they work in Claude Code, Codex and other agents.

| Skill | Use it to |
|---|---|
| [design-rounds](design-rounds/SKILL.md) | Find a new look, or redesign an app, through rounds of mockups you review on realistic devices. Needs the [mockups](https://github.com/Dauwt/mockups) app |
| [initiative-handoff](initiative-handoff/SKILL.md) | Plan work that is too large for one session, agree on it, and let agents build it group by group and hand it over to each other |

They work alone, and together: design-rounds uses initiative-handoff to build a large redesign.

## Install

```sh
npx skills add Dauwt/skills                                # choose which ones
npx skills add Dauwt/skills --skill initiative-handoff     # just one
```

Or copy a skill's folder to where your agent looks for them. For Claude Code that is `~/.claude/skills/`.

Then ask for one by name, or describe the work and let the agent choose:

> Use design-rounds to explore a new look for the dashboard.

> Prepare an initiative to move this app from REST to GraphQL.

Read a skill before you install it. Your agent follows it with all the permissions it has.

## Contributing

Issues and pull requests are welcome, and only the maintainer merges. Say what the agent did, what you expected, and which
agent and model you used. For a larger change, open an issue first.

- `design-rounds` is maintained in [mockups](https://github.com/Dauwt/mockups/tree/main/skills), together with the commands
  it describes. Please propose changes to it there.
- A description only says when to use the skill, because that is all an agent sees before it opens it.
- Say each thing once, in plain words, and leave out what the agent can find out by itself.

By contributing you agree that your work is published under the [MIT licence](LICENSE).
