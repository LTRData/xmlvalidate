# xmlvalidate agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Independent command-line parsers/formatters and a historical JScript.NET compiler/execution tool.

- Preserve distinct input conventions: xmlvalidate accepts file paths or URIs; jsonvalidate and jsvalidate accept literal document/source arguments; all can read standard input. Preserve stdout/stderr, formatting, option casing and exit-code behavior unless intentionally changed.
- XML and JSON validation here means successful parsing, not schema validation. Use the existing XML and Json.NET APIs; do not implement a competing parser or promise round-trip fidelity for JSON/XML conversion.
- Treat input as untrusted. Review XML external resource resolution, parser settings, resource use and conversion boundaries; do not silently broaden network or filesystem access. Use controlled local fixtures rather than external endpoints for tests.
- jsvalidate compiles and executes supplied source with the process's permissions. It is not a syntax-only validator, a sandbox, or a modern JavaScript engine. Never execute untrusted samples as part of tests; use harmless synthetic code in an isolated environment. Do not silently change its execution semantics or replace the engine.
- Preserve .NET Framework and .NET Standard targets and conditional compatibility paths; the XML/JSON projects also target .NET 11. Keep JScript.NET Framework-only unless a deliberate redesign is approved.
- Follow existing code style, nullable and documentation requirements; report warnings and actual verification rather than weakening checks. Preserve MIT and third-party terms; do not change versions, publishing, signing or merge PRs without authorization.
