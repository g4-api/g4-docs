# Select Swing Menu (SelectSwingMenu)

[Table of Content](../Home.md)

~16 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

Selects an item of a Java Swing menu by the texts the user reads on the way to it.
It works with the menu bar of the window, one menu or internal frame, and the context menu of a control.
The whole path is one step, so a menu does not close halfway when another window comes to the front.

### Key Features and Functionality

| Feature | Description |
| --- | --- |
| Menu Bar | Selects from the current window when `OnElement` is left out. |
| One Menu | Selects below the menu or internal frame found by `OnElement`. |
| Context Menu | Right-clicks the control and selects from its context menu when `ContextMenu` is present. |
| Late Items | Waits up to `Timeout` for items that the application adds when the menu opens. |

### Usages in RPA

| Use Case | Description |
| --- | --- |
| Exports | Starts an export through File, Export and the wanted format. |
| Screen Navigation | Opens a screen that is reachable only through the menu bar. |
| Record Actions | Renames or deletes a record through its context menu. |

### Usages in Automation Testing

| Use Case | Description |
| --- | --- |
| Menu Structure | Verifies that a menu item exists and opens the right screen. |
| Permissions | Verifies that a locked menu item cannot be selected. |

### Requirements and Limitations

A Swing driver session is required.
The texts have to match exactly, including three dots at the end of an item.
A disabled or missing item fails the step.

## Examples

### Example No.1

### Select from the menu bar

The rule names no control, so it uses the menu bar of the current window.
The `{{$ --Path:[...]}}` parameter syntax binds the texts of the two menus and the item.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SelectSwingMenu",
    Argument = "{{$ --Path:[\"File\",\"Export\",\"PDF\"]}}"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SelectSwingMenu")
    .setArgument("{{$ --Path:[\"File\",\"Export\",\"PDF\"]}}");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SelectSwingMenu",
    argument: "{{$ --Path:[\"File\",\"Export\",\"PDF\"]}}"
};
```

**JSON:**

```js
{
    "pluginName": "SelectSwingMenu",
    "argument": "{{$ --Path:[\"File\",\"Export\",\"PDF\"]}}"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SelectSwingMenu",
    "argument": "{{$ --Path:[\"File\",\"Export\",\"PDF\"]}}"
}
```

### Example No.2

### Select from a context menu

The rule finds a table with the `Xpath` locator, right-clicks it and selects an item of its context menu.
The `{{$ --Path:Delete --ContextMenu}}` parameter syntax binds one text and the switch.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SelectSwingMenu",
    Argument = "{{$ --Path:Delete --ContextMenu}}",
    OnElement = "//JTable[@name='orders']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SelectSwingMenu")
    .setArgument("{{$ --Path:Delete --ContextMenu}}")
    .setOnElement("//JTable[@name='orders']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SelectSwingMenu",
    argument: "{{$ --Path:Delete --ContextMenu}}",
    onElement: "//JTable[@name='orders']"
};
```

**JSON:**

```js
{
    "pluginName": "SelectSwingMenu",
    "argument": "{{$ --Path:Delete --ContextMenu}}",
    "onElement": "//JTable[@name='orders']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SelectSwingMenu",
    "argument": "{{$ --Path:Delete --ContextMenu}}",
    "onElement": "//JTable[@name='orders']"
}
```

### Example No.3

### Wait for items that load late

The rule selects an item that the application adds after the menu opens.
The `{{$ --Path:[...] --Timeout:00:00:10}}` parameter syntax binds the path and the longest wait.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SelectSwingMenu",
    Argument = "{{$ --Path:[\"Recent\",\"Order 1003\"] --Timeout:00:00:10}}"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SelectSwingMenu")
    .setArgument("{{$ --Path:[\"Recent\",\"Order 1003\"] --Timeout:00:00:10}}");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SelectSwingMenu",
    argument: "{{$ --Path:[\"Recent\",\"Order 1003\"] --Timeout:00:00:10}}"
};
```

**JSON:**

```js
{
    "pluginName": "SelectSwingMenu",
    "argument": "{{$ --Path:[\"Recent\",\"Order 1003\"] --Timeout:00:00:10}}"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SelectSwingMenu",
    "argument": "{{$ --Path:[\"Recent\",\"Order 1003\"] --Timeout:00:00:10}}"
}
```

## Properties

### Argument (Argument)

| Attribute          | Value              |
| ------------------ | ------------------ |
| **Default Value**  | Null               |
| **Depends On**     | None               |
| **Mandatory**      | Yes                |
| **Multiple**       | No                 |
| **Value Type**     | String\|Expression |

Carries the path and the switches as one parameter expression, such as `{{$ --Path:Paste --ContextMenu}}`.
The step has no item to select without it.

### Locator (Locator)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Xpath             |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String            |

Sets how the control in `OnElement` is found.
`Xpath` is the default, which reads the control tree the Swing driver reports.

### On Element (OnElement)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the menu, the internal frame, or the control with the context menu.
Leave it out to select from the menu bar of the current window.
The `ContextMenu` switch needs it, because a context menu belongs to one control.

## Parameters

### Context Menu (ContextMenu)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | Switch            |

Selects from the context menu of the control in `OnElement` instead of a normal menu.
The driver right-clicks the control and selects in one step, so the menu cannot close in between.

### Path (Path)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String\|Json      |

Lists the exact texts from the top as a JSON array, such as `["File","Export","PDF"]`.
A menu with a single step accepts the plain text, such as `Paste`.
The texts decide which item is selected, so they have to match what the user sees.

### Timeout (Timeout)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | Time\|Number      |

Sets how long to wait for items that appear late, such as `00:00:10`.
The default is 3 seconds, which is enough for menus with fixed items.
Raise it when the application loads the items of a menu from a server.

## Scope

* Swing Native
