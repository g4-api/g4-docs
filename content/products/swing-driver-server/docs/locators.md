# Locators

The driver finds controls by `xpath`, `id`, `tag name` and `css selector`. This page describes `xpath`.

The driver evaluates XPath 3.1. Locators written for XPath 1.0 find the same controls. Use `GET /session/{session}/source`
or the inspector to see the elements and attributes that a locator can use.

## Examples

| Locator | Finds |
| --- | --- |
| `//JButton[@text='Save']` | The buttons with this text |
| `(//JButton[@text='Select'])[2]` | The second button with this text |
| `//JButton[lower-case(@text)='save']` | The buttons with this text in any casing |
| `//JButton[matches(@text, '^Save')]` | The buttons whose text starts with `Save` |
| `//JButton[@text=('OK', 'Yes')]` | The buttons with one of these texts |
| `//Row[Cell[@column='Order' and @text='1003']]/Cell[2]` | The second cell of the row with this order |

## Search from an element

`POST /session/{session}/element/{e}/element` starts at the element.

| Locator | Finds |
| --- | --- |
| `./JButton` | The buttons directly inside the element |
| `//JButton` or `.//JButton` | All buttons inside the element |
| `..` | The parent of the element |
| `../JTextField` | The fields beside the element |
| `following-sibling::*[1]` | The control after the element |

1. The driver reads only the element when the locator stays inside it. This is faster than a search of all windows.
2. A locator cannot combine an absolute path with a step out of the element, such as `../JTable | //JButton`. Start every
   path with `.` instead.
3. A row that a large table does not list has no parent in the tree. Find the row through the table instead.

## Errors

A locator with a mistake answers `no such element` with status 404. The message ends with `Reason:` and the cause.

1. The locator must select elements. `count(//JButton)` and `//JButton/@text` return values, so the driver refuses them.
2. Functions that read files, web addresses or environment variables are blocked, for example `doc()`.
