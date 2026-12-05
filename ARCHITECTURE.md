# xmlvalidate architecture

Independent command-line parsers/formatters and a historical JScript.NET compiler/execution tool.

| Project | Responsibility |
| --- | --- |
| xmlvalidate | Load XML from paths/URIs or stdin and print formatted XML |
| jsonvalidate | Parse literal JSON or stdin, format it or convert JSON/XML through Json.NET |
| jsvalidate | Compile legacy JScript.NET source in memory and invoke its entry point |

Each project owns its own CLI, parser invocation and output. Parsing success does not establish XSD/JSON Schema conformance. JSON/XML conversion follows Json.NET's mapping, including wrapper elements; it is not an exact representation-preserving round trip. Multiple arguments can produce multiple documents without separators. Preserve option and argument distinctions.

The JScript.NET project is a separate legacy execution tool, not a shared parsing layer. Its Framework compiler and runtime dependencies are not replaceable merely by choosing a newer .NET target. Executed code has the application's permissions; no sandbox is supplied. Distinguish compiler diagnostics from executed-program output and preserve documented exit-code limitations unless explicitly correcting them.

The projects share build settings rather than a runtime framework. Keep application-specific parsing/formatting orchestration here and reusable parser functionality in the underlying libraries.
