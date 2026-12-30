# Module 4: Click, Type and Read

[⬅ Back to overview](README.md) · [⬅ Module 3](03-find-controls.md)

⏱️ **About 5 minutes**

You have references to a field and a button. Now you use them. The driver sends the clicks and keys straight to the
control, so your own mouse stays free, and the simulator can even be behind other windows.

In this module, you will:

- Replace the text of a field.
- Read it back.
- Click a button and see that the application noticed.

---

## Step 1: Replace the text

Typing adds to the text that is already there, so clear the field first.

```powershell
Invoke-Driver Post "/session/$session/element/$order/clear" @{}
Invoke-Driver Post "/session/$session/element/$order/value" @{ text = '2077' }
```

The field **Order** now shows `2077`.

![The field Order with its new text](images/04-type-text.png)

---

## Step 2: Read it back

Ask the control for its text. Never assume that an action worked.

```powershell
Invoke-Driver Get "/session/$session/element/$order/text"
```

PowerShell prints `2077`.

---

## Step 3: Click a button

```powershell
Invoke-Driver Post "/session/$session/element/$save/click" @{}
$status = Find-Control "//JLabel[@name='status']"
Invoke-Driver Get "/session/$session/element/$status/text"
```

The line at the bottom of the simulator tells what it noticed. Your command prints the same line.

---

## ✔ Check your work

- [ ] The field **Order** shows `2077`.
- [ ] Reading the field prints `2077`.
- [ ] The status line changed after the click on **Save**.

---

**Next up** 👉 [Module 5: Tables, trees, menus and dialogs](05-tables-menus-dialogs.md)
