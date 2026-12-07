# CLAUDE.md

## What this is

`Simplepage.Umbraco.SafeMedia`: Simplepage Ltd's open-source (MIT) package that refuses unsafe SVG and PDF uploads in Umbraco (media library and Umbraco Forms file upload fields) and adds a health check for files already stored. Published to NuGet and the Umbraco Marketplace. Targets net10.0, `Umbraco.Cms.Core [17.0.0, 18.0.0)`, PdfPig 0.1.16. Forms is optional and never referenced. Umbraco 13 is not supported; 18 is untested and excluded by the version range.

User-facing behaviour, configuration and compatibility: [README.md](README.md). Corpus rules, back office testing and the pre-tag checklist: [CONTRIBUTING.md](CONTRIBUTING.md). Vault notes: `simplepage-ltd/products/safemedia/`.

## Commands

```bash
dotnet build Simplepage.Umbraco.SafeMedia.sln -c Release
dotnet run --project tests/Simplepage.Umbraco.SafeMedia.Tests -c Release   # corpus runner, ends "N passed, 0 failed"
dotnet pack src/Simplepage.Umbraco.SafeMedia -c Release -o artifacts
dotnet run --project tests/Simplepage.Umbraco.SafeMedia.TestSite           # Umbraco 17.7.2 + Forms 17.6.2, SafeMedia from source
dotnet build tests/Simplepage.Umbraco.SafeMedia.TestSite -p:NoForms=true -o <empty folder>   # prove it boots without Forms
```

The test project is a console corpus runner, not xUnit, so `dotnet test` finds nothing. Regenerate the hostile PDF samples with `python3 generate.py` in `tests/.../corpus/pdf/`. Reject samples are named `name--reason.ext`; the runner fails a sample refused for the wrong reason. Local test site settings go in `appsettings.Local.json` (gitignored).

## Architecture

All under `src/Simplepage.Umbraco.SafeMedia/`.

- `Svg/` and `Pdf/` are the validators: pure, no Umbraco references. The test project compiles them as linked files with no Umbraco packages in scope, so an Umbraco reference here breaks the test build. That is deliberate.
- `Integration/MediaFileInspector.cs` dispatches by file type. Protection layers, outermost first:
  1. `SafeMediaUploadFilter` - MVC filter on Umbraco's `CreateTemporaryFileController` (matched by type name), refuses with the reason.
  2. `SafeMediaFileStreamAnalyzer` - `IFileStreamSecurityAnalyzer`, catches every other temp-file route (yes/no only, generic message).
  3. `SafeMediaSaveGuard` - `MediaSavingNotification` handler, re-checks, cancels, deletes any file the refused save wrote, sends PDF warnings.
  4. `SafeMediaFormsFilter` - MVC filter on Forms' `HandleForm` action, matched by controller name string. Checks `.svg`/`.svgz`/`.pdf` by file name.
- `SafeMediaServingMiddleware` + `ServingOptions` - `nosniff` and, for SVGs, `Content-Security-Policy: sandbox` on files served from the Forms upload folder only.
- `MediaScanner` + `UnsafeMediaHealthCheck` - Settings > Health Check > Security. Reports only, never changes or deletes.
- `SafeMediaComposer` - all registration. Config sections: `Simplepage:SafeMedia:Svg`, `:Pdf`, `:Serving`. Zero config is the secure default; options only widen.
- `wwwroot/App_Plugins/Simplepage.SafeMedia/` - backoffice entry point that shows `X-SafeMedia-Warning`.

PDF uses two methods and both must pass: PdfPig (`PdfSafetyCheck`), then a raw byte scan that ignores the xref (`PdfRawScan`). SVG bombs are bounded by `Svg/SvgReferenceGraph` (`MaxRenderedElements`, default 50,000).

## Releasing

- `.github/workflows/ci.yml` runs on every push and PR (Ubuntu and Windows): secret check, build, corpus, pack.
- `.github/workflows/release.yml` runs on a `v*` tag. It fails unless the tag equals `v` + `<Version>` in the package csproj and `CHANGELOG.md` has a `## X.Y.Z - YYYY-MM-DD` section (that section becomes the GitHub release notes). It publishes via NuGet Trusted Publishing behind the `nuget` environment, which needs Simon's approval, then requests a Marketplace sync once NuGet search shows the version.
- Steps: bump `<Version>`, add the CHANGELOG section, update `Description`/`PackageTags`/README opening if a capability changed (NuGet cannot edit a published version), merge to `main`, then Simon pushes the tag. Agents do not push tags.
- `umbraco-marketplace.json` holds the Marketplace listing; the `umbraco-marketplace` package tag is what makes the Marketplace pick it up.
- Simplepage's own Umbraco sites consume the package from nuget.org. After a release, bump `Simplepage.Umbraco.SafeMedia` in each of them.

## Gotchas

- **2026-10-27 - Cancelling MediaSaving leaves the file publicly served.** Symptom: editor sees the refusal but `/media/.../evil.svg` returns 200. Cause: in v14+ `FileUploadPropertyValueEditor.FromEditor` copies the temp file into media storage before `MediaSavingNotification`. Fix: refuse at temp-file upload (layers 1 and 2); the save guard deletes what a refused save wrote. After any `Integration/` change, check `wwwroot/media/` on disk, not just the message.
- **2026-10-27 - Upload toast shows the ProblemDetails title only.** The back office renders `title`, not `detail`, so the full reason goes in `Title`.
- **2026-10-27 - Health check messages are rendered as HTML.** v17 renders `HealthCheckStatus.Message` with `unsafeHTML` and media names are editor-controlled. `WebUtility.HtmlEncode` everything.
- **2026-10-27 - Content after `<style>` never inspected.** Symptom: `<style>..</style><script>..</script>` accepted. Cause: `ReadElementContentAsString()` leaves the reader on the next node and the loop's `Read()` skips it. Fix: collect style text from Text/CDATA nodes and check at the end tag.
- **2026-10-28 - Warnings on new media vanish in Umbraco 17.7.** Symptom: 201 response carries `Umb-Notifications` but no toast. Cause: the back office rebuilds 201 responses keeping only `x-` headers (fixed upstream in 17.8.0 and 18.3.0). Fix: for a new item (`!media.HasIdentity`) send `X-SafeMedia-Warning`, shown by the `App_Plugins` entry point.
- **2026-10-28 - Fail-closed catches hide bugs.** Symptom: every PDF refused as "could not be read". Cause: `FirstOrDefault()` over `IndirectReference` structs returns `0 0 R`, which passed a `>= 0` check and made PdfPig throw. Fix: work list instead. Run real accept samples early.
- **2026-10-28 - Raw tokeniser must return to "expect key" after every value, numbers included.** Otherwise `/Filter /FlateDecode` after `/First 33` is missed and object streams are scanned compressed.
- **2026-10-28 - SVG bomb (GHSA-5f39-6hx3-pgrw).** Symptom: 2 KB of nested `<use>` hung Chrome. Cause: the allowlist checks which elements exist, not how far they expand. Fix (1.2.1): reference graph with `MaxRenderedElements`. Keep the walk iterative with precomputed edges - recursion overflowed the stack and per-visit edge building was quadratic.
- **2026-10-28 - README relative links break on NuGet and the Marketplace.** The packaged README is shown outside GitHub. Use absolute GitHub URLs.
- **2026-10-28 - Marketplace sync too early sees the old version.** NuGet search updates last. `release.yml` waits for search to report the version, plus 5 minutes.
- **2026-10-28 - The Umbraco installer writes secrets into the test site's `appsettings.json`.** `Imaging:HMACSecretKey` and `Global:Id`. CI fails on a committed `HMACSecretKey` value. Discard those changes before committing.
- Forms type-load failure (2026-11-11) and fresh-clone "Boot failed" (2026-11-12): see the Gotchas section of CONTRIBUTING.md.
