# Repository Guidelines

## Project Structure & Module Organization

This workspace groups several related Laghaim codebases rather than one Git repository. `KR-Client/` contains the game client and engine; `KR-Server/` and `KR-Dev-Server/` contain production and development server solutions; `KR-Client-Tools/` and `KR-Server-Tools/` contain companion utilities. `boost_1_66_0/` is a vendored Boost dependency. `Laghaimresult/` contains server output/runtime files. Keep changes scoped to the relevant project and avoid editing generated binaries, runtime data, or vendored Boost unless the task requires it.

## Build, Test, and Development Commands

Build Windows projects from their solution files with Visual Studio or MSBuild, for example:

```powershell
msbuild KR-Server\Laghaim.sln /p:Configuration=Release
msbuild KR-Client\Laghaim_Client\Laghaim_2010.sln /p:Configuration=Release
```

The server trees also provide GNU make files; from `KR-Server/` or `KR-Dev-Server/`, run `make` where the required compiler and libraries are installed. Project-specific tools have their own `.sln` files. There is no single workspace-wide build or test command; build the affected solution and run its executable or available project checks manually.

## Coding Style & Naming Conventions

Most application code is legacy C++ organized into Visual Studio projects, with some C# utilities. Match the surrounding file’s formatting, naming, and language version; avoid broad reformatting. Preserve project-relative include paths and configuration assumptions. Use the existing project naming patterns (for example, `Laghaim_*.sln` and tool-specific solution names).

## Testing Guidelines

No unified test framework or coverage requirement is defined at this workspace root. When changing a component, build its solution/configuration and exercise the affected behavior or tool. Keep any new tests alongside the owning project and follow its existing conventions.

## Commit & Pull Request Guidelines

This workspace root has no Git history, so no repository commit convention can be inferred. If a project has its own Git metadata, follow its established history; otherwise use a short imperative subject that names the component. Pull requests should describe the affected project, summarize behavior changes, list build or manual verification performed, and include relevant screenshots or logs for visible/tool changes.

## Configuration & Runtime Data

Server outputs and runtime assets may contain environment-specific settings. Do not commit credentials, local machine paths, or generated runtime changes. Keep configuration edits narrowly scoped and state any required setup in the change description.
