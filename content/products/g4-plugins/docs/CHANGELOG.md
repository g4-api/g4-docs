# Changelog

All notable changes to G4 Plugins are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026.12.24.187

### Added

- Live tests that run `RegisterParameter` on both XPath engines of the UIA driver server, `Legacy` and `Xpath3`. On
  each engine the plugin keeps the typed text when the text finds no element, and reads its value from the element a
  locator finds. The plugins need no change for the `Xpath3` engine.

## 2026.12.14.186

### Added

- `StopAutomation` action in `G4.Plugins.Common`. It stops the whole automation the rule belongs to: the run the rule
  is in, every other run that shares its automation id, and every data row of the same invocation. Stopped runs start
  no more stages, jobs or rules, close the driver sessions they opened, and are not reported as failed. It takes no
  argument and is the same stop as the Stop request of a client.
- `interrupt: true` under `context.integration.sequentialWorkflow` in the `StopFlow`, `StopAutomation` and
  `CloseBrowser` manifests. The workflow designer reads it and draws no line out of these steps. The value changes
  the drawing only.

### Changed

- The plugins use the engine packages 2026.12.14.115, which add the stop of a whole automation that `StopAutomation`
  asks for.
- `StopFlow` and `CloseBrowser` behave as before.

## 2026.12.03.185

### Changed

- The plugins use the engine packages 2026.12.3.114, which carry `G4.WebDriver` 2026.12.2.23 with the SAP WebDriver
  client fixes. The tests use `G4.Api` 2026.12.2.81.

## 2026.12.02.184

### Changed

- `SendUdpMessageTests` follows the C# layout rules: long argument lists are wrapped one argument per line, caught
  exceptions are named `e`, and the private helper `ReadFirstRequest` is renamed `PeekRequest`, since it reads the
  first request without removing it. Test behavior is unchanged.

## 2026.12.02.183

### Changed

- The test `SendUdpMessageListenerReplyOnlyTest` runs only locally (`LocalOnly`). Its 1,000 ms receive window was too
  short on the hosted runner and failed the 2026.12.02.182 release once.

## 2026.12.02.182

### Fixed

- `InvokeSapMethod` and `SetSapProperty` work on the SAP driver. Both failed every rule with "requires a SAP driver
  (SapDriver) element", because the engine finds elements through the base WebDriver contract, which returns a plain
  element. The plugins now address that element through its SAP commands. Found in a live run on the SAP GUI simulator.

## 2026.12.01.181

### Added

- Three SAP action plugins, for the `SapNative` platform, replay what the G4 SAP recorder records. They run on the SAP
  driver only and report an exception on any other driver.
  - `SendSapVirtualKey` sends a SAP virtual key, such as `0` for Enter, to the window `onElement` resolves, or to the
    current window: `{{$ --Key:0}}`.
  - `InvokeSapMethod` calls a SAP GUI Scripting method on a control: `{{$ --Method:setCurrentCell --Arguments:[1,"MATNR"]}}`.
  - `SetSapProperty` sets a SAP GUI Scripting property on a control: `{{$ --Name:selectedRows --Value:"0"}}`.
- `Arguments` and `Value` are JSON, so text, numbers and Booleans keep their type. With the `Base64` switch they are
  the Base64 form of the same JSON.
- The documentation pages of the three SAP plugins are in `docs/Actions`, and `docs/Home.md` lists them.

### Changed

- Every manifest that carries `context.integration.sequentialWorkflow` now also carries `context.integration.mcp.title`,
  the name the plugin shows as a tool. The 58 manifests that lacked it take the title from their workflow label, or
  from their key when they have no label.
- The three SAP manifests were rewritten section by section: more examples (toolbar button, tree node, popup, scroll
  position), the driver route in `protocol`, and the limits of the SAP driver in their descriptions.

## 2026.11.27.180

### Fixed

- The live click and drag-and-drop tests end their flows with `CloseBrowser`, so the engine deletes each UIA driver
  session, even when a rule fails. Before, every run left its session open until the driver reported that its session
  stack was full (`ready: false`).

## 2026.11.26.179

### Added

- The live UIA tests have their test applications in the repository: `test/Apps/UiaClickLab` for the click tests and
  `test/Apps/UiaDragDropLab` for the drag-and-drop tests. The README shows how to build them and set
  `Uia.ClickApplication` and `Uia.DragAndDropApplication`.

### Changed

- The live click test is split into `InvokeUser32MiddleClickLiveTest` and `InvokeUser32ContextClickLiveTest`, each
  with its own application instance and session. They need UIA driver server 2026.11.26.46 or later, which brings a
  new session's window to the front.
- The test projects use `G4.Api` 2026.11.25.80, which resolves the same engine and plugin versions as the plugins.

## 2026.11.25.178

### Added

- `InvokeLongClick` long-presses an element, or the current touch position, with a W3C touch pointer for
  `--Duration` milliseconds (1000 by default). The G4 Android recorder records long clicks as this action.
- `SwitchActivity` starts an Android activity from `--Package` and `--Activity` through the Appium UiAutomator2
  `mobile: startActivity` command. The G4 Android recorder records activity changes as this action.
- A live UIA test checks that `InvokeUser32MiddleClick` and `InvokeUser32ContextClick` press the middle and the right
  button on an element.

### Changed

- The release pipeline fails when a unit or integration test fails, and publishes only after the tests pass. Before,
  it ignored the test exit code.
- Tests that need administrator rights or a live UIA driver carry the `LocalOnly` category, which the release
  pipeline excludes. The Machine-scope parameter cases are split into their own test methods, and `CopyParameter`
  cleanup no longer fails in a session without administrator rights, so the other parameter tests pass there. The
  live drag-and-drop tests use the category instead of `[Ignore]`, so they can run on a workstation.
- Every generated plugin page in `docs/` is regenerated with the current engine generator.
- The plugins use the engine packages and `G4.Abstraction.WebDriver` 2026.11.25.113 (the WebDriver abstraction now
  ships from the engine), `G4.Abstraction.Cli` and `G4.Abstraction.Logging` 2026.11.25.27, and the test projects use
  `G4.Api` 2026.11.25.78.

### Fixed

- An `Assert` manifest example no longer sets `regularExpression` to `null`, so every manifest validates against the
  plugin manifest schema.

## 2026.11.25.177

### Added

- `InvokeMiddleClick` middle-clicks an element, or the current pointer position, through the WebDriver Actions API.
- `InvokeUser32MiddleClick` sends a native Windows middle click at viewport coordinates or on a UI Automation element.
- `InvokeScroll` accepts the `--Relative` switch to scroll by the `Left` and `Top` offsets from the current position.

### Changed

- `SendUser32KeyboardKey` lists the `Win`, `LWin`, and `RWin` Windows keys in its `Key` parameter values.
- The InputActions manifests and `InvokeInputActions` name their current category and icon in their questions and
  answers.
- The generated plugin pages in `docs/` are regenerated from the current manifests.
- The test projects reference `G4.Api` version `2026.11.25.77`.
- The plugins use the engine packages `2026.11.25.111` and the `G4.Abstraction.*` packages `2026.11.25.26`. The
  engine's documentation generator now escapes `|` in table cells and writes no trailing spaces in nested examples,
  so the regenerated pages pass Markdown lint.
- The `SetSwitchCase` use-case table in its manifest description is aligned, so its generated page renders one cell
  per column.
