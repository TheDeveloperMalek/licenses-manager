# Risks and technical debt

| Priority | Finding | Impact / likelihood | Next action / approval gate |
|---|---|---|---|
| Resolved | Initial baseline publication | WU-01 accepted; initial commit 98c0a5d published | No repeat publication; later pushes need explicit approval |
| High | Secrets/runtime can use arbitrary filenames | Leakage possible despite ignore patterns | Review every commit; never store credentials in state/config/examples |
| High | Hosting/authenticated REST boundaries unresolved | Security/architecture impact if inferred from scaffolds | Approved design review before dependent implementation |
| High | Signing/activation/keys not designed or verified | Invalid trust, replay/time ambiguity or key loss | Resolve contracts, interoperability and recovery before production signing |
| High | Upload scanner, backup consistency and floating consistency TBD | Unsafe files, data loss or oversubscribed seats | Resolve each gate before implementing its production workflow |
| Medium | Stale generated files remain at old checkout paths/graphs | Certain if old outputs reused; fresh WU-02 graphs/builds passed | Keep old files untouched; use fresh isolated restore, do not infer current graph from old obj |
| Medium | Single placeholder unit test | No business coverage; observed | Add real unit coverage with approved capability units |
| Medium | Unit-only automated test scope | Infrastructure correctness remains unproven | Request separate verification approval when needed |
| Medium | Layer-first scaffold lacks module implementation | Boundary drift possible as code grows | Review lean module organization; no restructuring in WU-01 |
| High | Exact SDK pin lags observed .NET10 servicing metadata | Security/support currency unverified; no online audit | Approve servicing policy/versions separately; no automatic upgrade |
| High | MediatR licensing/maintenance route unresolved | RPL/vendor-license versus older Apache release affects distribution/cost/maintenance | Owner review before version selection or installation; no baseline substitution |
| Medium | Hangfire PostgreSQL adapter compatibility/licensing | LGPL and independent Npgsql compatibility; DB schema auto-preparation | Review exact matrix, notices, startup and dashboard policy before introducing packages |
| Medium | Scalar optional external defaults | CDN fonts/Agent can violate air-gap expectations | Approve local-only asset configuration and verify at later runtime gate |
| Medium | SDK workload-verification diagnostic | Restore emitted unnumbered warning; cause not established; builds passed | Record, do not run workload update under this scope; investigate only if material |
| Medium | Online advisory/certificate revocation verification unavailable | Offline restore proves no current vulnerability/online revocation assurance | Separate approved security verification before release; audit change was subprocess-only |
| Medium | Deployment matrix unspecified | Linux build does not establish Windows/service/HTTPS operation | Approved deployment/runtime verification later |
| Medium | UX/capacity/acceptance details TBD | Cannot prove accessibility/performance readiness | Agree criteria before dependent delivery |

No risk entry grants permission to widen a work unit. See `decisions.md` for
baseline tensions and unresolved choices; retain the original specifications.
