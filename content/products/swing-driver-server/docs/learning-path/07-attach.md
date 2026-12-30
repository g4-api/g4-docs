# Module 7: Attach to a Running Application

[⬅ Back to overview](README.md) · [⬅ Module 6](06-use-the-inspector.md)

⏱️ **About 5 minutes**

Sometimes the application is already open, for example because a user logged on. Then the driver does not start it. It
**attaches**: it joins the running program and leaves it open at the end.

In this module, you will:

- List the running Swing applications.
- Attach to one of them.
- Join the same session from the inspector.

---

## Step 1: List the applications

Start the simulator yourself, as a user does, and ask the driver what it sees.

```powershell
Start-Process java -ArgumentList '-jar', 'C:\swing\simulator\swing-simulator.jar', '--title', 'Orders'
Invoke-Driver Get '/swing/applications'
```

The answer has the process, the main class and, on Windows, the titles of the windows.

---

## Step 2: Attach

Say which application you mean: with its `processId`, its `mainClass` or its `windowTitle`.

```powershell
$options = @{ attach = @{ windowTitle = 'Orders' } }
$request = @{ capabilities = @{ alwaysMatch = @{ 'swing:options' = $options } } }
$session = (Invoke-Driver Post '/session' $request).sessionId
```

> **📝 Note:** Java 21 and newer print a warning when a driver attaches. It is harmless. `windowTitle` works on Windows
> only; use `processId` or `mainClass` on the other systems.

---

## Step 3: Join from the inspector

1. In the inspector, press **Create session** and open **Attach to open session**.
2. Press **Refresh**, choose your session and press **Attach**.

The first tab of the same window creates a new session. It can also save your settings under a name.

![The dialog that creates a session](images/07-create-session.png)

Press **Disconnect** when you are done. A session that you only joined stays open for the program that created it.

Then end the session yourself:

```powershell
Invoke-Driver Delete "/session/$session"
```

The simulator stays open, because the driver did not start it.

---

## ✔ Check your work

- [ ] `/swing/applications` lists the simulator.
- [ ] The inspector shows the session you created in PowerShell.
- [ ] After `Delete`, the simulator is still open.

---

**Next up** 👉 [Module 8: Linux and Mac](08-linux-and-mac.md)
