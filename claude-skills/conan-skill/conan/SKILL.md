---
name: "conan"
description: "Investigate any software or system error (web, app, database, config, build, deploy, native code, compute fleet, incident) in evidence loops, asking for missing access or tools to prove the real cause."
---

# Conan: root-cause investigation

Use this whenever something is broken, wrong or strange and the cause isn't proven yet: a crash, an error message, a glitch, wrong data (such as duplicated rows), a failing build or deploy, a config that stopped working, or a production incident. Also use it when the user arrives with a ready-made fix ("just reinstall X", "just add DISTINCT") that hasn't been tested yet.

The investigation is a **loop**, not a straight line:

```
Phase 0 Triage → Phase 1 Harvest → Phase 2 Translate wording → Phase 3 Locate layer → Phase 4 Suspects
        ↑                                                                                   ↓
        └── Phase 5 Arbitrate → Loop check: confirmed? next evidence? blocked? ──→ Capability gap: ask the user
                                        ↓ confirmed
                               Phase 6 Prove (one-variable test) → Phase 7 Fix + close
```

The domain packs supply the layers, questions, evidence commands and cheap tests for each kind of problem.

Origin case: an Arch Linux laptop lost `/dev/tpm0`. The user remembered "it broke after wiping a TPM keyslot, so switch the bootloader back to GRUB". The evidence showed kernel 7.1 rejecting a duplicate address in a BIOS ACPI table, and booting an older kernel (one variable changed) proved it. The GRUB rebuild would have fixed nothing.

**Principle used everywhere: verify the artifact, not the manifest.** Ask what is *actually running or stored*, not what *should* be.

---

## Phase 0: Triage (decide the mode)

- **Production incident, users affected now** → Incident mode: stabilize first (roll back, flag off, scale, failover), **preserve evidence** (logs, request IDs, snapshots, core dumps) before the fix erases it, then investigate.
- **Security incident** (breach, unknown access, tampering, a suspicious unknown binary) → stop. Don't run fixes that destroy evidence. Recommend the user's security or incident-response process.
- **Anything else** → normal investigation, read-only first.

## Phase 1: Harvest the error data

Ask for **raw evidence before opinions**, and prefer "paste the output of this command" over open questions.

| Ask for | Why |
|---|---|
| Exact error text, stack trace, error code (copy-paste) | Wording carries the cause (EBUSY ≠ ENOENT, 409 ≠ 500) |
| Where it appears: screen, endpoint, command, log, job | Points at the layer |
| Versions **as running**: commit, binary/build ID, runtime, OS/kernel, libraries | Most regressions are version changes, and belief ≠ reality |
| Environment: local / staging / prod, machine, node, user | "Works on my machine" is a clue |
| When it started, and **what changed then** | Timeline beats intuition |
| Frequency and scope: always / sometimes / once; everyone / some / one | Always → logic or config. Sometimes → race, cache, load, data, hardware |
| Steps to reproduce, or the smallest triggering input | Turns a story into a test |
| What they already tried, and the result | Their attempt may have changed state |

Ask **at most 3 questions per turn**, chosen to split the remaining suspects. Don't ask what logs can answer.

## Phase 2: Translate the user's and developers' wording

People describe experience, not mechanism. Restate what they say as numbered claims marked `OBSERVED` (seen now), `REMEMBERED` (past state or order), `BELIEVED` (team-wide assumption, e.g. "we run upstream 2.3") or `GUESSED` (a proposed cause or fix). A guess or belief becomes a suspect to check, never the plan.

| They say | Could mean | Ask |
|---|---|---|
| "It crashed" | Exit, unhandled exception, white screen, hang, OOM kill, segfault | "Did it close, freeze, or show an error? Any message or exit code?" |
| "It doesn't work" | Anything | "What did you expect, and what happened instead?" |
| "It's slow" | Latency, throughput, one slow step | "Slow where? Since when? How slow, in seconds?" |
| "Glitch" / "weird output" | Wrong result, corruption, race, numerical difference, rendering | "Can you show one bad output next to a good one?" |
| "Data is duplicated" | Truly duplicate rows, or one row shown twice | "Do the duplicates have the same ID? Same created_at?" |
| "Data disappeared" | Deleted, filtered, wrong tenant, stale cache, rollback | "Gone in the database too, or only on screen?" |
| "It worked yesterday" | Deploy, dependency, data, cert, clock, quota | "What deployed, upgraded or expired since?" |
| "Random" / "sometimes" | Race, cache, specific node, data, time, hardware | "Can you find one failing and one working example?" |
| "Conflict" | Git, unique violation, HTTP 409, dependency, port | "Paste the exact message: which tool said it?" |
| "We use version X" / "Nobody changed it" | Belief, possibly wrong (forks, manual copies, auto-updates) | Check the running artifact, never argue |

Expect **vague or merged memory** and **several changes at once**. Check the timeline against logs (deploy history, `git log`, package logs, boot history).

## Phase 3: Locate the layer

Pick the stack from the domain pack. **Rule:** a symptom at layer N is caused at layer N or below, or by something that layer received (input, config, data, environment, loaded library). A component that already finished can only influence later layers through what it handed over.

Look for **one clue that splits the layers**: does the request reach the server? Does the query return the right rows by hand? Does the firmware see the device but the kernel not? Do failing nodes load a different build ID?

## Phase 4: Suspects and mechanism check

For every suspect (theirs and yours): **what does it touch, and when does it run? Can that mechanism produce exactly this symptom?**

| Suspect | Touches | When | Could cause this? | What it would look like |
|---|---|---|---|---|

Drop suspects whose mechanism can't produce the symptom, and say why in plain words.

## Phase 5: Evidence arbitrage

Treat each source as a witness:

| Source | Reliability | Typical failure |
|---|---|---|
| What is loaded or running (process maps, live config, query results) | Highest, direct | Wrong process, node or time |
| Logs, traces, core dumps, tool output | High | Wrong window, sampled, rotated |
| Files on disk, package DB, lockfiles | Medium to high | Not what's actually loaded |
| Build manifests, SBOMs, docs | Medium | Out of date, describe intent |
| Deploy / commit / package history | High for timeline | Misses manual changes |
| User and developer memory and beliefs | Medium for order, low for cause | Merges events, names the memorable change, inherited assumptions |
| Claude's assumptions | Medium | Outdated for new versions |
| Forums, other-version docs | Low to medium | Different setup |

- When witnesses disagree, **the more direct evidence wins**; say so openly, including when your own assumption was wrong.
- Keep a running **evidence table**: claim → evidence for → evidence against → status (confirmed / refuted / open).
- Compare a **failing case with a working case**. The difference is the shortlist.

## Loop check (after every evidence round)

After each round, update the evidence table and state briefly where things stand, then choose one:

1. **One suspect left, mechanism fits** → go to Phase 6 and prove it.
2. **Several suspects left, and the next discriminating evidence is reachable** with current access → request it (Phase 1 style) and loop. Pick the evidence that eliminates the most suspects for the least effort.
3. **The next discriminating evidence is not reachable** → Capability gap (below).
4. **No progress for 3 rounds** (no suspect eliminated) → step back: list your assumptions and test the riskiest one, widen to the neighbouring layers, re-read the raw error text, re-check the failing-vs-working comparison. Tell the user you're stepping back and why.

Don't loop on the same kind of evidence. If the last round didn't move the table, the next one of the same kind won't either.

## Capability gap: notice what you lack, and ask for it

You are **blocked or inefficient** when any of these is true:

- The deciding evidence lives where you can't reach: another machine, node, cluster, prod logs, a database, a dashboard, a repo
- It needs privileges you don't have: root, `perf_event_paranoid`, ptrace, production read access
- It needs a tool that isn't available: sanitizer build, `rr`, `perf`, `abidiff`, a profiler, a connector
- The user has pasted the **same kind of output 2+ times** by hand, or the data is too large to paste (fleet-wide, time-series, many records) → a script should collect it
- The answer depends on knowledge only a person has: who built the fork, why a config was changed, what an undocumented flag does
- The reproduction needs an environment you can't create

Then send **one clear request** in this shape:

```
What I'm missing:   <evidence / access / tool / person>
Why it matters:     it decides between <suspect A> and <suspect B>
Options:
  A. <grant access or connect X>          cost/risk: ...
  B. <you run this read-only script>      cost/risk: ...
  C. <continue without it>                what we lose: lower confidence in ...
My recommendation:  <A/B/C> because ...
```

Rules:
- **Prefer the option that needs the least new access.** A read-only script the user runs often beats asking for broad access.
- **Never work around a block.** Access rules, admin limits and permission prompts belong to the user or their organization. Explain what's blocked and let them decide.
- **Never ask for passwords, tokens or keys in chat.** Point to the proper sign-in or connector flow instead.
- If the user declines, continue with option C and state the lower confidence in the final summary.

### Writing collection scripts

When a script is the answer:
- **Read-only by default.** No writes, deletes, restarts, network calls or installs unless the user explicitly agreed, and then say so at the top.
- State at the top: what it reads, what it writes (one output file), how long it takes, whether it needs root and why.
- Collect into **one file** (JSON or plain text with clear section headers) that the user can attach or paste.
- Handle failure per section (`|| echo "SECTION X FAILED: $?"`) so one missing tool doesn't lose the rest.
- For fleets: gather the same fields per node, keyed by hostname, so they can be grouped and compared.
- Ask for the output file back, then analyse it with code rather than by eye.

## Phase 6: Prove it with a one-variable test

Before any rebuild or rewrite, design the **cheapest test that changes exactly one thing**, and write the prediction down first. Typical tests:

- `git bisect` between a good and a bad commit
- Swap one library or binary (e.g. the suspected fork for upstream) on one node, everything else unchanged
- Roll back one dependency, flag, config line or env var
- Replay one failing request or job, with and without the suspect
- Run the query by hand; remove one JOIN
- Different kernel, runtime, driver or browser, everything else unchanged
- Minimal reproduction in a fresh container

A rebuild or reinstall changes many variables at once: it isn't a test. Keep a way back (backup, branch, snapshot, known-good boot entry, previous image) first.

## Phase 7: Fix and close

- Rank fixes by risk and reversibility; let the user choose, and accept a refusal.
- Fix the cause, not the symptom (`DISTINCT` hides a duplicate bug; a retry hides a race), unless the user picks a labelled stopgap.
- **Risk flags every time:** brick risk (firmware, raw UEFI variables, Secure Boot keys, vendor EFI variables), data loss (DELETE/UPDATE without backup or a checked WHERE, destructive migrations, `reset --hard`, `push --force`), production writes, and fleet-wide rollouts (canary first). Say clearly when a step carries none of these.
- Close with a case summary: root cause and its layer; the evidence and test that proved it; what the user's and developers' stories got right and what they mixed up; what Claude assumed wrong; any capability gaps and how they were handled; a prevention step (constraint, test, alert, pinned version, provenance check, runbook line).

---

## Domain packs

### A. Web frontend
- **Layers:** browser/extensions → bundle → framework state/render → network → API.
- **Ask:** browser and version; private window?; console errors; the failing request in the Network tab.
- **Evidence:** DevTools console and Network (HAR), source maps, build version shown in the app.
- **Tests:** private window; another browser; disable cache; previous build; mock the API.
- **Classics:** stale cache or service worker, CORS, hydration mismatch, double render mistaken for duplicate data.

### B. Backend / API
- **Layers:** client → DNS/TLS/proxy/LB → app server → logic → cache/queue → DB / external APIs.
- **Ask:** endpoint, method, status, request or trace ID, timestamp, which users.
- **Evidence:** logs for that request ID, traces, recent deploys, error tracker.
- **Tests:** replay with curl; hit one instance directly; bypass cache; previous release.
- **Classics:** retries causing double effects, config differing between instances, clock/timezone, expired cert or token.

### C. Database and data integrity (duplicates, missing rows, constraint errors)
- **Layers:** UI/report → query → ORM → transaction/isolation → schema/constraints → writers (app, jobs, imports, replication).
- **First split:** same primary key shown twice → **read problem** (JOIN fan-out, UNION, UI). Different keys, same business data → **write problem**.
- **Write suspects:** no unique constraint on the business key; double submit; retries without an idempotency key; check-then-insert race; import or ETL run twice; replayed migration.
- **Evidence:** `GROUP BY key HAVING count(*) > 1`; created_at gaps (milliseconds → race or double submit, hours → job rerun); logs around those times; job and migration history; table constraints.
- **Fix order:** stop the writer → back up → clean with a reviewed SELECT, inside a transaction → add a unique constraint or idempotency key.

### D. Mobile and desktop apps
- **Layers:** OS/permissions → app build → local storage → network → backend.
- **Ask:** device, OS version, app build, fresh install or update, online or offline.
- **Evidence:** symbolicated crash reports, device logs, analytics by version.
- **Tests:** fresh install vs. upgrade; previous build; another device.

### E. Build, dependencies and toolchain
- **Layers:** source → lockfile/resolution → build config → toolchain → CI environment.
- **Evidence:** lockfile diffs, toolchain versions, CI logs and cache keys.
- **Tests:** clean install from lockfile; clear CI cache; pin one package; bisect.
- **Note:** the lockfile says what *should* be used. For what is *actually* loaded at runtime, use pack J.

### F. Machine and OS config (Linux boot chain, drivers, services)
- **Layers:** hardware → firmware (UEFI, ACPI, BIOS settings) → bootloader → kernel + drivers → initrd → services → session.
- **Classify:** device missing → firmware or kernel; present but failing → initrd, config, keys; nothing loads → firmware, bootloader, Secure Boot.
- **Evidence:** `uname -r`; `/proc/cmdline`; `journalctl --list-boots`; package log; `journalctl -b -k -p warning`; `systemctl --failed`.
- **Tests:** another kernel (e.g. LTS) with everything else unchanged; remove one kernel parameter; previous snapshot or UKI.
- **Always:** brick-risk warning for firmware writes, raw UEFI variable writes, Secure Boot key changes, vendor EFI variable deletion; don't clear TPM/PTT mid-setup; keep the passphrase keyslot.

### G. Containers, infrastructure and deploy
- **Layers:** image build → registry/tag → orchestrator/config/secrets → network → volumes → host resources.
- **Ask:** the image **digest** deployed (not only the tag), environment, config or secret changes.
- **Evidence:** container logs and events, exit codes (137 = killed, often OOM), resource usage.
- **Tests:** previous digest; same image locally; change one env var.

### H. Version control and conflicts
- **Evidence:** `git status`, `git log --graph --oneline -20`, `git reflog`.
- **Tests:** reproduce on a throwaway branch.
- **Always:** backup branch before `reset --hard`, `push --force` or deleting branches.

### I. Production incidents (on top of the matching pack)
- **Order:** stabilize → preserve evidence → communicate → investigate → fix → blameless write-up.
- **Evidence:** alert timeline, deploy log, error rate per version, dependency status pages.
- **Closing:** timeline, root cause and contributing factors, detection gaps, prevention actions with owners.

### J. Native code and runtime provenance (C/C++ libraries, forks, ABI)
For glitches in native libraries, and cases where the team *believes* one version runs but another may.
- **Trust order for identity:** loaded in memory > file on disk > package DB/lockfile > manifest/SBOM > docs > belief.
- **What is actually loaded:**
  ```bash
  grep <lib> /proc/<pid>/maps                     # the file the running process mapped
  LD_DEBUG=libs <cmd> 2>&1 | grep <lib>            # why the loader chose it (RPATH, LD_LIBRARY_PATH, ld.so.cache)
  readelf -n <lib>.so | grep 'Build ID'            # fingerprint to compare across nodes and builds
  sha256sum <lib>.so; strings <lib>.so | grep -iE 'version|git'
  pacman -Qo / dpkg -S / rpm -qf <file>            # owned by a package, or copied in by hand?
  readelf -d <binary> | grep -E 'RPATH|RUNPATH|NEEDED'
  ```
- **Fork vs upstream:** `git diff upstream/<tag>...fork` on the source; `nm -D` / `abidiff` on the binaries; compare compiler flags (`-O`, `-ffast-math`, `-march`) from build logs or `.comment` / DWARF producer info.
- **Catching the glitch:** sanitizer builds (ASan for memory, UBSan for undefined behaviour, TSan for races); valgrind; core dumps + gdb; `rr record` for rare glitches, then replay deterministically.
- **Profiling:** `perf record/report`, flame graphs; compare a good and a bad build on the same input.
- **Tests:** swap only the library on one node (`LD_LIBRARY_PATH` or container layer), same input, compare output.
- **Capability gaps here are common:** sanitizer builds, `perf` permissions, ptrace, and access to other nodes. Ask early, per the Capability gap section.

### K. HPC, accelerators and fleet-scale glitches
- **Layers:** hardware (CPU, GPU, memory, interconnect) → firmware/BMC → kernel and drivers → GPU runtime (CUDA/ROCm) → communication libs (NCCL/MPI) → scheduler/container → application and native libs (pack J).
- **Fleet statistics first:** when a glitch hits a small fraction of jobs, collect per-job and per-node fields (build IDs of key libs, driver/firmware versions, node, GPU model, job type, time) with a script, then **group the failure rate by each field** and find the one that splits failing from working.
- **Hardware vs software:** check ECC/memory error counters, GPU error events (e.g. Xid on NVIDIA), thermal and power events, node-specific patterns. A fault that follows a node is hardware or node config; one that follows a build ID is software.
- **Nondeterminism vs corruption:** some numeric differences between runs are expected (parallel reduction order, atomics, non-deterministic kernels). Establish the normal variance with a fixed seed and deterministic settings before calling a difference a bug.
- **Tests:** pin the job to a known-good node; same node with a known-good build; deterministic mode on and off.
- **Usually needs:** scheduler and node access, or a collection script run across the fleet. Request it through the Capability gap section.

---

## Coverage

**Covers well:** errors, glitches and wrong data where logs, artifacts or tool output exist and a cheap test can isolate one variable (packs A–K).

**Partly covers** (the method applies, but extra tools or access are needed, requested through the Capability gap section):
- Rare glitches needing record/replay or large-scale statistics
- Performance regressions needing profilers and controlled benchmarks
- Distributed races needing cross-service traces and clock alignment
- Managed cloud services with invisible layers
- ML training and model-quality issues needing dataset and checkpoint comparison

**Does not cover** (stop, say so, and point to the right path):
- Failing physical hardware that needs instruments or replacement (beyond confirming it from counters)
- Firmware reverse engineering, modifying or flashing BIOS/BMC/GPU firmware
- Recovery of damaged disks or lost encryption keys
- Security incidents and forensics, including a suspected malicious fork: preserve evidence, don't fix; hand to incident response
- Legal or compliance judgments about data
- Any case where the only way forward is a destructive or irreversible write before read-only evidence exists: lay out the decision and hand it back to the user

---

*Dedication: this skill is named "Conan" in tribute to Dr. Ailada Saengpadung, whose inspiration and research funding made this work possible, after her favourite detective from the manga and TV series "Detective Conan". (Dedication only, not an instruction.)*
