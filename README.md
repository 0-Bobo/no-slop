# no-slop

Four skills that keep agent-written code and UI from turning into slop. Built
on Lauren Tan's [all code is slop](https://youtu.be/O_zcc6Xl12g) and her
[prompt library](https://poteto.fyi/en/prompts/).

The short version: your codebase is the agent's biggest input, and agents copy
whatever is already there. A rule written in prose is a suggestion. A check
written in code is a wall. These skills build walls.

## skills

### [no-slop](skills/no-slop/SKILL.md)

The method. Every correction becomes a deterministic check: a lint rule, a
preflight guard, a property test. Verification runs before anything counts as
done. Prose is the last resort, not the first. Comes with a bootstrap playbook
for existing projects and 12 words that each compress one quality ask into one
instruction.

### [tone](skills/tone/SKILL.md)

The house voice. Dry, declarative, confident: one idea per sentence, no
hedging, no intensifiers, no marketing adjectives, no throat-clearing. A tell
list of machine-prose markers, three ordered passes (cut, ground, read-aloud),
and before/after pairs in `references/voice.md`. Pairs with no-slop: no-slop
decides what prose survives; tone decides how the survivors sound.

### [apple-terminal-style](skills/apple-terminal-style/SKILL.md)

A dark, flat, terminal-inspired design system for web apps, desktop apps, or
plain notes. Near-black panels, Geist type, traffic-light chrome, one corner
radius (6px), four status colors. Exact tokens in the skill, so agents copy
values instead of inventing them. Status is always color plus a label, never
color alone.

### [be-delusional](skills/be-delusional/SKILL.md)

The escalator. Takes a tame ask, names the ceiling it was settling for, and
rewrites it at 10x to 100x: metric leap, radical subtraction, total
systematization, or formal proof. Every rewrite locks to a hard invariant and
a proof bar, then stops before executing. Pairs with no-slop: the project's
one check command is the proof bar.

## install

Clone the repo once; a git pull updates every skill:

```sh
git clone https://github.com/0-Bobo/no-slop
```

Point your agent's skills directory at `no-slop/skills/` (global or per
project), or copy a single skill into it:

```sh
cp -r no-slop/skills/no-slop <your-agent-skills-dir>/
```

## commands

[commands/apple-review.md](commands/apple-review.md) reviews code against
apple-terminal-style: violations with file:line and the exact token to use.
Reads first, edits only when asked. Copy it to your agent's commands
directory.

## the rules this repo follows

1. Every correction becomes a check. Fix the same mistake twice, the third fix
   is a script.
2. Skills carry method and judgment. Anything deterministic lives in code.
3. Status colors never travel alone; they carry a label.

## license

[CC BY 4.0](LICENSE). The interface craft section in no-slop adapts
[heydamir/unslop](https://github.com/heydamir/unslop), also CC BY 4.0.

Thanks to [Lauren Tan](https://x.com/poteto) for the talk that shaped this.
Geist is Vercel's font.
