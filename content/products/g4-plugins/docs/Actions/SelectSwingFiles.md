# Select Swing Files (SelectSwingFiles)

[Table of Content](../Home.md)

~13 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

Selects files in a Java Swing file dialog by their full path and confirms the dialog.
The flow does not click through folders, so it works from any starting folder.

### Key Features and Functionality

| Feature | Description |
| --- | --- |
| One File | Takes the plain path of a single file. |
| Several Files | Takes a JSON array of paths when the dialog permits more than one file. |
| Confirmation | Presses the approve button of the dialog after the selection. |

### Usages in RPA

| Use Case | Description |
| --- | --- |
| Imports | Loads a data file that an earlier step downloaded. |
| Attachments | Adds several documents to a record in one step. |

### Usages in Automation Testing

| Use Case | Description |
| --- | --- |
| File Types | Verifies how an import reacts to a file of the wrong type. |
| Import Results | Verifies the records that appear after a test file is loaded. |

### Requirements and Limitations

A Swing driver session is required, and the dialog has to be open.
The files have to exist on the machine that runs the application.
A native file dialog of Windows is not a Swing dialog and cannot be used.

## Examples

### Example No.1

### Select one file

The rule finds the open file dialog with the `Xpath` locator and selects one file.
The `{{$ --Paths:C:\data\orders.csv}}` parameter syntax binds the plain path.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SelectSwingFiles",
    Argument = "{{$ --Paths:C:\\data\\orders.csv}}",
    OnElement = "//JFileChooser"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SelectSwingFiles")
    .setArgument("{{$ --Paths:C:\\data\\orders.csv}}")
    .setOnElement("//JFileChooser");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SelectSwingFiles",
    argument: "{{$ --Paths:C:\\data\\orders.csv}}",
    onElement: "//JFileChooser"
};
```

**JSON:**

```js
{
    "pluginName": "SelectSwingFiles",
    "argument": "{{$ --Paths:C:\\data\\orders.csv}}",
    "onElement": "//JFileChooser"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SelectSwingFiles",
    "argument": "{{$ --Paths:C:\\data\\orders.csv}}",
    "onElement": "//JFileChooser"
}
```

### Example No.2

### Select several files

The rule finds the open file dialog with the `Xpath` locator and selects two files.
The `{{$ --Paths:[...]}}` parameter syntax binds a JSON array of paths with doubled backslashes.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SelectSwingFiles",
    Argument = "{{$ --Paths:[\"C:\\\\data\\\\a.pdf\",\"C:\\\\data\\\\b.pdf\"]}}",
    OnElement = "//JFileChooser"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SelectSwingFiles")
    .setArgument("{{$ --Paths:[\"C:\\\\data\\\\a.pdf\",\"C:\\\\data\\\\b.pdf\"]}}")
    .setOnElement("//JFileChooser");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SelectSwingFiles",
    argument: "{{$ --Paths:[\"C:\\\\data\\\\a.pdf\",\"C:\\\\data\\\\b.pdf\"]}}",
    onElement: "//JFileChooser"
};
```

**JSON:**

```js
{
    "pluginName": "SelectSwingFiles",
    "argument": "{{$ --Paths:[\"C:\\\\data\\\\a.pdf\",\"C:\\\\data\\\\b.pdf\"]}}",
    "onElement": "//JFileChooser"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SelectSwingFiles",
    "argument": "{{$ --Paths:[\"C:\\\\data\\\\a.pdf\",\"C:\\\\data\\\\b.pdf\"]}}",
    "onElement": "//JFileChooser"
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

Carries the paths as one parameter expression, such as `{{$ --Paths:C:\data\orders.csv}}`.
The step has no file to select without it.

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
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the open file dialog.
`//JFileChooser` fits almost every application, because only one file dialog is open at a time.

## Parameters

### Paths (Paths)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String\|Json      |

Holds the full path of the file, such as `C:\data\orders.csv`.
Write several files as a JSON array, where every backslash is doubled.
The paths belong to the machine of the application, which can differ from the machine of the flow.

## Scope

* Swing Native
