---
name: winapp-cli
description: Use Microsoft WinApp CLI to inspect, automate, and test running Windows desktop apps through UI Automation. Use for GUI smoke tests, reproducing interaction bugs, checking control state, capturing windows, or when the user asks to work with winapp commands.
---

# WinApp CLI

Check `winapp --version` and the installed command's `--help`. If installation is needed and authorized, use `winget install --id Microsoft.WinAppCli --exact --source winget`.

Use `winapp ui` directly on a running app. It works across frameworks and needs no project initialization, packaging, or changes to the app. For other tasks, use `winapp --help` to choose the command. For example, `winapp run` builds and launches supported projects, `winapp devtools` inspects WinUI XAML, and `winapp package` builds an MSIX. Check the project's build instructions before changing manifests, registering packages, or trusting certificates.

## Find the right window

Launch with the project's normal command or attach to the requested instance. In PowerShell, use `$appPid` for the target process ID. `$PID` belongs to the current shell. A launcher may hand off to another process.

```powershell
winapp ui list-windows -a $appPid
```

Confirm the title and process. Set `$hwnd` to the window handle from that listing, especially when several windows share a process. A dialog can have its own handle. List windows again when one opens or the app restarts.

```powershell
winapp ui inspect -w $hwnd --interactive --hide-offscreen
winapp ui search 'Find' --type Button -w $hwnd --json
```

Prefer a unique AutomationId. Labels can match substrings. Narrow ambiguous matches with `--type` or `--root` and check for one match before acting. Generated selectors can expire when a control is recreated. Inspect again after navigation. Omit `--interactive` to see static text and `--hide-offscreen` to diagnose hidden controls.

## Exercise the behavior

Decide what should change and check the starting state. A successful action only proves that the CLI delivered it. For a search, verify the results. For navigation, verify a control unique to the destination becomes visible.

Adapt these example IDs and expected text to the inspected app and test data.

```powershell
winapp ui set-value QueryBox 'kiwi' -w $hwnd
if ($LASTEXITCODE -ne 0) { throw 'Could not fill the query' }

winapp ui invoke FindButton --action invoke -w $hwnd
if ($LASTEXITCODE -ne 0) { throw 'Could not press Find' }

$result = winapp ui wait-for ResultSummary -w $hwnd --property Name --value '1 match for kiwi' --timeout 5000 --json | ConvertFrom-Json
if ($LASTEXITCODE -ne 0 -or -not $result.found -or $result.element.isOffscreen) {
    throw 'Expected the visible result summary to show one match for kiwi'
}
```

- Use `get-property` to discover what the control exposes. Wait for `--property IsOffscreen --value False` when a hidden page stays in the tree. Use `--gone` for removal. A timed-out `wait-for` or empty `search` can return valid JSON and exit code 1.
- Automatic `invoke` can toggle a button or activate an ancestor. Use `--action select`, `toggle-on`, `toggle-off`, or `invoke` for a specific pattern. If a toggle changes but the page stays put, check the current state before trying `winapp ui click` on the visible navigation control. Never blindly repeat an action with side effects.
- Use `set-value` for direct edits. For per-key events, use `winapp ui send-keys 'kiwi' --target QueryBox --verbatim --via send-input -w $hwnd`. Mouse clicks and system keyboard input need an unlocked interactive desktop and the intended window in front. Avoid competing input from other agents. Check elevation if interaction fails.

## Collect evidence and clean up

On failure, inspect the relevant subtree and record the expected and observed state. For layout or rendering issues, capture the affected window with `winapp ui screenshot -w $hwnd -o $outputPath` and inspect the PNG. Keep sensitive content out of captures and logs.

Use disposable data or an isolated environment for tests that change persistent state. Close only instances you launched for testing. Report which outcomes you verified and any checks the desktop or app prevented.

See Microsoft's [UI automation guide](https://learn.microsoft.com/en-us/windows/apps/dev-tools/winapp-cli/ui-automation) for advanced input, recording, and Windows Sandbox.
