# Module 5: Tables, Trees, Menus and Dialogs

[⬅ Back to overview](README.md) · [⬅ Module 4](04-click-type-read.md)

⏱️ **About 15 minutes**

In Swing, a table paints its cells, and a tree paints its nodes. They are no controls of their own. The driver lists
them as elements anyway, so you find and click them like a button.

In this module, you will:

- Read and change a cell.
- Open a node of a tree.
- Choose a menu item with one request.
- Work with a dialog.

---

## Step 1: Open the table screen

End the session, change the screen and create the session again.

```powershell
Invoke-Driver Delete "/session/$session"
$options.arguments = @('--screen', 'tables')
$session = (Invoke-Driver Post '/session' $request).sessionId
```

---

## Step 2: Read and change a cell

A row contains cells, and a cell knows its column. This locator reads like a sentence: in the row with order 1003, take
the cell of the column **Quantity**.

```powershell
$cell = Find-Control "//JTable[@name='orders']/Row[Cell[@column='Order' and @text='1003']]/Cell[@column='Quantity']"
Invoke-Driver Get "/session/$session/element/$cell/text"
Invoke-Driver Post "/session/$session/element/$cell/clear" @{}
Invoke-Driver Post "/session/$session/element/$cell/value" @{ text = '99' }
Invoke-Driver Get "/session/$session/element/$cell/text"
```

The first text is `14`, and the last one is `99`.

![The cells of the first row, framed by the inspector](images/05-table-cells.png)

> **📝 Note:** The second table has 100,000 rows. For such tables the driver lists only the visible rows. The route
> `cell` reaches the others, as [Swing controls](../controls.md#swing-routes) shows.

---

## Step 3: Click a node of the tree

The list on the left is a tree. Click the node **menus** to open that screen.

```powershell
$node = Find-Control "//Node[@text='menus']"
Invoke-Driver Post "/session/$session/element/$node/click" @{}
```

---

## Step 4: Choose a menu item

A menu item sits inside menus that open one after the other. The driver takes the whole way at once.

```powershell
Invoke-Driver Post "/session/$session/swing/menu" @{ path = @('File', 'Export', 'PDF') }
```

A context menu works the same way, starting from the control you right-click.

```powershell
$area = Find-Control "//JLabel[@name='contextArea']"
Invoke-Driver Post "/session/$session/swing/element/$area/contextmenu" @{ path = @('More', 'Rename') }
```

The status line of the simulator shows `Context Rename`.

---

## Step 5: Work with a dialog

A dialog is a window of its own. Its controls are in the page source like all others, so a locator finds them without
any extra step.

```powershell
$node = Find-Control "//Node[@text='dialogs']"
Invoke-Driver Post "/session/$session/element/$node/click" @{}
Invoke-Driver Get "/session/$session/window/handles"
```

Click one of the buttons of this screen by its text. Then ask for the handles again: there is one more window. A click
that opens a dialog returns at once, so your next request can answer the dialog.

---

## ✔ Check your work

- [ ] The quantity of order 1003 is `99`.
- [ ] The status line shows `Context Rename`.
- [ ] An open dialog adds a window handle.

---

**Next up** 👉 [Module 6: Use the inspector](06-use-the-inspector.md)
