# Recording

The agent can report what the user does in an application, as steps that a flow can repeat. The driver itself has no
route for it. The G4 Swing recorder uses it, and any .NET program can, through the package `G4.Swing.Agents`.

## What becomes a step

| The user | Step | Value |
| --- | --- | --- |
| Clicks a button, a cell, a node, an entry or a tab | `InvokeClick` | None |
| Clicks twice, or with the right button | `InvokeDoubleClick`, `InvokeContextClick` | None |
| Writes into a field and leaves it | `SendKeys` | `text`, `clear` |
| Writes into a password field | `SendKeys` | `text` is `***`, `isRedacted` |
| Chooses from a menu, or uses its shortcut | `SelectSwingMenu` | `path`, `isContextMenu` |
| Edits a cell | `SetSwingCell` | `column`, `where` or `row`, `value` |
| Edits a cell with a password field | `SetSwingCell` | The same, but `value` is `***`, and `isRedacted` |
| Moves a slider, a spinner or a divider | `SetSwingProperty` | `name`, `value` |
| Opens or closes a folder of a tree with its handle or a key | `InvokeSwingMethod` | `method`, `arguments` |
| Chooses files | `SelectSwingFiles` | `paths` |
| Presses Enter, Escape or a function key | `SendKeyboardKey` | `key` |
| Presses another shortcut | `SendKeys` | `text`, `modifiers` |
| Closes a window with its button | `InvokeSwingMethod` | `method` is `close` |

1. One action of the user is one step. Opening a menu, moving through a list with the arrow keys, and everything inside
   a file chooser belong to the step at the end.
2. A field reports its text when the user leaves it. When the text is the same as before, there is no step.
3. A click waits for a moment, because a second one makes it a double click.

## What a step holds

1. **Name, type and time.** The name is the G4 action that repeats the step.
2. **Locators.** Each one found only this control at the moment of the recording. The first is the most stable: the name
   the developer gave, then the text, the label and the tooltip. The last is the position.
3. **Nodes.** The control with the controls around it, from the window down.

A cell is named by its column and by a text that no other row has in the same column, so the step still finds the record
after sorting.

## Rules

1. The text of a password field never leaves the application.
2. The application never waits for the recorder. The steps wait in the agent until they are sent.
3. The driver and a recorder can use the same application at the same time. The recorder then sees the actions of the
   driver too.
4. The recording ends with the connection, and leaves no listener in the application.

## Limits

1. A drag, the wheel and a scroll bar are no steps.
2. A table or a list with more than 1,000 items names an item by its position, and a flow finds it only while it is
   visible.
3. A check box in a cell is recorded as a click.
4. Another process, a window that is not Java, and a JavaFX panel are not recorded.
