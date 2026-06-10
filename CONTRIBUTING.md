# Contributing to Gemini for Chrome Task Manager

First off, thank you for considering contributing to Gemini for Chrome Task Manager! It's people like you that make Gemini for Chrome Task Manager such a great tool.

## Where do I go from here?

If you've noticed a bug or have a feature request, please make one in GitHub issues!

## Getting Started

To get started with contributing, follow these steps:

### Building from Source

1. Clone the repository.
2. Ensure you have the .NET 8 SDK installed.
3. Build the project using the .NET CLI:

```powershell
dotnet build .\src\GeminiForChromeManager.csproj --configuration Release -p:EnableWindowsTargeting=true
```

### Running Tests

We have a comprehensive smoke test suite that verifies the core functionality. To run the tests:

1. Install the application locally from source (without launching):
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install-GeminiForChromeManager.ps1 -NoLaunch -BuildFromSource
```
2. Run the smoke tests:
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Test-Smoke.ps1
```

## Pull Requests

1. Fork the repo and create your branch from `main`.
2. If you've added code that should be tested, add tests.
3. If you've changed APIs or features, update the documentation.
4. Ensure the test suite passes.
5. Make sure your code lints.
6. Issue that pull request!

## Code Style

* We use standard C# coding conventions.
* Keep UI logic separated from background scheduling where possible.
* Ensure thread safety when interacting with background tasks.

Thank you for your contributions!