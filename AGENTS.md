# Repository Guidelines

## Project Structure & Module Organization

This repository is currently initialized with Git and a Visual Studio/.NET-oriented `.gitignore`. No application source, tests, or build files are present yet. When adding code, keep the root focused on repository-level files such as `README.md`, `.gitignore`, solution files, and CI configuration.

Recommended layout for future .NET work:

- `src/` for production projects, grouped by service or application.
- `tests/` for automated test projects that mirror `src/` structure.
- `docs/` for architecture notes, API documentation, and operational guides.
- `assets/` only for static project assets that must be versioned.

Example: `src/LLM.Wiki.Api/` and `tests/LLM.Wiki.Api.Tests/`.

## Build, Test, and Development Commands

No build system is committed yet. Add commands here when a solution, project, or package manifest is introduced.

Expected future commands:

- `dotnet build` builds all .NET projects from the solution or current directory.
- `dotnet test` runs all discovered .NET test projects.
- `dotnet run --project src/<ProjectName>` starts a local app when applicable.

Do not document commands that are not supported by committed files.

## Coding Style & Naming Conventions

For C# projects, use four-space indentation, nullable reference types where practical, and clear names that describe domain behavior. Use `PascalCase` for public types and members, `camelCase` for local variables and parameters, and `Async` suffixes for asynchronous methods.

Keep namespaces aligned with folder structure. Prefer small, testable classes over broad utility objects. If frontend code is added, use strongly typed TypeScript and keep component, service, and model names explicit.

## Testing Guidelines

Place tests under `tests/` and name test projects with the `.Tests` suffix. Prefer xUnit for .NET tests unless the repository adopts another framework. Use descriptive test names that state the scenario and expected result, for example `GetPage_WhenPageExists_ReturnsContent`.

Run the full test suite before opening a pull request once test projects exist.

## Commit & Pull Request Guidelines

Current history contains a single initialization commit, so no strict convention is established. Use concise, imperative commit messages such as `Add wiki API skeleton` or `Configure test project`.

Pull requests should include a short summary, validation steps, linked issues when relevant, and screenshots or API examples for user-facing changes.

## Security & Configuration Tips

Do not commit secrets, `.env` files, user-specific IDE settings, build outputs, or generated logs. Keep configuration examples sanitized and document required environment variables in `README.md` or `docs/`.
