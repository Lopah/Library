# Lopah Library

Shared API, OpenAPI, validation, and utility libraries targeting .NET 11.

| Package | Purpose |
| --- | --- |
| `Lopah.AspNetCore.Api` | ASP.NET Core middleware and registration extensions |
| `Lopah.AspNetCore.OpenApi` | Swagger configuration, attributes, and filters |
| `Lopah.AspNetCore.Utilities` | Extensions, JSON converters, and naming policies |
| `Lopah.AspNetCore.Validation` | Reusable validation attributes |

See the [changelog](https://github.com/Lopah/Library/blob/main/CHANGELOG.md)
for release history and the migration notes below before upgrading.

## Development

The SDK is pinned to **11.0.100** in `global.json`, with SDK roll-forward disabled.
Forgejo Actions installs that same version from `global.json`.

Local tools are pinned in `.config/dotnet-tools.json`:

| Tool | Version |
| --- | --- |
| GitVersion | 7.0.1 |
| ReportGenerator | 5.6.3 |

Keep GitVersion last in the manifest. With .NET SDK 11.0.101, a cold
`dotnet tool restore` that restores GitVersion 7 first fails to restore the tool
listed after it.

```sh
dotnet tool restore
dotnet restore Lopah.Library.sln
dotnet build Lopah.Library.sln --configuration Release
dotnet test Lopah.Library.sln --configuration Release
dotnet pack Lopah.Library.sln --configuration Release --no-build --output artifacts/packages
```

To collect coverage and generate an HTML report:

```sh
dotnet test Lopah.Library.sln --configuration Release --no-build --collect "XPlat Code Coverage" --results-directory artifacts/test-results
dotnet tool run reportgenerator -- "-reports:artifacts/test-results/**/coverage.cobertura.xml" "-targetdir:artifacts/coverage"
```

The HTML report is written to `artifacts/coverage/index.html`.

The GitVersion 7 configuration retains the Mainline calculation strategy, the
existing `main` branch mapping, and the repository's commit-message increment
rules. Inspect the calculated version with:

```sh
dotnet tool run dotnet-gitversion -- --no-fetch --output json
```

## Forgejo Actions

`.forgejo/workflows/ci.yml` uses plain .NET CLI commands to restore, version,
build, test, collect coverage, and pack all four libraries. It runs for pull
requests and for pushes to the publishing branches below, and uploads packages,
test results, and coverage as workflow artifacts.

Pushes to `main`, `master`, `release/**`, and `hotfix/**` also publish packages to
nuget.org and create a Forgejo release with the packages attached. Configure the
repository secret `NUGET_API_KEY` for nuget.org publishing. Forgejo releases use
the workflow's automatic repository token.

Scope `NUGET_API_KEY` to the four package IDs and the required push operations,
set an expiry, and rotate it before expiry. Do not expose it to untrusted pull
requests. NuGet trusted publishing has no documented direct Forgejo integration,
so this workflow retains API-key authentication. Nuget.org repository-signs
uploaded packages; the workflow does not add an author signature or require an
author-signing certificate.

Pull requests run on the shared `ubuntu-22.04` runners. Pushes run on `trusted`
runners, which take one job and exit, so nothing left behind by a pull request
can reach a published package. Both use the prebuilt image from
[lopah/ci-images](https://git.lopah.eu/lopah/ci-images), which must contain the
SDK pinned in `global.json`. Package versions use GitVersion's
`MajorMinorPatch`; the informational version records the GitVersion metadata.

### Package documentation

All four packages embed this README and link to the public GitHub mirror for
their source repository and project page. NuGet has no separate changelog-file
metadata. Its standard
[`PackageReleaseNotes`](https://learn.microsoft.com/en-us/nuget/reference/msbuild-targets#pack-target)
property supplies the
[`releaseNotes`](https://learn.microsoft.com/en-us/nuget/reference/nuspec#releasenotes)
metadata; these packages use it to link to `CHANGELOG.md` on GitHub.

A normal `dotnet pack` includes this metadata without a generator or custom
release-note target. Forgejo releases continue to use `CHANGELOG.md` directly.
Documentation updates require a new package version to appear on NuGet.

## Versioned Swagger configuration

Swagger uses Swashbuckle 11, OpenAPI 3.1, and `Asp.Versioning.Mvc.ApiExplorer`.
API versions are read from URL segments, with one document per API version.

Register controller and documentation services in the consuming application:

```csharp
using Api.Extensions;
using Asp.Versioning.ApiExplorer;
using Microsoft.Extensions.Options;
using OpenApi.Options;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers()
    .AddJsonOptions(options => options.AddApiJsonOptions());
builder.Services.AddVersionedOpenApi(builder.Configuration);

var app = builder.Build();
app.UseVersionedOpenApi(
    app.Services.GetRequiredService<IApiVersionDescriptionProvider>(),
    app.Services.GetRequiredService<IOptions<OpenApiOptions>>());
app.MapControllers();
app.Run();
```

Example application configuration:

```json
{
  "OpenApiOptions": {
    "OpenApiInfo": {
      "Title": "Example API",
      "Description": "Example API contracts",
      "Contact": {
        "Name": "API team",
        "Email": "api@example.com",
        "Url": "https://example.com"
      },
      "Licence": {
        "Name": "MIT",
        "Url": "https://opensource.org/licenses/MIT"
      }
    },
    "Security": {
      "ApiKey": {
        "HeaderName": "X-Api-Key",
        "Description": "API key"
      }
    },
    "DefaultApiVersion": { "Major": 1, "Minor": 0 },
    "RoutePrefix": "swagger",
    "RouteTemplate": "api/contracts/{documentName}/openapi.json"
  }
}
```

Controllers use attributes from `Asp.Versioning`, such as `[ApiVersion("1.0")]`,
and routes such as `[Route("api/v{version:apiVersion}/[controller]")]`.
Documentation endpoints appear at `/api/contracts/v1/openapi.json`; the UI
defaults to `/swagger`. Set `RoutePrefix` to an empty string to serve it at the
application root. UI document links also work under `UsePathBase`.

OAuth flows can be configured instead of `Security.ApiKey`, using the existing
`AuthorizationCode`, `ClientCredentials`, or `Implicit` options. Authorization
code flows enable PKCE in the UI. Security requirements respect `[Authorize]`
and `[AllowAnonymous]`. Set `DisableSwagger` to `true` to disable documentation
while retaining API versioning.

Enable `GenerateDocumentationFile` in the consuming application's project to
include XML comments in the generated documents.

## Migration notes

- All library and test projects now target `net11.0`. Consuming applications must
  upgrade to .NET 11 before updating these packages.
- Automation runs through Forgejo Actions and the .NET CLI.
- ASP.NET Core APIs come from the `Microsoft.AspNetCore.App` shared framework.
  JSON configuration uses System.Text.Json; the legacy Newtonsoft-based MVC
  formatter and unused Macross JSON package have been removed.
- Replace `Microsoft.AspNetCore.Mvc.Versioning` imports with `Asp.Versioning`
  and versioned API explorer imports with `Asp.Versioning.ApiExplorer`.
- OpenAPI model types now live in `Microsoft.OpenApi`. Custom schema filters
  accept `IOpenApiSchema` and mutate concrete `OpenApiSchema` instances;
  schema types use `JsonSchemaType` instead of strings.
- Date-only converters are documented as `date`, timestamp converters as
  `date-time`, and ETag response headers as strings.
- Swashbuckle 11 uses Microsoft.OpenApi 3. Recompile custom filters, and
  upgrade any direct Swashbuckle or Microsoft.OpenApi references to the same
  major versions. `Content` collections now hold `IOpenApiMediaType`; create
  and mutate `OpenApiMediaType` instances. `OpenApiSchema.Example` is obsolete
  in favor of `Examples`. See the
  [Swashbuckle 11 migration guide](https://github.com/domaindrivendev/Swashbuckle.AspNetCore/blob/master/docs/migrating-to-v11.md).
  Generated documents remain OpenAPI 3.1.
