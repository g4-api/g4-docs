# Invoke Swing Method (InvokeSwingMethod)

[Table of Content](../Home.md)

~16 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

Calls one method on a Java Swing control, such as `selectAll` on a table or `requestFocusInWindow` on any control.
The arguments are written as a JSON array, so numbers and flags keep their type.
A flow uses it to change a selection or the focus in one step.

### Key Features and Functionality

| Feature | Description |
| --- | --- |
| Method Call | Calls the method named by `Method` on the control found by `OnElement`. |
| Typed Arguments | Passes the `Arguments` JSON array in call order. |
| No Arguments | Calls the method without arguments when `Arguments` is left out. |
| Early Check | Reads the arguments before the control is searched, so a wrong value calls nothing. |

### Usages in RPA

| Use Case | Description |
| --- | --- |
| Bulk Selection | Selects every row of an order table before the rows are copied or deleted. |
| Row Ranges | Selects the rows 2 to 5 of a table before a button acts on them. |
| Text Selection | Selects the text of a field, so the next keys replace it. |

### Usages in Automation Testing

| Use Case | Description |
| --- | --- |
| Selection Rules | Verifies that a button is enabled only when rows are selected. |
| Focus Rules | Verifies what a form shows when a field gets the focus. |

### Requirements and Limitations

A Swing driver session is required.
The driver permits selection methods of tables, trees, lists and text fields, and the focus request of every control; another method fails the step.
The value a method returns is not kept.

## Examples

### Example No.1

### Select all rows

The rule finds a table with the `Xpath` locator and calls `selectAll` on it.
The `{{$ --Method:selectAll}}` parameter syntax binds only the method name.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "InvokeSwingMethod",
    Argument = "{{$ --Method:selectAll}}",
    OnElement = "//JTable[@name='orders']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("InvokeSwingMethod")
    .setArgument("{{$ --Method:selectAll}}")
    .setOnElement("//JTable[@name='orders']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "InvokeSwingMethod",
    argument: "{{$ --Method:selectAll}}",
    onElement: "//JTable[@name='orders']"
};
```

**JSON:**

```js
{
    "pluginName": "InvokeSwingMethod",
    "argument": "{{$ --Method:selectAll}}",
    "onElement": "//JTable[@name='orders']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "InvokeSwingMethod",
    "argument": "{{$ --Method:selectAll}}",
    "onElement": "//JTable[@name='orders']"
}
```

### Example No.2

### Select a range of rows

The rule finds a table with the `Xpath` locator and calls `setRowSelectionInterval` on it.
The `{{$ --Method:... --Arguments:[2,5]}}` parameter syntax binds the method name and two whole numbers.
The first number is the first row and the second number is the last one, both counted from 0.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "InvokeSwingMethod",
    Argument = "{{$ --Method:setRowSelectionInterval --Arguments:[2,5]}}",
    OnElement = "//JTable[@name='orders']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("InvokeSwingMethod")
    .setArgument("{{$ --Method:setRowSelectionInterval --Arguments:[2,5]}}")
    .setOnElement("//JTable[@name='orders']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "InvokeSwingMethod",
    argument: "{{$ --Method:setRowSelectionInterval --Arguments:[2,5]}}",
    onElement: "//JTable[@name='orders']"
};
```

**JSON:**

```js
{
    "pluginName": "InvokeSwingMethod",
    "argument": "{{$ --Method:setRowSelectionInterval --Arguments:[2,5]}}",
    "onElement": "//JTable[@name='orders']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "InvokeSwingMethod",
    "argument": "{{$ --Method:setRowSelectionInterval --Arguments:[2,5]}}",
    "onElement": "//JTable[@name='orders']"
}
```

### Example No.3

### Give a field the focus

The rule finds a text field with the `Xpath` locator and calls `requestFocusInWindow` on it.
The `{{$ --Method:requestFocusInWindow}}` parameter syntax binds only the method name.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "InvokeSwingMethod",
    Argument = "{{$ --Method:requestFocusInWindow}}",
    OnElement = "//JTextField[@name='customer']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("InvokeSwingMethod")
    .setArgument("{{$ --Method:requestFocusInWindow}}")
    .setOnElement("//JTextField[@name='customer']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "InvokeSwingMethod",
    argument: "{{$ --Method:requestFocusInWindow}}",
    onElement: "//JTextField[@name='customer']"
};
```

**JSON:**

```js
{
    "pluginName": "InvokeSwingMethod",
    "argument": "{{$ --Method:requestFocusInWindow}}",
    "onElement": "//JTextField[@name='customer']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "InvokeSwingMethod",
    "argument": "{{$ --Method:requestFocusInWindow}}",
    "onElement": "//JTextField[@name='customer']"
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

Carries the method name and its arguments as one parameter expression, such as `{{$ --Method:selectAll}}`.
The step has nothing to call without it.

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

Names the control the method is called on, such as a table, a tree or a text field.
The method acts on this control only, so an exact locator protects the others.

## Parameters

### Arguments (Arguments)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String\|Json      |

Lists the values for the method as a JSON array in call order, such as `[2,5]`.
Whole numbers and `true` or `false` are accepted, because the methods the driver permits take nothing else.
Leave it out for a method without values.

### Method (Method)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the method to call, such as `selectAll` or `setRowSelectionInterval`.
The name decides what the control does, and its letter case has to match the Java method.

## Scope

* Swing Native
