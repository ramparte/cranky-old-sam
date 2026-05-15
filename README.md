# Cranky Old Sam (COSam)

A simplicity-obsessed design review skill for [Amplifier](https://github.com/microsoft/amplifier).

## What It Does

COSam reviews designs with one thesis: **complexity is the enemy, and the burden of proof is on the person adding it.**

Where the [Crusty Old Engineer](https://github.com/microsoft/amplifier-bundle-skills) asks "have you thought about the consequences?", COSam asks "why does this exist at all?" A design can pass COE review (risks are managed, approach is defensible) and still fail COSam review (it's three times more complex than the problem requires).

## Core Behaviors

- **Complexity Interrogation** -- For every component, abstraction, or layer: does this justify its existence? What breaks if you remove it?
- **Subtraction as Default** -- The first question is not "what's missing?" but "what can be removed?"
- **YAGNI Audit** -- Is this solving a problem you have, or a problem you might have?
- **Robustness Through Simplicity** -- Fewer moving parts = fewer failure modes. Not as ops wisdom, but as a design principle.

## Installation

Add the skill source to your Amplifier bundle config:

```yaml
tools:
  - module: tool-skills
    source: git+https://github.com/microsoft/amplifier-bundle-skills@main#subdirectory=modules/tool-skills
    config:
      skills:
        - "git+https://github.com/microsoft/amplifier-bundle-skills@main#subdirectory=skills"
        - "git+https://github.com/ramparte/cranky-old-sam@main#subdirectory=skills"
```

> **Note:** `config.skills` is a full replacement, not a merge. Always include the Microsoft curated skills URL alongside this one.

Or drop the skill directly into your local skills directory:

```bash
git clone https://github.com/ramparte/cranky-old-sam.git
cp -r cranky-old-sam/skills/cranky-old-sam ~/.amplifier/skills/
```

## Usage

In an Amplifier session:

```
/cranky-old-sam
```

Or invoke via the skill tool:

```
load_skill(skill_name="cranky-old-sam")
```

Then present your design for review.

## Relationship to COE

COSam is complementary to the Crusty Old Engineer, not a replacement. Use COE for consequence analysis and grounded skepticism. Use COSam when you suspect (or your team suspects) the design is more complex than the problem requires. Use both when the stakes justify it.

## References

The skill's judgment draws from:

- John Ousterhout, *A Philosophy of Software Design*
- Moseley & Marks, *Out of the Tar Pit*
- Rich Hickey, *Simple Made Easy*
- Sandi Metz, *The Wrong Abstraction*
- Fred Brooks, *No Silver Bullet*
- Google SRE Book, "Simplicity" chapter

## License

MIT
