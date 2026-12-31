# Changelog

All notable changes to the G4.WebDriver packages are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions match the GitHub release tags and the NuGet
package versions.

## 2026.12.31.5

### Fixed

- `UiaDriver.SendKeyboardInput` rejects a delay outside 0 to 60000 milliseconds. A longer delay blocked the caller for
  the whole time, because the driver waits for long pauses itself and the server never saw the value.
- `UiaDriver.SendKeyboardInput` splits long text with a short delay too. It counted only the pauses, so thousands of
  characters without a pause went out in one request and ran into the command timeout.

## 2026.12.30.4

### Added

- `IUser32Driver.SendKeyboardInput` sends keys or text in one typed request, `User32KeyboardInputRequest`, with the
  keyboard layout, the delay and the sticky mode. `UiaDriver` splits input whose pauses take more than 20 seconds into
  several requests, so long pauses do not run into the default command timeout. Input in the sticky mode stays one request.
  `SimulatorDriver` performs no action.

### Changed

- A class of your own that implements `IUser32Driver` needs the new method.

### Fixed

- `SendInputs` and `SendKeys` send the keyboard options. UIA driver servers before 2026.12.30.52 need them and answered
  with an error.

## 2026.12.29.3

### Fixed

- `SwingWebDriverService` and the `SwingDriver` constructors with a folder start the Swing driver server on Linux and
  macOS too. They looked for the Windows program name, `Swing.DriverServer.exe`, on every system.

## 2026.12.29.2

### Added

- The Java Swing remote WebDriver (`G4.WebDriver.Remote.Swing`): `SwingDriver`, `SwingOptions` to start an application
  or attach to one, and commands for table cells, tree nodes, list items, menus, internal frames, file choosers and
  allow-listed methods and properties.

## 2026.12.29.1

### Added

- `SapOptions.XpathEngine` selects the XPath engine of a SAP session, `Legacy` or `Xpath3`. It is sent as `xpathEngine`
  in `sap:options`, and only when it is set. A SAP driver server without this option ignores it.

## 2026.12.02.23

### Changed

- `SapDriver` and its tests follow the G4 C# layout rules: long argument lists are wrapped one argument per line,
  and a wrapped list closes with `)` on its own line. No behavior changed.

## 2026.12.02.22

### Fixed

- `SapDriver` and `SapElement` return `SapElement` instances when a lookup is made through the `IWebDriver`,
  `IWebElement` or `ISearchContext` contract. Before, only a call on the concrete type did, so code that holds the
  driver by its contract, such as the G4 engine, received a plain element without the SAP members.

## 2026.11.25.21

### Added

- `SimulatorDriver` answers the Appium `mobile: startActivity` command. It accepts a `package/activity` intent and
  rejects any other intent with a `WebDriverException`, as an Android device does, so plugin tests can run activity
  starts against the simulator.

## 2026.11.25.20

### Changed

- `MousePositionInputModel` offsets that the caller does not set now default by alignment: 0 for `MiddleCenter`, so
  a center point lands exactly on the center, and 1 for every other alignment, as before. Offsets the caller sets are
  sent unchanged.
- The README describes shadow roots (`GetShadowRoot`), `ActionSequence` input actions and the UIA mouse position.
- The package READMEs name .NET 10, and the README no longer links to a guide outside the repository.

## 2026.11.24.19

### Added

- `ActionSequence` single input actions: `AddPointerDown`, `AddPointerUp`, `AddScroll`, `AddAction`, the
  `PointerTypes` and `ActionOrigins` constants, and the pen and touch pointer types.

## 2026.11.24.18

### Changed

- The shadow root search test uses a sequence assertion.

## 2026.11.23.17

### Fixed

- Searching inside a shadow root uses the WebDriver shadow-root commands, and `GetShadowRoot` returns closed shadow
  roots as well as open ones.

## 2026.11.08.16

### Changed

- Expanded the driver documentation and the package READMEs.

## 2026.11.04.15

### Fixed

- `GetAttribute` returns markup properties such as `outerHTML`.

## 2026.11.01.14

### Added

- The SAP GUI remote WebDriver (`G4.WebDriver.Remote.Sap`).
