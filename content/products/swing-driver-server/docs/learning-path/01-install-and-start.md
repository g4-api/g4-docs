# Module 1: Install and Start the Driver

[⬅ Back to overview](README.md)

⏱️ **About 5 minutes**

The driver is one folder with one program. You extract it, start it, and it waits for requests.

In this module, you will:

- Download the driver and the simulator.
- Start the driver.
- Check that it answers.

---

## Step 1: Download two files

1. Open the [releases page](https://github.com/g4-api/swing-driver-server/releases) and choose the newest version.
2. Download the driver for your system.

   | Your system | File |
   | --- | --- |
   | Windows | `Swing.DriverServer.<version>-win-x64.zip` |
   | Linux | `Swing.DriverServer.<version>-linux-x64.tar.gz`, or `linux-arm64` for an ARM processor |
   | Mac with an Apple processor | `Swing.DriverServer.<version>-osx-arm64.tar.gz` |
   | Mac with an Intel processor | `Swing.DriverServer.<version>-osx-x64.tar.gz` |

3. Download `Swing.DriverServer.Simulator.<version>.zip`. It is the same for every system.
4. Extract both into folders of their own. This path uses `C:\swing\driver` and `C:\swing\simulator`.

> **📝 Note:** On Linux and Mac, read [Module 8](08-linux-and-mac.md) first. It has the commands for these systems.

---

## Step 2: Start the driver

Open **Windows PowerShell** and start the program.

```powershell
C:\swing\driver\Swing.DriverServer.exe
```

The driver prints its name and stays open. Leave this window open for the rest of the path.

> **⚠️ Important:** The driver accepts requests from other computers, and a request can start programs. To keep it to
> your own computer, start it with `--host localhost`.

---

## Step 3: Check that it answers

Open a **second** PowerShell window. You type all other commands of this path there.

```powershell
(Invoke-RestMethod http://localhost:5557/status).value
```

The answer says that the driver is ready:

```text
ready message                     sessions
----- -------                     --------
 True ...                         {}
```

You can also open `http://localhost:5557/swagger` in your browser. It lists everything the driver can do.

---

## ✔ Check your work

- [ ] The first window shows the running driver.
- [ ] The status says that `ready` is `True`.
- [ ] The Swagger page opens in your browser.

---

**Next up** 👉 [Module 2: Open the simulator in a session](02-open-the-simulator.md)
