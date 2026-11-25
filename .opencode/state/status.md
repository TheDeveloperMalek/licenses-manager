# Project status

## Verified position

- Lifecycle: foundation scaffold; business capabilities are not implemented.
- Original specifications: `CLAUDE.md`, `plan.md`, `architecture.md`, and
  `design.md` remain permanently read-only. These notes do not replace them.
- Existing solution: five `net10.0` source projects and one unit-test project.
- SDK pinned to 10.0.111 with roll-forward disabled; WU-02 verified it installed.
- API/Web contain scaffolding; Domain/Application/Infrastructure have no business
  code. The only unit test is a runner placeholder, not business coverage.
- WU-02 fresh local-cache-only restore and Debug/Release builds Passed in a
  network-isolated, read-only-checkout sandbox. Each configuration discovered and
  passed one placeholder test; no business/infrastructure correctness is implied.
- Old ignored bin/obj remain untouched and stale. Fresh Web graph has no API
  reference; all six graphs match current source. See `foundation-assessment.md`.
- Readiness: local scaffold reproducibility Passed; full Phase 0 Blocked on
  missing platform capabilities and unapproved prerequisite decisions.

## Workflow

- WU-01 completed, published and accepted by Product Owner. Published initial
  commit: `98c0a5d127635bd382f3604b8da1072aa8124442`, 88 files on main.
- The third-party license-text gap was resolved with explicitly approved,
  additive upstream Bootstrap 5.3.3 and Popper 2.11.8 MIT notices.
- WU-02 COMPLETED: isolated local-cache-only assessment, official-source research
  and exactly six operational documentation paths. Preservation, documentation,
  staged-inventory, credential exclusion and whitespace checks Passed. Authorized
  local documentation commit is the completion checkpoint; consult Git for its hash.
- No source/project/specification/config changes, dependency downloads/upgrades,
  application/database services, migrations, architecture adoption or push allowed.
- WU-03 is NOT APPROVED and must not begin.
- See `work-units.md` and `work-log.md` for completion and verification status.

## Asset handling

- Share: specifications, AGENTS.md, safe project configuration/templates, source,
  tests, vendored browser dependencies, and these durable operational records.
- Keep local: Git metadata, bin/obj, IDE state, runtime logs/databases, and
  temporary verification evidence. Never store credentials in these notes.
- No project-local OpenCode runtime directories existed at initial inspection;
  do not invent runtime directory names or ignore `.opencode/` wholesale.
- Ignore rules are safeguards, not a guarantee that arbitrary secret/session
  filenames are safe. Review each proposed commit.

## Next action

Report the documentation-only WU-02 outcome and await separate approval. Do not
push or start WU-03. Proposed next implementation
slice: approved hosting/contracts and minimal API foundation (logging/reference/
configuration); topology, dependency licensing and exact versions must be approved
before implementation. No choice has been adopted in this assessment.

Online advisory auditing, startup, Windows and infrastructure verification were
Not Run. SDK emitted an unresolved workload-verification diagnostic; builds had
zero compiler warnings/errors. Newer .NET10 servicing exists but no upgrade made.
The original whitespace exception remains historical; no new finding is waived.
