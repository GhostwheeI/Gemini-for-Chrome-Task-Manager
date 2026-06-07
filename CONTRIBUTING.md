# Contributing to Gemini for Chrome Task Manager

First off, thank you for considering contributing to Gemini for Chrome Task Manager! It's people like you that make open source such a great community.

## Where do I go from here?

If you've noticed a bug or have a feature request, make sure to check our [Issues](../../issues) first to see if someone else has already created one. If not, go ahead and create a new issue!

## Fork & create a branch

If this is something you think you can fix, then fork Gemini for Chrome Task Manager and create a branch with a descriptive name.

## Get the test suite running

Make sure your changes are working by compiling and running the smoke tests as outlined in the [README.md](README.md#developer-verification).

```powershell
dotnet build .\src\GeminiForChromeManager.csproj --configuration Release -p:EnableWindowsTargeting=true
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install-GeminiForChromeManager.ps1 -NoLaunch -BuildFromSource
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Test-Smoke.ps1
```

## Implement your fix or feature

At this point, you're ready to make your changes. Feel free to ask for help if you get stuck.

## Make a Pull Request

At this point, you should switch back to your master branch and make sure it's up to date with Gemini for Chrome Task Manager's master branch:

```bash
git remote add upstream git@github.com:Ghostwheel/GeminiForChromeManager.git
git checkout master
git pull upstream master
```

Then update your feature branch from your local copy of master, and push it!

```bash
git checkout 325-add-new-feature
git rebase master
git push --set-upstream origin 325-add-new-feature
```

Finally, go to GitHub and make a Pull Request! Please use the provided Pull Request template.
