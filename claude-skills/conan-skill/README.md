# Conan
### Evidence-first root-cause investigation for Claude

> *Every clue is testimony. Only the evidence names the cause.*

## Dedication
### For Dr. Ailada Saengpadung, the inspiration behind Conan

This skill is dedicated to **Dr. Ailada Saengpadung**, who inspired this work
and funded much of the research behind our projects. It is named after her
favourite character, the boy detective from the manga and anime series
*Detective Conan*, because, like him, it treats every clue as testimony and
only names the cause once the evidence proves it.

---

## What it does

Conan is a skill for Claude and Claude Code that investigates errors, glitches
and wrong data until the real cause is proven, instead of acting on the first
guess. It:

- **Gathers raw evidence first**: exact error text, versions *as running*,
  timeline, scope, and steps to reproduce.
- **Translates human wording** ("it crashed", "data is duplicated", "it worked
  yesterday") into the questions that matter, and tags every claim as
  `OBSERVED`, `REMEMBERED`, `BELIEVED` or `GUESSED`.
- **Maps the symptom to a layer** and checks whether each suspect's mechanism
  could even produce it.
- **Weighs evidence like witnesses**: what is loaded or running beats files on
  disk, which beat manifests, docs and memory.
- **Loops** until one suspect is left, steps back after 3 rounds without
  progress, and **asks you for missing access, tools or scripts** in a clear
  A/B/C format instead of guessing or working around a block.
- **Proves the cause with a one-variable test** before any rebuild, and flags
  brick-risk, data-loss and production-write steps every time.

**Verify the artifact, not the manifest.**

## Domain packs

| Pack | Covers |
|---|---|
| A | Web frontend |
| B | Backend / API |
| C | Database and data integrity (duplicated or missing rows, constraint errors) |
| D | Mobile and desktop apps |
| E | Build, dependencies and toolchain |
| F | Machine and OS config (Linux boot chain, drivers, services) |
| G | Containers, infrastructure and deploy |
| H | Version control and conflicts |
| I | Production incidents |
| J | Native code and runtime provenance (C/C++ libraries, forks, ABI) |
| K | HPC, accelerators and fleet-scale glitches |

It also states what it does **not** cover (failing physical hardware, firmware
modification, data recovery, security forensics, legal judgments) and stops
there.

## Install (Claude Code)

For your user account (all projects):

```bash
git clone https://github.com/<you>/conan-skill.git
mkdir -p ~/.claude/skills
cp -r conan-skill/conan ~/.claude/skills/
```

For one project only:

```bash
mkdir -p .claude/skills
cp -r conan-skill/conan .claude/skills/
```

Start a new `claude` session, then type `/conan` or just describe the error.

## Origin

Conan grew out of a real case: a laptop running Arch Linux lost its TPM device.
The user remembered "it broke after wiping a TPM keyslot" and planned to switch
bootloaders. The evidence pointed elsewhere: a newer kernel rejected a
duplicate address in the BIOS's ACPI table, and booting an older kernel (one
variable changed) proved it. The bootloader rebuild would have fixed nothing.
The method used in that investigation became this skill.

## Repository layout

```
conan-skill/
├── README.md
└── conan/
    └── SKILL.md
```
