# Contributing to Gemini for Chrome Task Manager

First off, thank you for considering contributing to Gemini for Chrome Task Manager! It's people like you that make this tool great.

## Where do I go from here?

If you've noticed a bug or have a feature request, make sure to check our [Issues](https://github.com/Ghostwheel/GeminiForChromeManager/issues) to see if someone else has already created a ticket. If not, go ahead and make one! It's generally best if you get confirmation of your bug or approval for your feature request this way before starting to code.

## Fork & create a branch

If this is something you think you can fix, then fork Gemini for Chrome Task Manager and create a branch with a descriptive name.

## Get the test suite running

Make sure you're using Windows 10 or later and have Google Chrome installed. You can build the project from source and test it out.

```powershell
dotnet build .\src\GeminiForChromeManager.csproj --configuration Release -p:EnableWindowsTargeting=true
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install-GeminiForChromeManager.ps1 -NoLaunch -BuildFromSource
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Test-Smoke.ps1
```

## Implement your fix or feature

At this point, you're ready to make your changes! Feel free to ask for help; everyone is a beginner at first.

## Make a Pull Request

At this point, you should switch back to your master branch and make sure it's up to date with Gemini for Chrome Task Manager's master branch.
Then create a pull request with a clear list of what you've done. Make sure all of your commits are atomic (one feature per commit).

Always write a clear log message for your commits. One-line messages are fine for small changes, but bigger changes should look like this:

    $ git commit -m "A brief summary of the commit
    >
    > A paragraph describing what changed and its impact."

Thanks!
