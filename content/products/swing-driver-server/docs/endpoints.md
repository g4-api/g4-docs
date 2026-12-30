# Endpoints

This page lists every route of the driver. Each one works under `/` and under `/wd/hub`. Open `/swagger` on a running
driver to try them.

In the routes, `{s}` is the session and `{e}` is an element that an earlier request returned. The result is always in
the `value` member. For failures, see [Troubleshooting](troubleshooting.md).

## Sessions

| Verb | Route | What it does | Request body |
| --- | --- | --- | --- |
| `GET` | `/swing/applications` | Lists the running Swing applications that a session can attach to. | None |
| `GET` | `/session/{s}` | Reads the capabilities of a session. | None |
| `GET` | `/status` | Tells whether the driver is ready, and lists the open sessions. | None |
| `POST` | `/session` | Starts an application or attaches to one, as swing:options says. | Capabilities with `swing:options` |
| `DELETE` | `/session/{s}` | Ends a session, and its application when the driver started it. | None |

The [README](../README.md#create-a-session) describes `swing:options`.

## Windows

| Verb | Route | What it does | Request body |
| --- | --- | --- | --- |
| `GET` | `/session/{s}/window` | Reads the handle of the current window. | None |
| `GET` | `/session/{s}/window/handles` | Reads the handles of the open windows. | None |
| `GET` | `/session/{s}/window/rect` | Reads the place and size of the current window. | None |
| `GET` | `/session/{s}/title` | Reads the title of the current window. | None |
| `GET` | `/session/{s}/screenshot` | Takes a PNG image of the current window, also when other windows cover it. | None |
| `DELETE` | `/session/{s}/window` | Closes the current window and reads the handles of the others. | None |
| `POST` | `/session/{s}/window/maximize` | Maximizes the current window. | None |
| `POST` | `/session/{s}/window` | Switches to a window by its handle or its exact title. | `{"handle": "..."}` |

## Read the controls as XML

| Verb | Route | What it does | Request body |
| --- | --- | --- | --- |
| `GET` | `/session/{s}/dom` | Reads the controls of every open window as an XML document. | None |
| `GET` | `/session/{s}/element/{e}/dom` | Reads one control with everything inside it as an XML document. | None |
| `GET` | `/session/{s}/source` | Reads the controls of every open window as the page source. | None |

## Find and read controls

| Verb | Route | What it does | Request body |
| --- | --- | --- | --- |
| `POST` | `/session/{s}/element/{e}/element` | Finds the first matching control inside a control. | Locator |
| `POST` | `/session/{s}/element/{e}/elements` | Finds every matching control inside a control. | Locator |
| `POST` | `/session/{s}/element` | Finds the first matching control in the open windows. | Locator |
| `POST` | `/session/{s}/elements` | Finds every matching control in the open windows. | Locator |
| `GET` | `/session/{s}/element/{e}/attribute/{name}` | Reads one attribute of a control, or null when it has none. | None |
| `GET` | `/session/{s}/element/{e}/enabled` | Tells whether a control accepts input. | None |
| `GET` | `/session/{s}/element/{e}/name` | Reads the Swing class of a control. | None |
| `GET` | `/session/{s}/element/{e}/rect` | Reads the place and size of a control. | None |
| `GET` | `/session/{s}/element/{e}/selected` | Tells whether a button or an item is selected. | None |
| `GET` | `/session/{s}/element/{e}/text` | Reads the text of a control. A password is never returned. | None |
| `GET` | `/session/{s}/element/{e}/screenshot` | Takes a PNG image of a control, also when other windows cover it. | None |

The locator body has two members. The [README](../README.md#find-controls) lists the strategies.

```json
{
    "using": "xpath",
    "value": "//JButton[@text='Save']"
}
```

## Operate controls

| Verb | Route | What it does | Request body |
| --- | --- | --- | --- |
| `POST` | `/session/{s}/element/{e}/clear` | Clears the text of a control. | None |
| `POST` | `/session/{s}/element/{e}/click` | Clicks a control. Returns also when the click opened a dialog. | None |
| `POST` | `/session/{s}/element/{e}/value` | Types a text into a control. | `{"text": "..."}` |

## Keyboard, mouse and wheel

| Verb | Route | What it does | Request body |
| --- | --- | --- | --- |
| `DELETE` | `/session/{s}/actions` | Releases the keys and buttons that are still pressed. | None |
| `POST` | `/session/{s}/actions` | Plays keys, pointer and wheel. The viewport is the whole screen. | W3C actions |

## Swing controls

| Verb | Route | What it does |
| --- | --- | --- |
| `POST` | `/session/{s}/swing/element/{e}/activate` | Brings an internal frame, or the window of a control, to the front. |
| `POST` | `/session/{s}/swing/element/{e}/close` | Closes an internal frame or the window of a control. The application can ask a question first. |
| `POST` | `/session/{s}/swing/element/{e}/collapse` | Closes a node of a tree. |
| `POST` | `/session/{s}/swing/element/{e}/expand` | Opens a node of a tree and waits for nodes that load late. |
| `POST` | `/session/{s}/swing/element/{e}/cell` | Finds a cell of a table by its row, or by texts of the row, and its column. Finds the row without a column. |
| `POST` | `/session/{s}/swing/element/{e}/item` | Finds an entry of a list or a combo box, or a tab, by its text or its position. |
| `POST` | `/session/{s}/swing/element/{e}/node` | Finds a node of a tree by the texts that lead to it, and opens the folders above it. |
| `POST` | `/session/{s}/swing/element/at` | Finds the control or the item at a place of the screen. |
| `GET` | `/session/{s}/swing/element/pointer` | Finds the control or the item under the mouse. |
| `GET` | `/session/{s}/swing/screens` | Lists the place and size of every screen, the main one first. |
| `POST` | `/session/{s}/swing/element/{e}/contextmenu` | Opens the context menu of a control and chooses an item, in one step. |
| `POST` | `/session/{s}/swing/element/{e}/menu` | Chooses an item below a menu, a menu bar or an internal frame. |
| `POST` | `/session/{s}/swing/element/{e}/call` | Calls an allowed method of a control. |
| `POST` | `/session/{s}/swing/menu` | Chooses an item of an open context menu or of the menu bar of the current window. |
| `POST` | `/session/{s}/swing/element/{e}/property` | Reads an allowed property of a control, or writes it when the request has a value. |
| `POST` | `/session/{s}/swing/element/{e}/maximize` | Maximizes an internal frame or the window of a control. |
| `POST` | `/session/{s}/swing/element/{e}/restore` | Gives an internal frame, its icon or a window the normal size. |
| `POST` | `/session/{s}/swing/element/{e}/files` | Chooses files in a file chooser and confirms it. |

[Swing controls](controls.md) shows the request bodies and lists the allowed methods and properties.
