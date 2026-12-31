# G4.WebDriver

[![NuGet](https://img.shields.io/nuget/v/G4.WebDriver?logo=nuget&logoColor=959da5&label=NuGet&labelColor=24292f)](https://www.nuget.org/packages/G4.WebDriver)
[![Build, Test & Release](https://github.com/g4-api/g4-web-driver-client/actions/workflows/release-pipeline.yml/badge.svg)](https://github.com/g4-api/g4-web-driver-client/actions/workflows/release-pipeline.yml)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

A from-scratch .NET WebDriver protocol client library for remotely controlling web browsers, mobile devices, and desktop applications. Built as an alternative to Selenium's .NET bindings with zero external runtime dependencies.

## Overview

G4.WebDriver communicates with browser/device driver processes (chromedriver, msedgedriver, geckodriver, Appium) using the W3C WebDriver protocol over HTTP. It provides a standardized `IWebDriver` interface implemented across multiple driver types:

| Driver | Package | Description |
| --- | --- | --- |
| `ChromeDriver` | `G4.WebDriver.Remote.Chrome` | Google Chrome automation |
| `EdgeDriver` | `G4.WebDriver.Remote.Edge` | Microsoft Edge automation |
| `FirefoxDriver` | `G4.WebDriver.Remote.Firefox` | Mozilla Firefox automation |
| `OperaDriver` | `G4.WebDriver.Remote.Opera` | Opera browser automation |
| `AndroidDriver` | `G4.WebDriver.Remote.Android` | Android device automation via Appium |
| `IosDriver` | `G4.WebDriver.Remote.Ios` | iOS device automation via Appium |
| `MacOsDriver` | `G4.WebDriver.Remote.MacOs` | macOS application automation via Appium |
| `UiaDriver` | `G4.WebDriver.Remote.Uia` | Windows desktop UI automation |
| `SapDriver` | `G4.WebDriver.Remote.Sap` | SAP GUI for Windows automation via SAP GUI Scripting |
| `SwingDriver` | `G4.WebDriver.Remote.Swing` | Java Swing application automation |
| `SimulatorDriver` | `G4.WebDriver.Simulator` | Browser-less mock driver for unit testing |
| `RemoteWebDriver` | `G4.WebDriver` | Generic driver for any WebDriver-compatible endpoint |

## Features

- **W3C WebDriver Protocol** -- Full implementation of the standard protocol with 100+ commands
- **Zero External Dependencies** -- The core library uses only the .NET BCL (no third-party NuGet packages)
- **Multi-Browser Support** -- Chrome, Edge, Firefox, and Opera with driver process lifecycle management
- **Mobile Automation** -- Android, iOS, and macOS via Appium protocol
- **Desktop Automation** -- Windows UI Automation (UIA) for native desktop applications
- **SAP GUI Automation** -- SAP GUI for Windows through SAP GUI Scripting
- **Chrome DevTools Protocol** -- Direct CDP access on Chromium-based browsers
- **Simulator** -- Mock driver for unit testing without launching real browsers
- **Event-Driven Architecture** -- Pre/post command invocation hooks for logging, auditing, and extensions
- **.NET 10** -- Targets the latest framework for modern language and runtime features
- **31 Custom Exception Types** -- Matching all W3C WebDriver error codes

## Installation

Install the core package:

```bash
dotnet add package G4.WebDriver
```

Then add the driver package for your target browser:

```bash
dotnet add package G4.WebDriver.Remote.Chrome
dotnet add package G4.WebDriver.Remote.Edge
dotnet add package G4.WebDriver.Remote.Firefox
dotnet add package G4.WebDriver.Remote.Opera
```

For mobile/desktop automation:

```bash
dotnet add package G4.WebDriver.Remote.Appium
dotnet add package G4.WebDriver.Remote.Android
dotnet add package G4.WebDriver.Remote.Ios
dotnet add package G4.WebDriver.Remote.MacOs
dotnet add package G4.WebDriver.Remote.Uia
dotnet add package G4.WebDriver.Remote.Sap
dotnet add package G4.WebDriver.Remote.Swing
```

For unit testing without a real browser:

```bash
dotnet add package G4.WebDriver.Simulator
```

## Quick Start

```csharp
using G4.WebDriver.Remote;
using G4.WebDriver.Remote.Chrome;

// Create a Chrome driver (auto-starts chromedriver)
using var driver = new ChromeDriver();

// Navigate to a page
driver.Navigate().Open("https://example.com");

// Find elements using CSS selectors, XPath, and more
var heading = driver.FindElement(By.CssSelector("h1"));
Console.WriteLine(heading.Text);

var links = driver.FindElements(By.TagName("a"));
Console.WriteLine($"Found {links.Count()} links");

// Interact with elements
var button = driver.FindElement(By.Id("submit"));
button.Click();

// Execute JavaScript
var title = driver.InvokeScript("return document.title");

// Take a screenshot
var screenshot = driver.GetScreenshot();

// Cleanup
driver.Quit();
```

## Supported Platforms

| Platform | Driver Required | Package |
| --- | --- | --- |
| Google Chrome | `chromedriver` | `G4.WebDriver.Remote.Chrome` |
| Microsoft Edge | `msedgedriver` | `G4.WebDriver.Remote.Edge` |
| Mozilla Firefox | `geckodriver` | `G4.WebDriver.Remote.Firefox` |
| Opera | `operadriver` | `G4.WebDriver.Remote.Opera` |
| Android | Appium Server | `G4.WebDriver.Remote.Android` |
| iOS | Appium Server | `G4.WebDriver.Remote.Ios` |
| macOS | Appium Server | `G4.WebDriver.Remote.MacOs` |
| Windows Desktop | UIA WebDriver | `G4.WebDriver.Remote.Uia` |
| SAP GUI for Windows | SAP WebDriver (`Sap.DriverServer.exe`) | `G4.WebDriver.Remote.Sap` |
| Java Swing | Swing WebDriver (`Swing.DriverServer`) | `G4.WebDriver.Remote.Swing` |
| Any (Remote) | Any WebDriver endpoint | `G4.WebDriver` |
| None (Mock) | N/A | `G4.WebDriver.Simulator` |

## Browser Drivers

### Chrome

```csharp
using G4.WebDriver.Remote.Chrome;

// Default -- starts a new Chrome session
using var driver = new ChromeDriver();

// With options
var options = new ChromeOptions();
options.Arguments = new[] { "--headless", "--no-sandbox", "--disable-gpu" };
options.BinaryLocation = @"C:\Program Files\Google\Chrome\Application\chrome.exe";
using var driver = new ChromeDriver(options);

// With custom chromedriver path
using var driver = new ChromeDriver(@"C:\drivers");

// With custom service, options, and timeout
var service = new ChromeWebDriverService(@"C:\drivers");
using var driver = new ChromeDriver(service, options, TimeSpan.FromSeconds(30));

// Connect to a remote Chrome instance
using var driver = new ChromeDriver(new Uri("http://localhost:9515"), options);
```

### Edge

```csharp
using G4.WebDriver.Remote.Edge;

// Default
using var driver = new EdgeDriver();

// With options
var options = new EdgeOptions();
options.Arguments = new[] { "--inprivate" };
options.UseWebView = false;
using var driver = new EdgeDriver(options);

// With custom msedgedriver path
using var driver = new EdgeDriver(@"C:\drivers");

// With custom service, options, and timeout
var service = new EdgeWebDriverService(@"C:\drivers");
using var driver = new EdgeDriver(service, options, TimeSpan.FromSeconds(30));

// Connect to a remote Edge instance
using var driver = new EdgeDriver(new Uri("http://localhost:17556"), options);
```

### Firefox

```csharp
using G4.WebDriver.Remote.Firefox;

// Default
using var driver = new FirefoxDriver();

// With options
var options = new FirefoxOptions();
options.AddCapabilities("moz:firefoxOptions", new Dictionary<string, object>
{
    ["args"] = new[] { "-headless" },
    ["binary"] = @"C:\Program Files\Mozilla Firefox\firefox.exe"
});
using var driver = new FirefoxDriver(options);

// With custom geckodriver path
using var driver = new FirefoxDriver(@"C:\drivers");

// With custom service, options, and timeout
var service = new FirefoxWebDriverService(@"C:\drivers");
using var driver = new FirefoxDriver(service, options, TimeSpan.FromSeconds(30));

// Connect to a remote Firefox instance
using var driver = new FirefoxDriver(new Uri("http://localhost:4444"), options);
```

## SAP GUI Driver

The `SapDriver` drives SAP GUI for Windows through the SAP WebDriver server (`Sap.DriverServer.exe`). The
server attaches each WebDriver session to a SAP GUI session that is already open; it never starts SAP GUI or
logs on. SAP GUI Scripting must be enabled on the SAP server and in the SAP GUI options before you start; the
driver does not turn it on.

`SapOptions` chooses the SAP GUI session. Set `SessionPath`, or `ConnectionIndex` and `SessionIndex`, to pick
one directly. `SystemName`, `Client`, and `ConnectionDescription` narrow the candidates instead. With nothing
set, the server attaches to the only open session. `XpathEngine` selects the XPath engine of the session, `Legacy` or
`Xpath3`. When it is null, the server uses its default.

```csharp
using G4.WebDriver.Models;
using G4.WebDriver.Remote.Sap;

// Attach to the first session of the first SAP GUI connection on a running server
var options = new SapOptions
{
    ConnectionIndex = 0,
    SessionIndex = 0
};

using var driver = new SapDriver(new Uri("http://localhost:5556"), options);

// Send Enter (virtual key 0) to the current window, then read the status bar
driver.SendVirtualKey(0);
var statusBar = driver.GetStatusBar();
Console.WriteLine($"{statusBar.MessageType}: {statusBar.Text}");

// Call an allow-listed SAP GUI Scripting method on a control
var grid = (SapElement)driver.FindElement(By.Xpath("//GuiShell[@subType='GridView']"));
grid.InvokeMethod("pressToolbarButton", "&MB_FILTER");

// Read the SAP object model document of the session
var document = driver.GetDocument();
```

## Java Swing Driver

The `SwingDriver` drives Java Swing applications through the Swing WebDriver server (`Swing.DriverServer`) on
Windows, Linux and macOS. A session starts an application, or attaches to one that is already running when `Attach` is set. The server ends the
application with the session only when it started it.

```csharp
using G4.WebDriver.Models;
using G4.WebDriver.Remote.Swing;

// Start an application on the machine of the server
var options = new SwingOptions
{
    App = @"C:\apps\orders.jar"
};

using var driver = new SwingDriver(new Uri("http://localhost:5557"), options);

// Choose from the menu bar, and find a table cell by the texts of its row
driver.InvokeMenu("File", "Open");
var table = (SwingElement)driver.FindElement(By.Xpath("//JTable[@name='orders']"));
var row = new Dictionary<string, string> { ["Order"] = "1003" };
table.FindCell(row, column: "Paid").Click();

// Read the control tree
var document = driver.GetDocument();
```

**SAP-specific commands:**

| Member | Description |
| --- | --- |
| `SapDriver.SendVirtualKey` | Sends a SAP virtual key, such as 0 for Enter or 3 for Back, to a window |
| `SapDriver.GetStatusBar` | Returns the message type, ID, number, and text of the status bar |
| `SapDriver.GetDocument` | Returns the SAP object model XML of the session or of a located element |
| `SapElement.InvokeMethod` | Calls an allow-listed SAP GUI Scripting method on a control |
| `SapElement.SetProperty` | Sets an allow-listed SAP GUI Scripting property on a control |

The SAP server does not support raw User32 input, so `SapDriver` has no User32 commands.

## UIA Driver

The `UiaDriver` drives Windows desktop applications through the UIA WebDriver server (see the
`uia-driver-server` repository, which listens on port 5555 by default). A session is bound to one
application that the server starts, or to the whole desktop when you set no `App`.

`UiaOptions` describes the application. `App` is the file to start and `Arguments` are its command-line
arguments. `WorkingDirectory` sets the folder to start in. With `Mount` set, the server attaches to a
process that is already running instead of starting one. `Impersonation` starts the process as another user.
Leave `App` empty for a desktop session.

```csharp
using G4.WebDriver.Models;
using G4.WebDriver.Remote;
using G4.WebDriver.Remote.Uia;

// Start Notepad with an argument and a working directory
var options = new UiaOptions
{
    App = @"C:\Windows\System32\notepad.exe",
    Arguments = ["notes.txt"],
    WorkingDirectory = @"C:\Temp"
};

using var driver = new UiaDriver(new Uri("http://localhost:5555/wd/hub"), options);

// Type with user32 input, then read the edit control
driver.SendKeys("Hello");
var edit = driver.FindElement(By.Xpath("//Edit"));
Console.WriteLine(edit.Text);

driver.Quit();
```

For a desktop session, pass `new UiaOptions()` and find elements anywhere on the desktop.

**UIA-specific members:**

| Member | Description |
| --- | --- |
| `UiaOptions.App` | The file to start. Empty means a desktop session |
| `UiaOptions.Arguments` | Command-line arguments for `App` |
| `UiaOptions.WorkingDirectory` | The folder the process starts in |
| `UiaOptions.Mount` | Attach to a running process instead of starting one |
| `UiaOptions.Impersonation` | Domain, user name and password to start the process as another user |
| `UiaDriver.SendKeys` | Sends text as user32 input, with an optional delay or repeat count |
| `UiaDriver.SendInputs` | Sends scan codes as user32 input, with an optional repeat count |
| `UiaDriver.SendKeyboardInput` | Sends keys or text in one call, with the keyboard layout, the delay and the sticky mode. See [Send native keyboard input](docs/packages-readme/G4.WebDriver.Remote.Uia.md#send-native-keyboard-input) |

## Mobile and Appium Drivers

The Android and iOS packages share the Appium base in `G4.WebDriver.Remote.Appium`. That base adds
`IsOnScreenKeyboardVisible`, `ShowKeyboard`, `HideKeyboard` and the geolocation members. All of them need a
running Appium server.

```csharp
using G4.WebDriver.Extensions;
using G4.WebDriver.Models;
using G4.WebDriver.Remote;
using G4.WebDriver.Remote.Android;
using G4.WebDriver.Remote.Ios;

// Android: connect with a URL and options
var androidOptions = new AndroidOptions();
androidOptions.AddCapabilities("platformName", "Android");

using var android = new AndroidDriver(new Uri("http://127.0.0.1:4723/wd/hub"), androidOptions);
android.HideKeyboard();

// iOS: IosDriver takes a command invoker and a session, so build both
var iosOptions = new IosOptions();
iosOptions.AddCapabilities("platformName", "iOS");

var session = iosOptions.ConvertToCapabilities().NewSessionModel();
var invoker = new WebDriverCommandInvoker(new Uri("http://127.0.0.1:4723/wd/hub"), TimeSpan.FromMinutes(1));

using var ios = new IosDriver(invoker, session);
var keyboardVisible = ios.IsOnScreenKeyboardVisible;
```

The `G4.WebDriver.Remote.MacOs` package has no driver class of its own yet. To drive macOS through Appium,
use `RemoteWebDriver` with the capabilities your Appium macOS driver expects:

```csharp
using G4.WebDriver.Models;
using G4.WebDriver.Remote;

var macSession = new SessionModel
{
    Capabilities = new CapabilitiesModel
    {
        AlwaysMatch = new Dictionary<string, object>
        {
            ["platformName"] = "mac",
            ["appium:automationName"] = "Mac2",
            ["appium:bundleId"] = "com.apple.TextEdit"
        }
    }
};

using var mac = new RemoteWebDriver("http://127.0.0.1:4723/wd/hub", macSession);
mac.Quit();
```

The capability names in the macOS example are Appium's, not this library's. Check them against the
documentation of the Appium macOS driver you use.

See the [package to driver map](docs/package-to-driver-map.md) for how each package relates to the G4 driver names.

## Simulator

The `SimulatorDriver` provides a browser-less mock implementation of `IWebDriver` for unit testing. It returns simulated page sources, elements, navigation, and JavaScript execution without launching a real browser.

```csharp
using G4.WebDriver.Models;
using G4.WebDriver.Simulator;

// Create a simulator with default settings
using var driver = new SimulatorDriver();

// Navigate (no-op, but sets internal state)
driver.Navigate().Open("https://example.com");

// Find elements (returns mock elements)
var element = driver.FindElement(By.CssSelector("div.mockClass"));

// Access page source (returns mock HTML)
string html = driver.PageSource;

// Configure behavior via session capabilities
var session = new SessionModel();
session.Capabilities.AlwaysMatch["ChildWindows"] = 1;
session.Capabilities.AlwaysMatch["ExceptionOnHandles"] = true;

using var driver = new SimulatorDriver(session);
```

**Configurable behaviors:**

| Capability | Effect |
| --- | --- |
| `ChildWindows` | Number of child windows to simulate |
| `ExceptionOnHandles` | Throw exception when accessing `WindowHandles` |
| `ThrowOnClose` | Throw exception on `Close()` or `Quit()` |
| `IsKeyboardShown` | Simulates on-screen keyboard visibility |

## RemoteWebDriver

Connect to any WebDriver-compatible endpoint (Selenium Grid, BrowserStack, or a standalone driver server):

```csharp
using G4.WebDriver.Remote;
using G4.WebDriver.Remote.Edge;

// Connect to a remote endpoint with Edge options
var options = new EdgeOptions();
using var driver = new RemoteWebDriver("http://localhost:4444", options);

// Navigate and interact
driver.Navigate().Open("https://example.com");
var element = driver.FindElement(By.TagName("h1"));
Console.WriteLine(element.Text);

driver.Quit();
```

## Element Location

The `By` class provides static factory methods for locating elements:

```csharp
// CSS Selector
var el = driver.FindElement(By.CssSelector("#login-form .submit-btn"));

// XPath
var el = driver.FindElement(By.Xpath("//div[@class='card']//a"));

// Tag Name
var headings = driver.FindElements(By.TagName("h1"));

// Link Text
var link = driver.FindElement(By.LinkText("Sign In"));

// Partial Link Text
var link = driver.FindElement(By.PartialLinkText("Sign"));
```

| Method | Strategy |
| --- | --- |
| `By.CssSelector(value)` | CSS selector |
| `By.Xpath(value)` | XPath expression |
| `By.TagName(value)` | HTML tag name |
| `By.LinkText(value)` | Exact link text |
| `By.PartialLinkText(value)` | Partial link text |

### Shadow DOM

`GetShadowRoot` returns the shadow root of a host element as an `ISearchContext`. Search inside it with CSS
selectors, the only strategy WebDriver allows in a shadow root:

```csharp
var host = driver.FindElement(By.CssSelector("lab-user-card"));
var root = host.GetShadowRoot();
var button = root.FindElement(By.CssSelector("button[name='follow-user']"));
```

- The client uses the WebDriver *Get Element Shadow Root* command, so open and closed shadow roots both work.
- An element without a shadow root returns `null`.
- A shadow root inside a shadow root is reached by calling `GetShadowRoot` on the inner host.

## Input Actions

`ActionSequence` builds one W3C *Perform Actions* request from a pointer source, a keyboard source and a wheel
source, and `Invoke` sends it. Every `Add*` method returns the sequence, so calls chain:

```csharp
var source = driver.FindElement(By.CssSelector("#card"));

new ActionSequence(driver)
    .AddMoveMouseCursor(source)
    .AddPointerDown(MouseActionModel.MouseButtons.Left)
    .AddPauseAction(100)
    .AddMoveMouseCursor(120, 0, ActionOrigins.Pointer)
    .AddPointerUp(MouseActionModel.MouseButtons.Left)
    .Invoke();
```

| Member | What it adds |
| --- | --- |
| `AddPointerDown()`, `AddPointerDown(button)` | Presses a pointer button; the default is the left button. |
| `AddPointerUp()`, `AddPointerUp(button)` | Releases a pointer button; the default is the left button. |
| `AddMoveMouseCursor(element)` | Moves the pointer to an element. |
| `AddMoveMouseCursor(x, y, origin)` | Moves the pointer by or to a point; `origin` is `ActionOrigins.Pointer` or `ActionOrigins.Viewport`. |
| `AddPauseAction(duration)` | A pause on the keyboard and pointer sources, in milliseconds. |
| `AddScroll(deltaX, deltaY)`, `AddScroll(element, deltaX, deltaY)` | A wheel scroll from the viewport or from an element, in pixels. |
| `AddAction(action)` | Any action model, placed on the source its type belongs to, in a tick of its own. |
| `ClearActions()` | Releases every pressed key and button, and empties the sequence. |

- `MouseActionModel.MouseButtons` names the buttons: `Left`, `Middle`, `Right`, `Back` and `Forward`.
- `new ActionSequence(driver, pointerType)` picks the pointer device: `PointerTypes.Mouse` (the default),
  `PointerTypes.Pen` or `PointerTypes.Touch`.

### Mouse position on UIA elements

`MousePositionInputModel` tells the UIA driver which point of an element to move to. `Alignment` picks a point of
the element's rectangle, and `OffsetX` and `OffsetY` move it. An offset you do not set defaults by alignment:

- `MiddleCenter` defaults to 0, so the point lands exactly on the center.
- Every other alignment defaults to 1, one pixel inside the element.

## G4 Ecosystem

G4.WebDriver is the browser and device automation foundation layer of the [G4 automation platform](https://github.com/g4-api). It is consumed as a NuGet dependency by other G4 components:

- **G4 Engine** -- The core automation engine that orchestrates rules and actions, using G4.WebDriver for all browser interactions
- **G4 Plugins** -- Extension modules that leverage WebDriver for specific automation tasks
- **G4 Actions** -- Reusable automation actions built on top of the WebDriver API

The event-driven `WebDriverCommandInvoker` architecture allows the G4 engine to hook into command execution for logging, auditing, and rule processing as commands flow through the driver.

## Contributing

Contributions are welcome. To get started:

1. Clone the repository
2. Open `src/G4.sln` in Visual Studio or your preferred IDE
3. Build the solution:

```bash
dotnet restore src/G4.sln
dotnet build src/G4.sln
```

Then run the tests:

```bash
dotnet test src/G4.sln
```

Tests require browser drivers to be installed on the machine (or a remote Selenium Grid/BrowserStack configured in `test/settings/Default.runsettings`). A local ASP.NET Core test web server is started automatically on port 9002.

Please open an issue or submit a pull request on [GitHub](https://github.com/g4-api/g4-web-driver-client).

## License

This project is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## Contributing and builds

Run `dotnet build` and `dotnet test` from `src/` with the .NET 10 SDK; the release pipeline builds, tests and
publishes the NuGet packages from `main`. Changes are listed in the [changelog](docs/CHANGELOG.md).
