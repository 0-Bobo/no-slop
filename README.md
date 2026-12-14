# no-slop

four opencode skills that keep agent-written code and ui from turning into
slop. built on lauren tan's [all code is slop](https://youtu.be/O_zcc6Xl12g)
and her [prompt library](https://poteto.fyi/en/prompts/).

the short version: your codebase is the agent's biggest input, and agents copy
whatever is already there. a rule written in prose is a suggestion. a check
written in code is a wall. these skills build walls.

## skills

### [no-slop](skills/no-slop/SKILL.md)

the method. every correction becomes a deterministic check: a lint rule, a
preflight guard, a property test. verification runs before anything counts as
done. prose is the last resort, not the first. comes with a bootstrap playbook
for existing projects and 12 words that each compress one quality ask into one
instruction.

### [tone](skills/tone/SKILL.md)

the house voice. dry, declarative, confident: one idea per sentence, no
hedging, no intensifiers, no marketing adjectives, no throat-clearing. a tell
list of machine-prose markers, three ordered passes (cut, ground, read-aloud),
and before/after pairs in `references/voice.md`. pairs with no-slop: no-slop
decides what prose survives; tone decides how the survivors sound.

### [apple-terminal-style](skills/apple-terminal-style/SKILL.md)

a dark, flat, terminal-inspired design system for web apps, desktop apps, or
plain notes. near-black panels, geist type, traffic-light chrome, one corner
radius (6px), four status colors. exact tokens in the skill, so agents copy
values instead of inventing them. status is always color plus a label, never
color alone.

### [be-delusional](skills/be-delusional/SKILL.md)

the escalator. takes a tame ask, names the ceiling it was settling for, and
rewrites it at 10x to 100x: metric leap, radical subtraction, total
systematization, or formal proof. every rewrite locks to a hard invariant and
a proof bar, then stops before executing. pairs with no-slop: the project's
one check command is the proof bar.

## install

point opencode at this repo and git pull keeps everything fresh:

```jsonc
// ~/.config/opencode/opencode.json (global) or <project>/.opencode/opencode.json
{
  "skills": [
    "C:\\Projects\\no-slop\\skills"
  ]
}
```

or copy one skill:

```sh
git clone https://github.com/0-Bobo/no-slop
cp -r no-slop/skills/no-slop ~/.config/opencode/skills/
```

## commands

[commands/apple-review.md](commands/apple-review.md) reviews code against
apple-terminal-style: violations with file:line and the exact token to use.
reads first, edits only when asked. copy it to
`~/.config/opencode/commands/`.

## the rules this repo follows

1. every correction becomes a check. fix the same mistake twice, the third fix
   is a script.
2. skills carry method and judgment. anything deterministic lives in code.
3. status colors never travel alone; they carry a label.

thanks to [lauren tan](https://x.com/poteto) for the talk that shaped this.
geist is vercel's font.
