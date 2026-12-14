# no-slop

skills i use to keep agent-written code and ui from turning into slop. built on lauren tan's [all code is slop](https://youtu.be/O_zcc6Xl12g) method and her [prompt library](https://poteto.fyi/en/prompts/).

the short version: your codebase is the agent's biggest input, and agents copy whatever is already there. every rule written in prose is a suggestion; every check written in code is a wall. so these skills mostly tell the agent to *build the wall*, not to behave nicely.

## skills

### [no-slop](skills/no-slop/SKILL.md)
the method as a skill. when a correction happens twice, the third fix is a deterministic check: a lint rule, a preflight script, a property test. verification runs before anything counts as done, and prose rules are the last resort, not the first. includes a reference for wiring checks into an existing python project and a vocabulary of 12 words that each map to one concrete move.

### [apple-terminal-style](skills/apple-terminal-style/SKILL.md)
a dark, flat, terminal-inspired design system for web apps, desktop apps, or plain notes: near-black panels, geist type, traffic-light chrome, one corner radius (6px), four status colors. status is always color plus a label, never color alone. exact tokens in the skill, no invented values.

## install

opencode reads skills from any directory listed under `skills` in its config. pointing at this repo means `git pull` updates everything:

```jsonc
// ~/.config/opencode/opencode.json  (global) or <project>/.opencode/opencode.json
{
  "skills": [
    "C:\\Projects\\no-slop\\skills" // clone anywhere, point at <repo>/skills
  ]
}
```

or copy one skill:

```
git clone https://github.com/0-Bobo/no-slop
cp -r no-slop/skills/no-slop ~/.config/opencode/skills/
```

## commands

[commands/apple-review.md](commands/apple-review.md) reviews code against the apple-terminal-style system. copy it to `~/.config/opencode/commands/`, then:

```
/apple-review src/components
```

it reports violations with file:line and the exact token to use instead. it reads first, edits only when asked.

## the rules this repo follows

1. every correction becomes a check. if the same mistake gets fixed twice, the third fix is a script.
2. skills carry method and judgment. anything deterministic lives in code.
3. status colors never travel alone; they always carry a label.

thanks to [lauren tan](https://x.com/poteto) for the talk that shaped this. geist is vercel's font.
