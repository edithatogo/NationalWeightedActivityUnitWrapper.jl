# Ordered Dependabot retirement — 17 December 2026

This change retires the weekly Dependabot Actions configuration after the
replacement's received configuration and successful hosted dependency extraction.
It does not change Julia source, workflows, dependency versions or GitHub's
separate security-update settings.

## Receiving and execution evidence

- [Onboarding PR 6](https://github.com/edithatogo/NationalWeightedActivityUnitWrapper.jl/pull/6)
  merged at 01:38:18 UTC as `466a8ec40e4067f03f6776e57116accfe6fcbb84`.
  Its received tree is identical to the reviewed candidate.
- [Dependency Dashboard 14](https://github.com/edithatogo/NationalWeightedActivityUnitWrapper.jl/issues/14)
  was updated at 01:39:48 UTC, after that merge. It has no warning or lookup-error
  section and reports the three Actions workflow files and both external hooks.
- The sole configuration inherits `github>edithatogo/renovate-config`, enables
  the pre-commit manager, and requires review with both `automerge` and
  `platformAutomerge` false for every dependency.

## Coverage and PR disposition

| Source | Maintained scope |
| --- | --- |
| `.github/workflows/TagBot.yml` | Renovate detects `JuliaRegistries/TagBot`. |
| `.github/workflows/fair-software.yml` | Renovate detects the pinned FAIR action. |
| `.github/workflows/privacy-secrets.yml` | Renovate detects checkout, harden-runner and the fixed Ubuntu version. The central privacy action remains an immutable, manually qualified tooling pin under the repository-standards privacy standard. |
| `.pre-commit-config.yaml` | Renovate detects Gitleaks and pre-commit-hooks. |
| `Project.toml` | No external Julia dependencies; `Test` is a Julia standard library. The Julia compatibility declaration remains project policy. |

The complete received tree contains one Dependabot configuration, which schedules
only GitHub Actions. The open-PR inventory after onboarding contains no
Dependabot PRs. The only remaining PR is the separate offline-security draft 8;
its explicit qualification boundary remains untouched. No dependency proposal is
closed or represented as merged by this retirement.

The central privacy action's [update requirements](https://github.com/edithatogo/repository-standards/blob/main/docs/privacy-secrets-standard.md#rollout-and-maintenance)
retain source qualification and an explicit consumer-pin update. The shared
preset does not supply a rule that automatically promotes that bare source pin;
its absence from this dashboard is recorded as manual coverage, not automatic
extraction.

## Validation and acceptance

The existing wrapper tests pass before and after the configuration change on
checksum-verified Julia 1.10.13. They test command assembly and the missing-input
guard; they do not qualify an external calculator, clinical outputs or a release.
The onboarding head passed native privacy and FAIR advisory checks. This
retirement candidate still needs its own applicable native checks and exact-head
review before merging.

The issue-2 replacement gate is a successful first hosted run, appropriate
dependency coverage and deliberate disposition of existing Dependabot PRs.
Those observations are dated above. No actual dependency-version update is
claimed, and all future dependency proposals retain their normal review gates.
