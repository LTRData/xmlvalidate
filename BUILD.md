# Building and verifying xmlvalidate

Use a .NET 11 SDK for the current XML/JSON project restore graph, which declares net35, net40, netstandard2.0 and net8.0 through net11.0. Select a runnable target and install the matching runtime. .NET Standard is an API compatibility target, not a standalone runtime. Legacy targets need the appropriate reference assemblies.

```sh
dotnet build xmlvalidate/xmlvalidate.csproj -c Release -f net11.0
dotnet build jsonvalidate/jsonvalidate.csproj -c Release -f net11.0
```

The net10.0 examples in README remain valid with the appropriate runtime. Directory.Build.props places outputs in root Release/<framework>/ or Debug/<framework>/. jsonvalidate restores a floating Newtonsoft.Json package; record the resolved version. The xmlvalidate.sln solution includes jsvalidate, which declares net20/net40 and references Microsoft.JScript and Newtonsoft.Json. Build that tool only with a suitable Windows .NET Framework environment and reference assemblies. For example, after arranging those prerequisites, select net40 explicitly:

```powershell
dotnet build jsvalidate/jsvalidate.csproj -c Release -f net40
```

A successful modern XML/JSON build does not verify the legacy compiler or execution path. There is no checked-in automated test suite. Use focused fixtures for well-formed and malformed XML/JSON, Unicode/encoding, whitespace, multiple arguments, stdin, empty inputs and JSON/XML conversion shapes. Verify stdout and stderr separately: caught XML/JSON parser failures set `Environment.ExitCode` from exception HRESULTs, whose process-visible representation depends on the platform. Test any deliberate change to that contract. For URI inputs use controlled local resources. If changing JScript.NET, exercise harmless synthetic compilation/execution and diagnostic cases in an isolated Windows environment; do not execute untrusted source. Record exact commands, frameworks, package versions, output and unavailable configurations.
