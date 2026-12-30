# Module 2: Open the Simulator in a Session

[⬅ Back to overview](README.md) · [⬅ Module 1](01-install-and-start.md)

⏱️ **About 10 minutes**

The **simulator** is a Swing application made for practice. It has a screen for every kind of control. You now let the
driver start it, which also creates your first session.

In this module, you will:

- Prepare two short helpers for PowerShell.
- Create a session that starts the simulator.
- See how a session ends.

---

## Step 1: Prepare the helpers

The driver speaks JSON over HTTP. Two small functions keep the commands of this path short. Paste them into your second
PowerShell window.

```powershell
$driver = 'http://localhost:5557'

function Invoke-Driver($Method, $Path, $Body) {
    $options = @{ Method = $Method; Uri = "$driver$Path"; ContentType = 'application/json' }
    if ($Body) { $options.Body = ConvertTo-Json $Body -Depth 10 }
    (Invoke-RestMethod @options).value
}

function Find-Control($Locator) {
    $body = @{ using = 'xpath'; value = $Locator }
    (Invoke-Driver Post "/session/$session/element" $body).'element-6066-11e4-a52e-4f735466cecf'
}
```

> **💡 Tip:** The long name in the second function is fixed by the WebDriver standard. Every WebDriver tool uses it to
> mark a control.

---

## Step 2: Create the session

A session needs to know what to start. That goes into `swing:options`.

```powershell
$options = @{
    app = 'C:\swing\simulator\swing-simulator.jar'
    arguments = @('--screen', 'form')
}
$request = @{ capabilities = @{ alwaysMatch = @{ 'swing:options' = $options } } }
$session = (Invoke-Driver Post '/session' $request).sessionId
$session
```

The simulator opens with its form, and PowerShell prints the id of your session.

![The form of the simulator with one control of every kind](images/02-simulator.png)

> **📝 Note:** If Java is not on your search path, add `javaPath = 'C:\path\to\java.exe'` to `$options`.

---

## Step 3: See how a session ends

End the session, and the simulator closes with it. The driver closes an application only if it started it.

```powershell
Invoke-Driver Delete "/session/$session"
```

Then run the commands of step 2 again, because the next modules need the session.

---

## ✔ Check your work

- [ ] `$session` holds an id.
- [ ] The simulator shows the title **Form**.
- [ ] After `Delete`, the simulator is closed, and step 2 opens it again.

---

**Next up** 👉 [Module 3: Find controls](03-find-controls.md)
