# Set Swing Cell (SetSwingCell)

[Table of Content](../Home.md)

~16 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

Writes text into one cell of a Java Swing table and replaces what was there.
The row is found by its position or by the texts of its other columns.
A flow updates the right record even when the table is sorted differently or the row is out of view.

### Key Features and Functionality

| Feature | Description |
| --- | --- |
| Row by Texts | Finds the row whose columns show the texts in `Where`. |
| Row by Position | Uses the row position in `Row`, counted from 0. |
| Rows out of View | Finds rows that the user has to scroll to. |
| Replaced Text | Clears the cell before it types `Value`. |
| Base64 Input | Decodes `Value` and `Where` when the `Base64` switch is present. |

### Usages in RPA

| Use Case | Description |
| --- | --- |
| Record Updates | Writes a new quantity into the row of a given order number. |
| Data Entry | Fills the columns of a table row by row from a data source. |

### Usages in Automation Testing

| Use Case | Description |
| --- | --- |
| Input Rules | Verifies how a table reacts to a value outside the permitted range. |
| Totals | Verifies that a total changes after a quantity is edited. |

### Requirements and Limitations

A Swing driver session is required.
The cell needs a text editor; click a cell with a check box instead.
The table can refuse a value by its own rules and keep the old one.

## Examples

### Example No.1

### Set a cell of a known record

The rule finds a table with the `Xpath` locator and searches the row whose Order column shows 1003.
The `{{$ --Where:... --Column:... --Value:...}}` parameter syntax binds the row texts, the column header and the new text.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetSwingCell",
    Argument = "{{$ --Where:{\"Order\":\"1003\"} --Column:Quantity --Value:12}}",
    OnElement = "//JTable[@name='orders']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetSwingCell")
    .setArgument("{{$ --Where:{\"Order\":\"1003\"} --Column:Quantity --Value:12}}")
    .setOnElement("//JTable[@name='orders']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetSwingCell",
    argument: "{{$ --Where:{\"Order\":\"1003\"} --Column:Quantity --Value:12}}",
    onElement: "//JTable[@name='orders']"
};
```

**JSON:**

```js
{
    "pluginName": "SetSwingCell",
    "argument": "{{$ --Where:{\"Order\":\"1003\"} --Column:Quantity --Value:12}}",
    "onElement": "//JTable[@name='orders']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetSwingCell",
    "argument": "{{$ --Where:{\"Order\":\"1003\"} --Column:Quantity --Value:12}}",
    "onElement": "//JTable[@name='orders']"
}
```

### Example No.2

### Set a cell by its position

The rule finds a table with the `Xpath` locator and uses its first row.
The `{{$ --Row:0 --Column:... --Value:...}}` parameter syntax binds the row position, the column header and the new text.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetSwingCell",
    Argument = "{{$ --Row:0 --Column:Quantity --Value:12}}",
    OnElement = "//JTable[@name='orders']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetSwingCell")
    .setArgument("{{$ --Row:0 --Column:Quantity --Value:12}}")
    .setOnElement("//JTable[@name='orders']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetSwingCell",
    argument: "{{$ --Row:0 --Column:Quantity --Value:12}}",
    onElement: "//JTable[@name='orders']"
};
```

**JSON:**

```js
{
    "pluginName": "SetSwingCell",
    "argument": "{{$ --Row:0 --Column:Quantity --Value:12}}",
    "onElement": "//JTable[@name='orders']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetSwingCell",
    "argument": "{{$ --Row:0 --Column:Quantity --Value:12}}",
    "onElement": "//JTable[@name='orders']"
}
```

### Example No.3

### Set a cell to a text with dashes

The rule writes the text `Ann --Bob`, which a plain parameter cannot carry.
The `{{$ --Where:... --Column:... --Value:... --Base64}}` parameter syntax binds two encoded values and the switch.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetSwingCell",
    Argument = "{{$ --Where:eyJPcmRlciI6IjEwMDMifQ== --Column:Customer --Value:QW5uIC0tQm9i --Base64}}",
    OnElement = "//JTable[@name='orders']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetSwingCell")
    .setArgument("{{$ --Where:eyJPcmRlciI6IjEwMDMifQ== --Column:Customer --Value:QW5uIC0tQm9i --Base64}}")
    .setOnElement("//JTable[@name='orders']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetSwingCell",
    argument: "{{$ --Where:eyJPcmRlciI6IjEwMDMifQ== --Column:Customer --Value:QW5uIC0tQm9i --Base64}}",
    onElement: "//JTable[@name='orders']"
};
```

**JSON:**

```js
{
    "pluginName": "SetSwingCell",
    "argument": "{{$ --Where:eyJPcmRlciI6IjEwMDMifQ== --Column:Customer --Value:QW5uIC0tQm9i --Base64}}",
    "onElement": "//JTable[@name='orders']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetSwingCell",
    "argument": "{{$ --Where:eyJPcmRlciI6IjEwMDMifQ== --Column:Customer --Value:QW5uIC0tQm9i --Base64}}",
    "onElement": "//JTable[@name='orders']"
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

Carries the row, the column and the text as one parameter expression, such as `{{$ --Row:0 --Column:Quantity --Value:12}}`.
The step has no cell and no text without it.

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

Names the table that holds the cell.
The row and the column are searched in this table only.

## Parameters

### Base64 (Base64)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | Switch            |

Tells the step that `Value` and `Where` are encoded as Base64 (UTF-8).
Use it when a text holds a space followed by two dashes, so the text arrives whole.
Both parameters have to be encoded when both are present.

### Column (Column)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the column by its header, such as `Quantity`.
The header keeps the step valid when the user moves the columns.

### Row (Row)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | Number            |

Sets the position of the row from 0, in the order the user sees.
Use it for tables whose order is fixed, and use `Where` for all others.
A rule holds either `Row` or `Where`, so the record is never ambiguous.

### Value (Value)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Holds the text to write.
It replaces the old text of the cell.
The table decides whether it accepts the text, for example only digits in a number column.

### Where (Where)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String\|Json      |

Names the row by the texts of its columns as a JSON object, such as `{"Order":"1003"}`.
Use the texts the user sees, and add columns until only one row matches.
The step finds the record after sorting, because it does not depend on a position.

## Scope

* Swing Native
