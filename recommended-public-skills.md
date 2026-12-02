# Recommended public skills

Public skills that complement the Indice skills in this repository. Install only the groups that match the repo you work in. Every installed skill adds its description to the agent's context, and skills with the same `name` overwrite each other.

All commands install into the current project. Add `-g` to install globally, `-a github-copilot` (or `-a claude-code`, …) to target specific agents, and `-y` to skip prompts. Run `npx skills add <owner/repo> --list` to confirm the available skill names before installing.

## Everyone (.NET and Angular product repos)

| Skill | What it adds | Command |
| --- | --- | --- |
| `daisyui` | Official daisyUI 5 components, colors, themes, and config. Use with `angular-ux`. Replaces the `llms.txt` link | `npx skills add saadeghi/daisyui --skill daisyui` |
| `security-audit` | Source-first workflow for finding real vulnerabilities, with evidence, safe reproduction, and smallest fix. Complements the `security-owasp` rules | `npx skills add cloudflare/security-audit-skill --skill security-audit` |
| `optimizing-ef-core-queries` | EF Core performance and correctness review: round-trips, tracking, hidden `SaveChanges`, memory-heavy queries | `npx skills add dotnet/skills --skill optimizing-ef-core-queries` |
| `analyzing-dotnet-performance` | Scans .NET code for about 50 performance anti-patterns (async, memory, LINQ, serialization, I/O) | `npx skills add dotnet/skills --skill analyzing-dotnet-performance` |
| `microbenchmarking` | Create, run, and review BenchmarkDotNet benchmarks | `npx skills add dotnet/skills --skill microbenchmarking` |
| `test-anti-patterns` | Severity-ranked audit of a test suite: missing assertions, flaky tests, swallowed exceptions. Works with any test framework | `npx skills add dotnet/skills --skill test-anti-patterns` |
| `migrate-xunit-to-xunit-v3` | Migrate test projects from xUnit v2 to xunit.v3 | `npx skills add dotnet/skills --skill migrate-xunit-to-xunit-v3` |
| `migrate-dotnet9-to-dotnet10` | Upgrade net9.0 to net10.0 and fix breaking changes | `npx skills add dotnet/skills --skill migrate-dotnet9-to-dotnet10` |
| `migrate-dotnet10-to-dotnet11` | Upgrade net10.0 to net11.0 and fix breaking changes | `npx skills add dotnet/skills --skill migrate-dotnet10-to-dotnet11` |
| `convert-to-cpm` | Convert a solution to Central Package Management (`Directory.Packages.props`) | `npx skills add dotnet/skills --skill convert-to-cpm` |

All at once:

```bash
npx skills add saadeghi/daisyui --skill daisyui
npx skills add cloudflare/security-audit-skill --skill security-audit
npx skills add dotnet/skills --skill optimizing-ef-core-queries --skill analyzing-dotnet-performance --skill microbenchmarking --skill test-anti-patterns --skill migrate-xunit-to-xunit-v3 --skill migrate-dotnet9-to-dotnet10 --skill migrate-dotnet10-to-dotnet11 --skill convert-to-cpm
```

## Indice.Platform and NuGet package repos

| Skill | What it adds | Command |
| --- | --- | --- |
| `dotnet-breaking-changes` | Catches silent API and binary breaks before shipping a NuGet library | `npx skills add dotnet/skills --skill dotnet-breaking-changes` |
| `nuget-trusted-publishing` | Keyless NuGet publishing from GitHub Actions with OIDC | `npx skills add dotnet/skills --skill nuget-trusted-publishing` |
| `directory-build-organization` | Organize shared MSBuild settings in `Directory.Build.props` and `Directory.Build.targets` | `npx skills add dotnet/skills --skill directory-build-organization` |
| `template-authoring` | Author and validate `dotnet new` templates (for `Indice.DotNet.Templates.Web`) | `npx skills add dotnet/skills --skill template-authoring` |

```bash
npx skills add dotnet/skills --skill dotnet-breaking-changes --skill nuget-trusted-publishing --skill directory-build-organization --skill template-authoring
```

## IAM repos (hosting Indice IAM)

| Skill | What it adds | Command |
| --- | --- | --- |
| `identityserver-configuration` | Duende IdentityServer clients, resources, scopes, and options | `npx skills add DuendeSoftware/duende-skills --skill identityserver-configuration` |
| `identity-security-hardening` | Key rotation, HTTPS, CORS, CSP, rate limiting, token lifetimes | `npx skills add DuendeSoftware/duende-skills --skill identity-security-hardening` |
| `token-management` | `Duende.AccessTokenManagement`: client and user token caching, refresh, DPoP | `npx skills add DuendeSoftware/duende-skills --skill token-management` |
| `oauth-oidc-protocols` | OAuth 2.0 and OpenID Connect flows and protocol details | `npx skills add DuendeSoftware/duende-skills --skill oauth-oidc-protocols` |
| `aspnetcore-authentication` | ASP.NET Core authentication schemes, OIDC, JWT bearer, and cookies | `npx skills add DuendeSoftware/duende-skills --skill aspnetcore-authentication` |
| `aspnetcore-authorization` | Policy-based and scope-based authorization | `npx skills add DuendeSoftware/duende-skills --skill aspnetcore-authorization` |
| `identityserver-upgrade-v7-to-v8` | Duende IdentityServer v7.4 to v8 migration guide | `npx skills add DuendeSoftware/duende-skills --skill identityserver-upgrade-v7-to-v8` |
| `identityserver4-migration` | IdentityServer4 to Duende migration (pre-net9 branch only) | `npx skills add DuendeSoftware/duende-skills --skill identityserver4-migration` |

```bash
npx skills add DuendeSoftware/duende-skills --skill identityserver-configuration --skill identity-security-hardening --skill token-management --skill oauth-oidc-protocols --skill aspnetcore-authentication --skill aspnetcore-authorization --skill identityserver-upgrade-v7-to-v8
```

Do not install `identityserver-usermanagement`, `identityserver-duende-storage`, or `identityserver-spaces`. They are preview or licensed add-ons that conflict with the `indice-iam` store rules.

## Azure

| Skill | What it adds | Command |
| --- | --- | --- |
| `azure-prepare` | Prepare an app for Azure deployment (infrastructure and deployment plan) | `npx skills add microsoft/azure-skills --skill azure-prepare` |
| `azure-validate` | Validate the deployment plan and infrastructure before deploying | `npx skills add microsoft/azure-skills --skill azure-validate` |
| `azure-deploy` | Run the deployment (`azd`, Bicep, Terraform) with error recovery | `npx skills add microsoft/azure-skills --skill azure-deploy` |
| `azure-diagnostics` | Troubleshoot production issues with AppLens, Azure Monitor, and KQL | `npx skills add microsoft/azure-skills --skill azure-diagnostics` |
| `appinsights-instrumentation` | Application Insights instrumentation patterns | `npx skills add microsoft/azure-skills --skill appinsights-instrumentation` |
| `azure-messaging` | Troubleshoot Service Bus and Event Hubs SDKs | `npx skills add microsoft/azure-skills --skill azure-messaging` |
| `azure-storage` | Blob, Queue, Table, and File storage guidance | `npx skills add microsoft/azure-skills --skill azure-storage` |
| `cost-analysis` | Analyze actual Azure spend and bill changes | `npx skills add microsoft/azure-skills --skill cost-analysis` |
| `cost-optimization` | Rightsizing, reservations, and savings plans | `npx skills add microsoft/azure-skills --skill cost-optimization` |
| `entra-app-registration` | Register Entra ID apps, permissions, and secrets | `npx skills add microsoft/azure-skills --skill entra-app-registration` |
| `azure-servicebus-dotnet` | Azure Service Bus .NET SDK | `npx skills add microsoft/skills --skill azure-servicebus-dotnet` |
| `azure-identity-dotnet` | Azure.Identity .NET SDK (`DefaultAzureCredential`, managed identity) | `npx skills add microsoft/skills --skill azure-identity-dotnet` |
| `azure-eventgrid-dotnet` | Azure Event Grid .NET SDK | `npx skills add microsoft/skills --skill azure-eventgrid-dotnet` |
| `applicationinsights-web-ts` | Application Insights in the browser (Angular RUM), correlated with backend traces | `npx skills add microsoft/skills --skill applicationinsights-web-ts` |

```bash
npx skills add microsoft/azure-skills --skill azure-prepare --skill azure-validate --skill azure-deploy --skill azure-diagnostics --skill appinsights-instrumentation --skill azure-messaging --skill azure-storage --skill cost-analysis --skill cost-optimization --skill entra-app-registration
npx skills add microsoft/skills --skill azure-servicebus-dotnet --skill azure-identity-dotnet --skill azure-eventgrid-dotnet --skill applicationinsights-web-ts
```

`microsoft/skills` also contains a copy of `microsoft/azure-skills`. Install the general Azure skills from `microsoft/azure-skills` only, and take just the SDK skills from `microsoft/skills`.

## Optional

| Skill | What it adds | Command |
| --- | --- | --- |
| `api-breaking-change-detector` | Detects contract drift between C# DTOs and the generated Angular API clients | `npx skills add github/awesome-copilot --skill api-breaking-change-detector` |
| `github-actions-hardening` | Security review of GitHub Actions workflows | `npx skills add github/awesome-copilot --skill github-actions-hardening` |
| `threat-model-analyst` | STRIDE threat model of a repository or design | `npx skills add github/awesome-copilot --skill threat-model-analyst` |
| `gdpr-compliant` | GDPR practices for APIs, data models, logging, and retention | `npx skills add github/awesome-copilot --skill gdpr-compliant` |
| `create-architectural-decision-record` | Write an ADR | `npx skills add github/awesome-copilot --skill create-architectural-decision-record` |
| `diagnosing-bugs` | Disciplined diagnosis loop for hard bugs and performance regressions | `npx skills add mattpocock/skills --skill diagnosing-bugs` |
| `tdd` | Red-green-refactor workflow with guidance on what makes a good test | `npx skills add mattpocock/skills --skill tdd` |
| `grilling` + `grill-me` | Relentless interview to sharpen a plan or design. `grill-me` calls `grilling`, so install both | `npx skills add mattpocock/skills --skill grilling --skill grill-me` |
| `code-review` | Reviews a branch or PR diff against the repo's documented standards and the originating spec or issue, plus common code smells. Needs no setup | `npx skills add mattpocock/skills --skill code-review` |

## Maintainers of Indice.Skills

| Skill | What it adds | Command |
| --- | --- | --- |
| `skill-creator` | Create and improve skills, run evals, and tune descriptions for triggering | `npx skills add anthropics/skills --skill skill-creator` |
| `writing-for-agents` | How to write skills and `AGENTS.md` files that agents follow reliably | `npx skills add mattpocock/skills --skill writing-for-agents` |

## Avoid

These overlap or conflict with the Indice skills:

- **dotnet/skills `dotnet-webapi`**: generic API defaults that conflict with `indice-web-api`.
- **The MSTest skills**: `writing-mstest-tests` and the `migrate-*-to-mstest` migrations. Indice uses xUnit.
- **anthropics `frontend-design`**: pushes a custom look that conflicts with the daisyUI themes in `angular-ux`.
- **anthropics `webapp-testing`**: uses Python Playwright; Indice uses `Microsoft.Playwright`.
- **awesome-copilot `ef-core`, `csharp-xunit`, `dotnet-best-practices`, and `aspnet-minimal-api-openapi`**: thin, generic tips.
- **karpathy-guidelines**: already covered by `engineering-rules.instructions.md`.

These share a name with a skill recommended above. Skills with the same `name` overwrite each other, so install only the source listed above:

- **awesome-copilot `code-review`**: that repo's internal reviewer for its own submissions. Use mattpocock's (Optional).
- **microsoft/skills `skill-creator`**: specific to writing Azure SDK skills. Use anthropics' (Maintainers).
- **microsoft/skills and awesome-copilot `appinsights-instrumentation`**: the first is an identical copy; the second is an older, shorter fork. Use microsoft/azure-skills' (Azure).
