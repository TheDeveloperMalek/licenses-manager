# WU-02 — Reproducible foundation assessment

## Scope, baseline and verdict

- Approved assessment only; no application/test/project/configuration changes,
  dependency downloads/upgrades, services, migrations or architectural adoption.
- Starting commit: `98c0a5d127635bd382f3604b8da1072aa8124442` on `main`.
  Initial index/tree clean; local main matched the published origin/main ref.
- WU-01 is accepted and published. Its initial-commit exception is historical,
  not permission for new whitespace findings or a repeat of publication work.
- **Passed:** local-cache-only restore, Debug/Release compilation, and execution
  of the existing placeholder test from newly generated outputs.
- **Blocked:** Phase 0 completion; required platform capabilities and prerequisite
  decisions remain missing. Compilation is not production/infrastructure readiness.
- **Not Run:** online vulnerability audit, application startup, Windows validation,
  database/filesystem/service integrations, accessibility/performance validation.
- Official-source research and next-unit proposals are recorded below. Final
  preservation/staged-content/whitespace gates Passed; authorized documentation-only
  commit is the completion checkpoint, with actual identity in Git history.

## Environment and isolation evidence

- .NET SDK 10.0.111, MSBuild 18.0.11; Microsoft.NETCore.App and
  Microsoft.AspNetCore.App runtimes 10.0.11; Linux arch-x64 (Omarchy 4.0.4).
- `global.json` pins 10.0.111 with roll-forward disabled; unchanged.
- Final run: `RUN=/tmp/opencode/license-manager-wu02-a36vsg8f`.
  `ROOT` below means the repository root; machine-specific checkout paths are
  normalized to `$ROOT`, and temporary paths to `$RUN` in this durable evidence.
- 17 existing local `.nupkg` archives were copied to an empty temporary feed;
  no package archive was downloaded. Restored copies are under `$RUN/packages`.
- Each SDK command ran inside existing Bubblewrap with `--unshare-net` and a
  read-only root filesystem/checkout/cache; only `$RUN`, private `/tmp`, `/dev`
  and `/proc` provided process-local writable/runtime space. No tools installed.
- Network probe: `/proc/net/dev` had only loopback; `/proc/net/route` had no
  routes; connect to documentation-only IPv4 `198.51.100.1:443` returned errno
  101 (`ENETUNREACH`). Checkout write-access probe was false; exit 0.
- Cleared inherited process environment; no inherited NuGet credentials/proxies.
  Temporary config explicitly cleared package/audit sources and fallback folders,
  then configured only the local feed and isolated package cache.
- Online auditing **Not Run**: `-p:NuGetAudit=false` was scoped to this offline
  restore only. All fresh assets record `enableAudit=false`; no persistent audit
  setting was changed. Package certificate revocation mode was offline for these
  subprocesses only. Neither advisory freshness nor online revocation was proven.

Temporary config (only outside the repository):

```xml
<?xml version='1.0' encoding='utf-8'?>
<configuration>
  <packageSources><clear /><add key="local-only" value="$RUN/feed" /></packageSources>
  <auditSources><clear /><add key="local-only" value="$RUN/feed" /></auditSources>
  <fallbackPackageFolders><clear /></fallbackPackageFolders>
  <config><add key="globalPackagesFolder" value="$RUN/packages" /></config>
</configuration>
```

Exact command structure, with the above path substitutions, used for every SDK
invocation (all listed environment values were process-local):

```bash
bwrap --unshare-net --ro-bind / / --tmpfs /tmp --dir /tmp/opencode \
  --bind "$RUN" "$RUN" --dev /dev --proc /proc --chdir "$ROOT" --clearenv \
  --setenv PATH /usr/bin:/bin --setenv HOME "$RUN/home" \
  --setenv TMPDIR "$RUN/tmp" --setenv TMP "$RUN/tmp" --setenv TEMP "$RUN/tmp" \
  --setenv DOTNET_CLI_HOME "$RUN/home" \
  --setenv DOTNET_CLI_TELEMETRY_OPTOUT 1 --setenv DOTNET_NOLOGO 1 \
  --setenv DOTNET_GENERATE_ASPNET_CERTIFICATE false \
  --setenv DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE true \
  --setenv DOTNET_CLI_USE_MSBUILD_SERVER 0 --setenv MSBUILDDISABLENODEREUSE 1 \
  --setenv NUGET_PACKAGES "$RUN/packages" \
  --setenv NUGET_HTTP_CACHE_PATH "$RUN/http-cache" \
  --setenv NUGET_SCRATCH "$RUN/nuget-scratch" \
  --setenv NUGET_CERT_REVOCATION_MODE offline -- <command below>
```

## Executed validation and exact outcomes

Commands below ran from `$ROOT`, through that sandbox. Configurations were
executed separately, first `Debug`, then `Release`; no stale test DLLs substituted.

```bash
dotnet --info

# Once for each of the six project files in the reference table below:
dotnet msbuild "$ROOT/<project>" \
  -getProperty:MSBuildProjectFullPath,TargetFramework,ArtifactsPath,BaseOutputPath,BaseIntermediateOutputPath,IntermediateOutputPath,MSBuildProjectExtensionsPath,OutputPath,NuGetPackageRoot,UseSharedCompilation \
  -p:ArtifactsPath="$RUN/artifacts" -p:UseSharedCompilation=false -nodeReuse:false

dotnet restore LicenseManager.slnx --configfile "$RUN/NuGet.Config" \
  --packages "$RUN/packages" --artifacts-path "$RUN/artifacts" \
  --disable-build-servers -p:NuGetAudit=false -p:UseSharedCompilation=false -nodeReuse:false

# Each command below ran once with CONFIGURATION=Debug and once with Release:
dotnet build LicenseManager.slnx --configuration "$CONFIGURATION" \
  --no-restore --no-incremental --artifacts-path "$RUN/artifacts" \
  --disable-build-servers -p:UseSharedCompilation=false -nodeReuse:false

dotnet test tests/LicenseManager.UnitTests/LicenseManager.UnitTests.csproj \
  --configuration "$CONFIGURATION" --no-build --no-restore \
  --artifacts-path "$RUN/artifacts" --disable-build-servers \
  -p:UseSharedCompilation=false -nodeReuse:false --list-tests

dotnet test tests/LicenseManager.UnitTests/LicenseManager.UnitTests.csproj \
  --configuration "$CONFIGURATION" --no-build --no-restore \
  --artifacts-path "$RUN/artifacts" --disable-build-servers \
  -p:UseSharedCompilation=false -nodeReuse:false \
  --results-directory "$RUN/test-results/$CONFIGURATION" \
  --logger 'trx;LogFileName=unit.trx' -- RunConfiguration.TreatNoTestsAsError=true
```

| Check | Classification | Exit | Evidence |
|---|---|---|---|
| Network/read-only probe | Passed | 0 | No external route, errno 101, checkout read-only |
| SDK inventory | Passed | 0 | SDK 10.0.111, runtime 10.0.11, MSBuild 18.0.11 |
| Evaluated paths, six projects | Passed | 0 each | All output/intermediate/extensions paths under `$RUN/artifacts` |
| Fresh local-only restore | Passed | 0 | Six projects restored from only `$RUN/feed` |
| Debug build | Passed | 0 | Six assemblies, 0 warnings, 0 errors; 10.65 seconds |
| Debug discovery | Passed | 0 | Exactly one test discovered |
| Debug execution | Passed | 0 | TRX total=1, executed=1, passed=1, failed=0, notExecuted=0 |
| Release build | Passed | 0 | Six assemblies, 0 warnings, 0 errors; 10.56 seconds |
| Release discovery | Passed | 0 | Same one test discovered |
| Release execution | Passed | 0 | TRX total=1, executed=1, passed=1, failed=0, notExecuted=0 |
| Graph/output/preservation assertions | Passed | 0 | Six graphs, 12 assemblies, 544 output-file-list entries checked |
| Online advisory audit | Not Run | n/a | Deliberately offline; no security-clearance claim |
| Runtime/deployment/integration checks | Not Run | n/a | Outside this unit |

Test identity:
`LicenseManager.UnitTests.FoundationTests.Unit_test_runner_is_available`.
VSTest banner: `18.0.2-dev (x64)` from the installed SDK; declared
Microsoft.NET.Test.Sdk remains 17.14.1. No runner upgrade was performed.
Debug/Release are two executions of the same placeholder, not two distinct tests.
`Assert.True(true)` proves neither business rules nor infrastructure correctness.

### Warnings, failed harness attempts and recovery

- Successful restore emitted this unnumbered diagnostic:
  `An issue was encountered verifying workloads. For more information, run "dotnet workload update".`
  Restore/builds still exited 0; no workload update/install was attempted. This
  remains an environment diagnostic, not a verified root cause or application defect.
- Earlier sandbox attempt exited 1 before package restore because .NET's named
  mutex tried `/tmp/.dotnet.*` on a read-only mount (EROFS). Recovery added private
  temporary `/tmp` inside the sandbox, not checkout/global changes or wider network.
- A temporary verifier initially compared a trailing-slash-sensitive package path
  string and exited 1. Path normalization fixed the harness assertion, not project code.
- Earlier successful outputs were lost when `/tmp/opencode/` was cleared between
  tool sessions. The final run repeated validation and completed all graph/output
  assertions; this durable summary avoids depending solely on temporary evidence.
- Delegated research failed without findings; no unverified agent output is used.

## Current project graph and resolved package inventory

All project paths below end in `<project-name>.csproj` within the named directory.
Declared references equal regenerated `restore.frameworks.net10.0.projectReferences`:

| Project directory | Direct project references |
|---|---|
| `src/LicenseManager.Api` | Application, Infrastructure |
| `src/LicenseManager.Application` | Domain |
| `src/LicenseManager.Domain` | None |
| `src/LicenseManager.Infrastructure` | Application |
| `src/LicenseManager.Web` | None |
| `tests/LicenseManager.UnitTests` | Application, Domain |

- Fresh Web graph has no API reference and no OpenAPI packages. It contains only
  SDK-implicit `Microsoft.AspNetCore.App.Internal.Assets/10.0.11`.
- Fresh API graph resolves `Microsoft.AspNetCore.OpenApi/10.0.11` and
  `Microsoft.OpenApi/2.7.5`, plus its declared project dependencies.
- Domain/Application/Infrastructure have no NuGet packages of their own.
- Existing ignored graphs refer to a previous checkout and an obsolete Web→API
  reference. These files were preserved, not cleaned or repaired. New validation
  used neither that reference nor their compiled outputs.
- All six regenerated graphs name the current project paths, list only the
  isolated package folder/feed/config, and contain no prior checkout path.
- Both configurations produced six fresh assemblies. All 544 entries in the 12
  generated `*.FileListAbsolute.txt` files are under `$RUN/artifacts`; test banners
  and TRX refer to the isolated test assembly. Existing bin/obj hashes/mtimes match.

All 17 distinct resolved packages (also the 17 locally seeded archives):

| Package | Version | Role | Cached upstream metadata license |
|---|---|---|---|
| Microsoft.AspNetCore.OpenApi | 10.0.11 | Direct API | MIT |
| Microsoft.OpenApi | 2.7.5 | API transitive | MIT |
| Microsoft.AspNetCore.App.Internal.Assets | 10.0.11 | SDK-implicit Web | MIT |
| Microsoft.NET.Test.Sdk | 17.14.1 | Direct tests | MIT |
| coverlet.collector | 6.0.4 | Direct tests | MIT |
| xunit | 2.9.3 | Direct tests | Apache-2.0 |
| xunit.runner.visualstudio | 3.1.4 | Direct tests | Apache-2.0 |
| Microsoft.CodeCoverage | 17.14.1 | Test transitive | MIT |
| Microsoft.TestPlatform.ObjectModel | 17.14.1 | Test transitive | MIT |
| Microsoft.TestPlatform.TestHost | 17.14.1 | Test transitive | MIT |
| Newtonsoft.Json | 13.0.3 | Test transitive | MIT |
| xunit.abstractions | 2.0.3 | Test transitive | Legacy upstream license URL; verify separately |
| xunit.analyzers | 1.18.0 | Test transitive | Apache-2.0 |
| xunit.assert | 2.9.3 | Test transitive | Apache-2.0 |
| xunit.core | 2.9.3 | Test transitive | Apache-2.0 |
| xunit.extensibility.core | 2.9.3 | Test transitive | Apache-2.0 |
| xunit.extensibility.execution | 2.9.3 | Test transitive | Apache-2.0 |

These are compatibility observations, not vulnerability clearance, upgrade
recommendations or a complete redistribution/legal review. No reference changed.

## Preservation evidence

Before documentation edits, all 418 existing files matched their fresh snapshot
in SHA-256, size and nanosecond modification time. This includes 330 existing
generated files and 88 tracked baseline files. The five existing approved state
records may subsequently change; 413 existing non-operational files remain protected.

Aggregate method: SHA-256 of UTF-8 `json.dumps(mapping, sort_keys=True,
separators=(',', ':'))`, mapping relative paths to `{sha256, size, mtime_ns}`.

| Set | Count | Before/after aggregate SHA-256 |
|---|---|---|
| All existing files, pre-documentation | 418 | `984fad40deae850effe3e3ada4fdf600cefd13a2627bc258b2e08e711a60b360` |
| Protected existing files | 413 | `0959ed89f2b0c01b08607cf12f4649effa2197d374143e45d228e4d098497d48` |
| Existing bin/obj files | 330 | `67b845908ea88ab165e81a6539fd0c8b9d1a7236d95c5a06287c9685d486f72a` |

Immutable-file SHA-256 values (also equal the WU-01 recorded originals):

```text
CLAUDE.md       353acb295f219a9e00564e32640ee0a8c64452cec0d164e3a9e012a5e9a50b6e
plan.md         9a0d5599b060d3581b313998cf229fe21de9970284d0ce0682e9e15db71b5d7b
architecture.md 086b7a5ff5df879c7ce276e53cae6d9374a172a71deccdb3f48738ff0daee270
design.md       0048769e55251d6332ad6073c0ff3d5279e699abacb9ce108c709c1178dbac65
```

## Official-source dependency research

Research date: 2026-11-25. Only documentation, license text and package metadata
were fetched online by research tools outside the restore/build/test sandbox.
No `.nupkg`, dependency binary or replacement asset was downloaded. Examples of
absent-library versions below are research observations, NOT approved selections.

### Present dependencies

| Subject | Verified facts / maintenance implication | Official source |
|---|---|---|
| .NET 10 | LTS through November 2028. Release metadata observed runtime 10.0.15 and SDK 10.0.404, newer than installed 10.0.11/10.0.111. Exact pin/servicing policy needs approval; no upgrade made. SDK feature bands differ; do not conflate package, SDK and runtime versions. | [Support](https://learn.microsoft.com/en-us/dotnet/core/releases-and-support), [10.0 release metadata](https://builds.dotnet.microsoft.com/dotnet/release-metadata/10.0/releases.json) |
| Microsoft.AspNetCore.OpenApi 10.0.11 | net10.0; Microsoft.OpenApi dependency range `[2.7.5,3.0.0)`; actual resolved 2.7.5. MIT. Current build compatibility observed; production exposure/authentication not tested. | [Version metadata](https://api.nuget.org/v3/registration5-semver1/microsoft.aspnetcore.openapi/10.0.11.json) |
| Microsoft.NET.Test.Sdk 17.14.1 | MIT; net8.0 dependency group; TestHost/CodeCoverage >=17.14.1. Actual graph stays 17.14.1. Installed .NET 10 CLI uses VSTest by default; do not mistake its 18.0.2-dev banner for a changed package reference. | [Metadata](https://api.nuget.org/v3/registration5-semver1/microsoft.net.test.sdk/17.14.1.json), [VSTest CLI](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-test-vstest) |
| xunit 2.9.3 / VS runner 3.1.4 | Apache-2.0 metadata; runner has net8.0 assets. This exact pair discovered/executed the v2 test on net10.0. No v3 migration selected and no claim of support longevity or vulnerability clearance. | [Framework metadata](https://api.nuget.org/v3/registration5-semver1/xunit/2.9.3.json), [Runner metadata](https://api.nuget.org/v3/registration5-semver1/xunit.runner.visualstudio/3.1.4.json) |
| coverlet.collector 6.0.4 | MIT; version-tagged README requires SDK >=6.0.316 and Test.Sdk >=17.5.0. Installed versions exceed those minima; coverage collection itself was Not Run. No extra collector/tool added. | [Metadata](https://api.nuget.org/v3/registration5-semver1/coverlet.collector/6.0.4.json), [v6.0.4 README](https://github.com/coverlet-coverage/coverlet/blob/v6.0.4/README.md) |
| xunit.abstractions 2.0.3 | Old package uses a mutable legacy license URL rather than SPDX metadata; current upstream repository says Apache-2.0. This is not a version-pinned redistribution clearance. Verify exact-package notices if distributed. | [Metadata](https://api.nuget.org/v3/registration5-semver1/xunit.abstractions/2.0.3.json), [Upstream license](https://github.com/xunit/abstractions.xunit/blob/main/license.txt) |

Package metadata endpoints above were followed to their official `catalogEntry`
JSON to inspect dependency groups/license fields. Local restored `.nuspec` files
independently supplied the complete 17-package inventory. Third-party licenses
do not grant a license to this application's own source.

### Required baseline technologies not yet configured

| Technology | Compatibility, license and operational finding | Official source |
|---|---|---|
| EF Core / PostgreSQL provider | EF Core 10 requires .NET10 and is MIT. Npgsql EF provider 10.0.0 targets net10.0, requires EF Core/Relational `[10.0.0,11.0.0)` and Npgsql >=10.0.0, under PostgreSQL license. Provider, EF, driver and PostgreSQL server versions need a coherent approved matrix; no DB/migration verification performed. | [EF10](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-10.0/whatsnew), [EF metadata](https://api.nuget.org/v3/registration5-semver1/microsoft.entityframeworkcore/10.0.0.json), [Provider metadata](https://api.nuget.org/v3/registration5-semver1/npgsql.entityframeworkcore.postgresql/10.0.0.json), [Provider release notes](https://www.npgsql.org/efcore/release-notes/10.0.html), [License](https://github.com/npgsql/efcore.pg/blob/v10.0.0/LICENSE) |
| Identity / SignalR | ASP.NET Core supplies server components; availability in the framework is not application configuration. Identity EF persistence, secure cookies, API authorization and notification persistence remain absent. Do not copy template self-registration, email recovery, MFA, SQL Server, direct UI persistence or cloud SignalR examples into this project. Microsoft framework licensing follows MIT metadata; no separate cloud product is required by the baseline. | [.NET10 Identity guidance](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-10.0), [.NET10 SignalR](https://learn.microsoft.com/en-us/aspnet/core/signalr/introduction?view=aspnetcore-10.0) |
| MediatR | v13.0.0 metadata has net8/net9/netstandard2 assets; source license is RPL1.5 with a separate vendor license route. v12.5.0 source is Apache-2.0. Newer licensing has commercial/source-disclosure implications requiring owner/legal review, and air-gapped provisioning must be verified. An older license is not proof of ongoing maintenance. Do not silently choose an older version, buy a license, suppress warnings or replace the mandated mediator. | [13 metadata](https://api.nuget.org/v3/registration5-semver1/mediatr/13.0.0.json), [13 license](https://github.com/LuckyPennySoftware/MediatR/blob/v13.0.0/LICENSE.md), [12.5 license](https://github.com/LuckyPennySoftware/MediatR/blob/v12.5.0/LICENSE), [Current upstream guidance](https://github.com/LuckyPennySoftware/MediatR#setting-the-license-key) |
| Serilog | Serilog.AspNetCore 10.0.0 explicitly has net10.0 assets, Apache-2.0; upstream recommends matching integration major to target framework. Appropriate file sinks, redaction, rotation and secure paths need approved configuration. No Serilog packages installed. | [Metadata](https://api.nuget.org/v3/registration5-semver1/serilog.aspnetcore/10.0.0.json), [Versioning](https://github.com/serilog/serilog-aspnetcore), [10 license](https://github.com/serilog/serilog-aspnetcore/blob/v10.0.0/LICENSE) |
| Scalar | Observed Scalar.AspNetCore 3.2.1 metadata targets net10/net11, MIT. Docs say JS assets are local by default but fonts use a CDN by default; current docs also describe a localhost Agent feature. A future air-gapped configuration must avoid external fonts/Agent/proxy and credentials in browser configuration. Package version and API-reference exposure policy remain open. | [Metadata](https://api.nuget.org/v3/registration5-semver1/scalar.aspnetcore/3.2.1.json), [Integration/assets](https://guides.scalar.com/scalar/scalar-api-references/integrations/net-aspnet-core), [License](https://github.com/scalar/scalar/blob/main/LICENSE) |
| Hangfire + PostgreSQL storage | Hangfire.Core 1.8.20 has netstandard2 assets; source offers LGPLv3-or-later or commercial terms, not an assumption of MIT. PostgreSQL storage is independently maintained: observed Hangfire.PostgreSql 1.21.1 targets netstandard2, requires Hangfire.Core >=1.8.0 and Npgsql >=6.0.11, and adds Dapper/Dapper.AOT. Upstream adapter says LGPLv3. Its broad lower bound does not prove Npgsql10 runtime compatibility. Schema auto-preparation and dashboard authorization require explicit decisions before startup. | [Core metadata](https://api.nuget.org/v3/registration5-semver1/hangfire.core/1.8.20.json), [Core license](https://github.com/HangfireIO/Hangfire/blob/v1.8.20/LICENSE.md), [Storage metadata](https://www.nuget.org/packages/Hangfire.PostgreSql/1.21.1), [Adapter guidance/license](https://github.com/hangfire-postgres/Hangfire.PostgreSql) |

The legacy SemVer1 registration endpoint did not return Hangfire.PostgreSql
1.20.12/1.20.13 (404); this was NOT evidence those releases do not exist. The
official gallery lists them and marks current 1.21.1 as SemVer2 `1.21.1+1`.
Current upstream branches/docs may change and are not release-specific guarantees.
All absent-package compatibility is metadata/documentation research, not a tested
integration. Distribution obligations and commercial eligibility need review at
the exact version selected later; no dependency version or license route adopted.

## Phase 0 readiness against immutable specifications

| Requirement / source | Classification | Actual position |
|---|---|---|
| Existing scaffold builds locally (`plan.md` Phase0) | Passed | Fresh Linux Debug/Release build, existing unit runner works |
| Module-first Clean Architecture (`architecture.md` sections3–5) | Blocked | Only layer-first skeleton; module organization decision pending |
| REST-mediated CQRS/backend baseline (`CLAUDE.md`, architecture sections2/6) | Blocked | API skeleton only; no business endpoints/MediatR/EF/PostgreSQL/Identity setup |
| Scalar and safe structured logging (Phase0) | Blocked | OpenAPI registered for development; Scalar/Serilog absent |
| Local non-secret startup and configuration (Phase0) | Not Run | Safe example exists; no app or DB service started; TLS/config contracts TBD |
| Arabic/English translationKeys, RTL/LTR, themes and responsive shell (`design.md`) | Blocked | English sample UI; no translation/theme foundations or design acceptance |
| Formatting/analyzer policy (Phase0) | Blocked | SDK/package analyzers run during builds, but no agreed repository formatting/analyzer policy |
| Unit scaffold (Phase0) | Passed | Runner only; business tests absent because business implementation absent |
| Secret/config/template safeguards (WU-01) | Passed | Existing safeguards preserved; final WU-02 staged review is separate |
| Runtime performance baseline / accessibility (Phase0/design) | Not Run | No service startup, targets, UI verification or performance suite authorized |
| Windows/native deployment / infrastructure reliability | Not Run | Cross-platform support not inferred from local compilation |

**Verdict:** scaffold-level reproducibility Passed; full Phase0/application
foundation readiness Blocked. No missing cached package or source-code compile
defect blocks this assessment. Old ignored artifacts remain unsuitable for reuse.

## Architectural options — proposed only

1. **Hosting:** co-host API/Web in one composition root while retaining the REST
   boundary, or keep separate processes with an explicit same-origin/reverse-proxy
   and authenticated server-to-API design. Co-hosting may simplify native deployment
   and cookie boundaries; separate processes add service/config/trust complexity.
   Neither option permits injecting handlers/DbContext directly into UI.
2. **Modules:** group module-owned Domain/Application/Infrastructure code within a
   lean project set, or split only demonstrated boundaries into separate projects.
   The first avoids an explosion of empty projects; the second strengthens compile
   boundaries at higher maintenance cost. Current global layers are not approval
   to scatter future features or create all possible projects in advance.
3. **MediatR/version policy:** owner review of a maintained vendor licensing route
   versus an older permissive release with explicit maintenance/security risks.
   Replacing MediatR would change the baseline and needs separate approval.

## Prioritized next work (NOT APPROVED)

**WU-03 — Hosting/contracts and minimal API foundation.** Proposed implementation
slice: minimal composition root preserving REST separation, safe configuration and
error contracts, Serilog and air-gap-safe Scalar/OpenAPI. Before implementation,
obtain explicit approval for hosting/authenticated REST/cookie-CSRF boundaries,
minimum module organization, exact dependency/licensing matrix, SDK servicing
policy and API-reference exposure. WU-02 presents options, not adopted decisions.

- Priority1: resolve the security/licensing/topology prerequisites before adding
  packages or coupling UI to an API deployment shape.
- Priority2: approved minimal host/API composition, configuration, Serilog and
  air-gap-safe Scalar setup, with build/unit and separately authorized smoke checks.
- Priority3: approved EF/PostgreSQL/Identity foundations and bilingual shell slices;
  retain unit-only scope and seek permission for needed infrastructure verification.
- Proposed WU-03 acceptance: approved choices mapped to immutable specs; API/UI
  boundary respected; safe missing-configuration behavior, secret-safe logging and
  local API-reference assets; focused unit checks and Debug/Release builds. Runtime
  smoke checks, packages and affected files must be explicitly included in its
  future full approval proposal. No business modules/DB/auth implementation or
  WU-03 execution permission is implied here.

## Evidence retention and Git boundary

This file is the durable sanitized evidence: exact command templates, isolation
controls, versions/graph, diagnostics/exit codes/test counters, hashes, sources,
limitations and proposals. Raw command JSON, feed hashes, full preservation map,
logs, temporary packages and TRX remain local under `$RUN`; not commit candidates.
No logs, caches, credentials, sources of other projects or global personal config
are copied into this repository. No persistent tool/test infrastructure was added.

Only six approved operational Markdown paths changed. Independent read-only review
found no blocking issue (did not reproduce execution/research). Parent reviewed the
full staged diff and ran `python3 /tmp/opencode/wu02-doc-gates.py`: Passed, exit0.
Protected/generated aggregates match; exact six staged blobs equal reviewed files;
targeted credential/path review found no apparent secrets or private paths. This
is not an exhaustive secret scan. Both `git diff --check` and
`git diff --cached --check` Passed, exit0; no whitespace exception required. These
gates were repeated after final record updates and before the local commit.

Authorized local commit: `docs: record reproducible foundation assessment`; no
push authorized. Actual commit identity/post-commit clean-state verification is
reported separately and can be checked in Git. WU-03 remains unapproved/unstarted.
