# Copilot Instructions — k4n-powershell

This repository contains modular PowerShell scripts and modules. Follow these instructions when generating or modifying any PowerShell code in this repo.

## Repository Structure

<!-- TODO: Describe your repository layout. Example below — replace with your actual structure. -->

```
/
├── modules/            # Reusable PowerShell modules (.psm1 + .psd1)
│   └── <ModuleName>/
│       ├── <ModuleName>.psd1
│       ├── <ModuleName>.psm1
│       ├── public/     # Exported functions, one per file
│       └── private/    # Internal helper functions, one per file
├── scripts/            # Entry-point scripts that consume modules
├── tests/              # Pester tests, mirroring the module structure
└── docs/               # Documentation
```

- Place new reusable logic in a module, not in a script.
- Scripts should be thin orchestrators — import modules and call functions.

## Module Conventions

<!-- TODO: Fill in your module structure rules. Starter suggestions below. -->

- One function per file; file name matches the function name (e.g. `Get-Something.ps1`).
- Public (exported) functions live in `public/`, internal helpers in `private/`.
- Every module has a manifest (`.psd1`) with explicit `FunctionsToExport` — never use `*`.
- The `.psm1` dot-sources all files in `public/` and `private/` and exports only public functions.
- Module naming convention: <!-- TODO: e.g. `K4N.<Area>` -->

## Script Conventions

<!-- TODO: Fill in your script structure rules. Starter suggestions below. -->

- Every script starts with `#Requires` statements (PowerShell version, required modules).
- Use `[CmdletBinding()]` and a `param()` block — no positional-only parameters.
- Scripts must be idempotent and safe to re-run where possible.
- Support `-WhatIf`/`-Confirm` via `SupportsShouldProcess` for any state-changing operation.

## Coding Standards

- Follow standard PowerShell verb-noun naming using approved verbs (`Get-Verb`).
- Use full cmdlet names and parameter names — no aliases (`ForEach-Object`, not `%`).
- Use `PascalCase` for function names and parameters, `camelCase` for local variables.
- Add comment-based help (`.SYNOPSIS`, `.DESCRIPTION`, `.PARAMETER`, `.EXAMPLE`) to every exported function.
- Declare parameter types and use validation attributes (`[ValidateNotNullOrEmpty()]`, `[ValidateSet()]`, etc.).
- Set `$ErrorActionPreference = 'Stop'` in scripts; use `try`/`catch` with meaningful error messages.
- Use `Write-Verbose` for diagnostic output, `Write-Warning` for recoverable issues — avoid `Write-Host`.
- Target PowerShell version: <!-- TODO: e.g. 7.4+, or Windows PowerShell 5.1 compatibility -->

## Error Handling & Logging

<!-- TODO: Describe your logging approach (transcript, custom logging function, etc.). -->

- Fail fast on unrecoverable errors; throw terminating errors with context.
- Never swallow exceptions silently.

## Testing

<!-- TODO: Describe your testing requirements. Starter suggestions below. -->

- Write Pester tests for all public functions in `tests/`, mirroring the module folder structure.
- Test file naming: `<FunctionName>.Tests.ps1`.
- Mock external dependencies (APIs, file system, Azure/Graph calls) — tests must run offline.

## Security

- Never hardcode credentials, secrets, tokens, or connection strings.
- Use `[SecureString]`, `PSCredential`, or a secret store — never plain-text passwords in parameters.
- Validate and sanitize all external input.

## What Not to Do

- Do not use `Invoke-Expression`.
- Do not use aliases or positional parameters in committed code.
- Do not put business logic directly in scripts — extract it into module functions.
- Do not export functions from modules implicitly (`Export-ModuleMember -Function *`).
