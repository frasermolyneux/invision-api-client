# Development Workflows

## Local build and test
- The dev container uses .NET 11 with SDK 11.0.101 and the .NET 10 SDK and runtime.
- Restore/build: `dotnet build src/MX.InvisionCommunity.slnx`
- Validate non-integration tests: `dotnet test src/MX.InvisionCommunity.slnx --filter "FullyQualifiedName!~IntegrationTests"`
- Optional targeted test: `dotnet test src/MX.InvisionCommunity.slnx --filter "FullyQualifiedName~MyTestClass.MyTestMethod"`
- Format validation: `dotnet format src/MX.InvisionCommunity.slnx --verify-no-changes`
- Packages emit on build via `GeneratePackageOnBuild` in the package projects.

## Framework validation
- Both package and test projects target `net10.0` and `net11.0`; run the non-integration tests on both frameworks.
- Build the solution in Release to generate packages containing both framework assets: `dotnet build src/MX.InvisionCommunity.slnx -c Release`.

## Versioning and releases
- Versioning uses Nerdbank.GitVersioning (`version.json`), tagging releases as `v<semver>`.
- The 2.0 release line drops .NET 9 support and supports .NET 10 and 11. Consumers must upgrade their runtime before upgrading these packages.
- MX.Api 3.x with .NET 10 and 11 support must be released before this package line; verify both frameworks against the released dependency. A merge to `main` that changes `src` starts the release workflow automatically.
- Release automation runs via `release-version-and-tag.yml` then `release-publish-nuget.yml` to publish the abstractions, client, and testing packages and their symbols to NuGet.org.
- Publishing uses NuGet Trusted Publishing with the `NUGET_USER` repository or `NuGet` environment variable and the `NuGet` GitHub environment.

## CI/CD workflows
- `build-and-test.yml` builds and runs the repository test projects on changes.
- `pr-verify.yml` validates non-draft pull requests on `opened`, `synchronize`, `reopened`, and `ready_for_review`. Adding or removing labels neither starts a run nor cancels one in progress.
- `codequality.yml` runs static analysis.
- `dependabot-automerge.yml` manages bot updates.
- `release-version-and-tag.yml` and `release-publish-nuget.yml` manage version bumps and NuGet publishing.
