# Swing Driver: From a Download to Your First Swing Flow

Welcome! 👋

Many business programs are written in Java Swing, and most automation tools see such a program as one gray box. The
Swing driver looks inside: it knows every button, field, table cell and menu item, and it clicks and types for you.

This path takes you from the download to a G4 flow that works with a real Swing application. You practice on the
**simulator**, a small program that comes with the driver, so nothing you do can break anything. Plan for about
**75 minutes**.

---

## Who is this for?

You want to automate or test a Java Swing application. You can open a terminal and run a command. You do not need to
know Java, and you do not need the source code of the application.

## What you'll do

By the end you will have:

- A running driver that answers in your browser.
- A session with the simulator, created with one request.
- Locators that find controls by their name and by their text.
- A field you typed into, and a cell you changed in a table.
- The inspector, which shows the controls and suggests locators.
- A session with a program that was already running.
- The driver on Linux or Mac, if you use one.
- A G4 flow that uses the Swing driver.

## Prerequisites

- Windows, Linux or macOS.
- The [.NET 10 runtime](https://dotnet.microsoft.com/download/dotnet/10.0) with ASP.NET Core, for the driver.
- Java 8 or newer, for the simulator.
- For the last module only: a running G4 Hub.

> **💡 What "driver", "session" and "locator" mean:** the driver is a small web server that controls an application. A
> session is one conversation between you and one application. A locator is the text that says which control you mean.

---

## Modules

Work through these in order. Each one builds on the previous.

| # | Module | What you'll do | Time |
| --- | --- | --- | --- |
| 1 | [Install and start the driver](01-install-and-start.md) | Download it, start it, see it answer | ~5 min |
| 2 | [Open the simulator in a session](02-open-the-simulator.md) | Start an application through the driver | ~10 min |
| 3 | [Find controls](03-find-controls.md) | Write locators by name and text | ~10 min |
| 4 | [Click, type and read](04-click-type-read.md) | Change a field and read it back | ~5 min |
| 5 | [Tables, trees, menus and dialogs](05-tables-menus-dialogs.md) | Reach cells, nodes and menu items | ~15 min |
| 6 | [Use the inspector](06-use-the-inspector.md) | See the controls and get locators | ~10 min |
| 7 | [Attach to a running application](07-attach.md) | Work with a program that is already open | ~5 min |
| 8 | [Linux and Mac](08-linux-and-mac.md) | Start the driver and the inspector there | ~5 min |
| 9 | [Use it in a G4 flow](09-g4-flow.md) | Run Swing actions from G4 | ~10 min |

**Stuck along the way?** See [Troubleshooting](troubleshooting.md).

---

**Ready?** 👉 Start with [Module 1: Install and start the driver](01-install-and-start.md)
