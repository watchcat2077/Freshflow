# 2026-12-17 — Continuous integration and the README's role paragraph

| | |
|---|---|
| Session | Thursday 17 December 2026, after submission |
| Driver | Portfolio review of the repository: the test count was a static badge with no workflow behind it, and the role paragraph did not say how the code was produced |
| Tool / model | Claude Code |
| Outcome | `.github/workflows/ci.yml` added; README badge, role paragraph, section 8 and section 11 updated; this entry and its index row. Nothing in `src/`, `specs/` or `docs/decisions/` changed |

## 1. What was done

- **CI.** `.github/workflows/ci.yml` runs `./mvnw -B -ntp test` on Java 21 (Temurin) on
  `ubuntu-latest` for every push, and can be started by hand. It adds no dependency to any
  `pom.xml`. The suite was designed to need no Kafka broker, no database server and no model key
  (ADR 0004), so the workflow starts no services and reads no secrets.
- **Badge.** The static `tests-207` image in the README is replaced by the workflow's status
  badge, so the claim is checked rather than asserted.
- **Role paragraph.** The paragraph described the author's share as a commit count. It now says
  how the code was produced, which is what the commit history shows: about nine in ten commits
  carry a `Co-Authored-By: Claude` line, and the code was built with an AI coding agent under the
  author's specifications, phase gates and rulings.
- **Counts.** The index held 27 entries while the README said 28. With this entry it holds 28.

## 2. What was assumed that the specifications did not state

- That the suite passes on Linux. It had only been run on Windows (`mvnw.cmd`). The first workflow
  run on this branch is the check; this session did not run Maven locally.
- That the sessions of 18 and 19 October and 6 November 2026, which changed documentation only,
  were deliberately left without a log entry. The README therefore says "the build sessions are
  logged", not "every session".

## 3. Deviations from the specifications

None. The repository-scope note in `CLAUDE.md` describes the submitted zip; a workflow file is
outside that scope and was added after submission.

## 4. Where a specification looked wrong

Nothing was found in this session.
