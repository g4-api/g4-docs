# Module 9: Use It in a G4 Flow

[⬅ Back to overview](README.md) · [⬅ Module 8](08-linux-and-mac.md)

⏱️ **About 10 minutes**

Sending requests by hand is good for learning. For real work you describe the steps in a **G4 flow**, and G4 runs them.
A flow is a JSON file with rules. Each rule names an action and the control it works on.

In this module, you will:

- Write a flow that changes a cell and uses the menu.
- Let the flow check its own result.
- Run it on the G4 Hub.

---

## Step 1: Check what you need

1. The driver from [Module 1](01-install-and-start.md) runs.
2. A G4 Hub runs on your computer. This path uses its usual address, `http://localhost:9944`.
3. You have a G4 token.

Ask the Hub whether it knows the Swing actions:

```powershell
$cache = Invoke-RestMethod http://localhost:9944/api/v4/g4/integration/cache
($cache | ConvertTo-Json -Depth 20) -match 'SetSwingCell'
```

> **📝 Note:** `False` means that your Hub is older than the Swing actions. Update it first.

---

## Step 2: Write the flow

Save this text as `C:\swing\swing-flow.json`. Put your token in the third line, and change the path of the simulator if
yours is different.

```json
{
    "authentication": {
        "token": "<your-g4-token>"
    },
    "driverParameters": {
        "driver": "SwingDriver",
        "driverBinaries": "http://localhost:5557/wd/hub",
        "capabilities": {
            "alwaysMatch": {
                "swing:options": {
                    "app": "C:\\swing\\simulator\\swing-simulator.jar",
                    "arguments": ["--screen", "tables"]
                }
            }
        }
    },
    "stages": [
        {
            "reference": {
                "name": "Orders"
            },
            "jobs": [
                {
                    "reference": {
                        "name": "Change a quantity"
                    },
                    "rules": [
                        {
                            "$type": "Action",
                            "pluginName": "SetSwingCell",
                            "argument": "{{$ --Where:{\"Order\":\"1003\"} --Column:Quantity --Value:12}}",
                            "onElement": "//JTable[@name='orders']",
                            "locator": "Xpath"
                        },
                        {
                            "$type": "Action",
                            "pluginName": "SelectSwingMenu",
                            "argument": "{{$ --Path:[\"File\",\"Export\",\"CSV\"]}}"
                        },
                        {
                            "$type": "Action",
                            "pluginName": "Assert",
                            "argument": "{{$ --Condition:ElementText --Operator:Match --Expected:CSV}}",
                            "onElement": "//JLabel[@name='status']",
                            "locator": "Xpath"
                        },
                        {
                            "$type": "Action",
                            "pluginName": "CloseBrowser"
                        }
                    ]
                }
            ]
        }
    ]
}
```

Read it from top to bottom:

1. `driverParameters` says which driver to use and what to start. The part `swing:options` is the one from
   [Module 2](02-open-the-simulator.md).
2. `SetSwingCell` finds the row of order 1003 and writes `12` into its quantity.
3. `SelectSwingMenu` chooses **File**, **Export**, **CSV**.
4. `Assert` checks that the status line shows `CSV`.
5. `CloseBrowser` ends the session. The name comes from web automation, and it closes the simulator here.

---

## Step 3: Run it

```powershell
$run = @{
    Method = 'Post'
    Uri = 'http://localhost:9944/api/v4/g4/automation/invoke'
    ContentType = 'application/json'
    InFile = 'C:\swing\swing-flow.json'
}
$response = Invoke-RestMethod @run
($response | ConvertTo-Json -Depth 50) -match '"evaluation":\s*true'
```

The simulator opens, changes and closes. The last line prints `True`, because the check in the flow passed.

> **💡 Tip:** Normal actions such as `InvokeClick` and `SendKeys` also work with Swing. The Swing actions are for the
> parts that a web page does not have: `SetSwingCell`, `SelectSwingMenu`, `SelectSwingFiles`, `SetSwingProperty` and
> `InvokeSwingMethod`.

---

## ✔ Check your work

- [ ] The Hub knows `SetSwingCell`.
- [ ] The simulator opened and closed by itself.
- [ ] The last command printed `True`.

---

🎉 **You did it.** You can now start or join a Swing application, find its controls and automate them. Good next steps:

- [Swing controls](../controls.md) has every route for tables, trees, menus and files.
- [Locators](../locators.md) has the rules of XPath 3.1.
- [Endpoints](../endpoints.md) lists everything the driver can do.

[⬅ Back to overview](README.md)
