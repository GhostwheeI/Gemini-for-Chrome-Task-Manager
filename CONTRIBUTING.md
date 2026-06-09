# Contributing to Gemini for Chrome Task Manager

First off, thank you for considering contributing to Gemini for Chrome Task Manager! It's people like you that make Gemini for Chrome Task Manager such a great tool.

## Where do I go from here?

If you've noticed a bug or have a feature request, please make sure there isn't already an open issue for it. If not, open a new issue.

## Pull Requests

1. Fork the repo and create your branch from `main`.
2. If you've added code that should be tested, add tests.
3. If you've changed APIs, update the documentation.
4. Ensure the test suite passes.
5. Make sure your code lints.
6. Issue that pull request!

## Development Setup

To verify functionality from a source checkout, execute the following build and test sequence:

```powershell
dotnet build .\src\GeminiForChromeManager.csproj --configuration Release -p:EnableWindowsTargeting=true
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install-GeminiForChromeManager.ps1 -NoLaunch -BuildFromSource
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Test-Smoke.ps1
```

## Code Style

Please try to follow the style used in the surrounding code.

## License

By contributing, you agree that your contributions will be licensed under its MIT License.
