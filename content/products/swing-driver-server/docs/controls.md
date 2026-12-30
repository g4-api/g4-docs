# Swing Controls

This page shows how to work with the parts of Swing that the standard WebDriver routes do not cover. All paths start
with `/session/{session}`, and all requests are `POST` unless the table says otherwise.

## Items are elements

A table paints its cells, and a tree paints its nodes; they are no controls of their own. The driver lists them as
elements anyway, so a normal locator finds them, and the normal routes click and read them.

| Control | Elements inside it | Example |
| --- | --- | --- |
| `JTable` | `Row` with `Cell` | `//JTable/Row[Cell[@column='Order' and @text='1003']]/Cell[@column='Paid']` |
| `JTableHeader` | `Column` | `//JTableHeader/Column[@text='Quantity']` |
| `JTree` | `Node` inside `Node` | `//Node[@text='Sales']/Node[1]` |
| `JList`, `JComboBox` | `Item` | `//JComboBox[@name='country']/Item[@text='Israel']` |
| `JTabbedPane` | `Tab` | `//Tab[@text='Address']` |
| `JMenu` | `JMenuItem` and `JMenu` | `//JMenuItem[@text='Save']` |

1. The text is what the user sees, not the value behind it.
2. A control with more than 1,000 items lists only the visible ones and has the attribute `partial="true"`. The first
   1,000 entries are listed for a combo box. Use the routes below to reach the others.
3. A closed node lists no children, as on the screen.
4. A reference to a cell names the record. It stays valid when the user sorts the table, and is stale when a filter
   hides the row. When the application inserts or removes rows, find the cell again.
5. Typing into a cell opens its editor and stores the text. Typing adds to the text, so clear the cell first.

## Swing routes

`{e}` is the reference of an element.

| Route | Body | Effect |
| --- | --- | --- |
| `/swing/element/{e}/cell` | `{"row": 55, "column": "Quantity"}` | Finds a cell in any row |
| `/swing/element/{e}/cell` | `{"where": {"Order": "1003"}, "column": "Paid"}` | Finds a cell by the texts of its row |
| `/swing/element/{e}/item` | `{"text": "Germany"}` or `{"index": 2}` | Finds an entry or a tab |
| `/swing/element/{e}/node` | `{"path": ["Folder 2", "File 3"]}` | Opens the folders and finds the node |
| `/swing/element/{e}/expand` | None | Opens a node and waits for its children |
| `/swing/element/{e}/collapse` | None | Closes a node |
| `/swing/menu` | `{"path": ["File", "Export", "PDF"]}` | Chooses from the current window |
| `/swing/element/{e}/menu` | `{"path": ["Export", "PDF"]}` | Chooses below one menu or internal frame |
| `/swing/element/{e}/contextmenu` | `{"path": ["More", "Rename"]}` | Right-clicks and chooses, in one step |
| `/swing/element/{e}/activate` | None | Brings an internal frame to the front |
| `/swing/element/{e}/maximize` | None | Maximizes an internal frame |
| `/swing/element/{e}/restore` | None | Gives it the normal size |
| `/swing/element/{e}/close` | None | Closes it |
| `/swing/element/{e}/files` | `{"paths": ["C:\\data\\a.csv"]}` | Chooses files in a `JFileChooser` |
| `/swing/element/at` | `{"x": 200, "y": 150}` | Finds the element at a place of the screen |
| `/swing/element/{e}/property` | `{"name": "value", "value": 70}` | Writes a property, or reads it without a value |
| `/swing/element/{e}/call` | `{"member": "selectAll"}` | Calls a method |

1. The routes with a path, and `expand`, wait up to 3 seconds for things that load late. Change the time with
   `timeout` in milliseconds.
2. Only listed properties and methods can be used. Others return `unsupported operation`. The list is in
   `java/engine/src/g4/swing/engine/Members.java`.
3. `/swing/element/at` looks in the current window. Add `"window"` with a window handle to look in another one.
4. The property `value` of a `JSpinner` takes whole numbers inside its limits. Type any other value into it.
5. The method `close` on a window closes it as its own button does, so the application can still ask a question.
6. A native Windows file dialog is not a `JFileChooser`, and the driver cannot use it.

## Keys, mouse and wheel

`POST /actions` plays keys, one or more mouse sources and the wheel, and `DELETE /actions` releases what is still
pressed. The driver checks the whole request first; when an action is not supported, it sends nothing.

1. The actions go to the application as events. The real mouse does not move, and the window can be in the background.
2. The viewport is the whole screen, in the same coordinates as the rectangle of an element.
3. A wheel distance of 100 is one notch.
4. On a Mac, Swing uses the command key for shortcuts and for a second selection. Send `\uE03D` instead of the control
   key `\uE009`.
5. A drag that uses the drag and drop of the operating system needs real input.

Set `realInput` to `true` in `swing:options` to use the real mouse and keyboard for the actions route. The window then
comes to the front, and nobody else can use the computer meanwhile.

## Work in the background

An application without the focus behaves a little differently, because Swing itself does:

1. A field that checks or stores its text when it loses the focus does so only when the focus really moves.
2. An open context menu closes when another window comes to the front. Use the `contextmenu` route, which needs one
   request.
3. Keys of the `actions` route go to the field with the focus. When another application takes the focus right after a
   click, Java can give it back to the previous field. The `value` route types into its element in any case.
