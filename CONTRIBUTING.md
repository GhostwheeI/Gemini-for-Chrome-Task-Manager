# Contributing to Gemini for Chrome Task Manager

First off, thank you for considering contributing to Gemini for Chrome Task Manager! It's people like you that make this tool better for everyone.

Following these guidelines helps to communicate that you respect the time of the developers managing and developing this open-source project. In return, they should reciprocate that respect in addressing your issue, assessing changes, and helping you finalize your pull requests.

## Development Environment Setup

To contribute code, you'll need a Windows environment for testing the UI Automation.

1.  **Prerequisites:**
    *   Windows 10 or later.
    *   .NET 8.0 SDK.
    *   PowerShell (for running installation and test scripts).
    *   Google Chrome with Gemini in the side panel enabled.
2.  **Clone the repository:**
    ```bash
    git clone https://github.com/Ghostwheel/GeminiForChromeManager.git
    cd GeminiForChromeManager
    ```
3.  **Build the project:**
    ```bash
    dotnet build .\src\GeminiForChromeManager.csproj --configuration Release -p:EnableWindowsTargeting=true
    ```
4.  **Install locally for testing:**
    ```powershell
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install-GeminiForChromeManager.ps1 -NoLaunch -BuildFromSource
    ```
5.  **Run Smoke Tests:**
    ```powershell
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Test-Smoke.ps1
    ```

## Coding Standards

*   We use C# 12 and .NET 8.
*   Follow standard C# coding conventions (PascalCase for classes/methods, camelCase for variables).
*   Keep UI logic separated from background processing where possible.
*   Use nullable reference types (`#nullable enable` is set globally in the project).
*   Ensure the application builds with 0 warnings.

## Pull Request Process

1.  **Fork the repo and create your branch from `main`.**
2.  **If you've added code that should be tested, add tests.** (Currently, smoke tests reside in `Test-Smoke.ps1`).
3.  **Ensure the test suite passes** by running the smoke tests as described above.
4.  **Update documentation** (like the `README.md`) if your changes introduce new features or change existing behavior.
5.  **Issue that pull request!**

### Review Process

Maintainers will review your pull request. They may ask for changes or suggest improvements. Once the PR is approved, it will be merged into the `main` branch.
