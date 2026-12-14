# Set Sap Property (SetSapProperty)

[Table of Content](../Home.md)

~19 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

Sets one SAP GUI Scripting property on a SAP control, such as the selected rows of a grid or a scroll position.
The value is written as one JSON value, so text, numbers, and Booleans keep their type on the way to SAP GUI.
A flow uses it to change control state that a plain click or typed text cannot change.

### Key Features and Functionality

| Feature | Description |
| --- | --- |
| Property Assignment | Assigns `Value` to the property named by `Name` on the control located by `OnElement`. |
| Typed Value | Keeps the JSON type: quoted text stays text, whole numbers stay whole numbers, `true` or `false` stay Booleans, and `null` stays a null value. |
| Base64 Value | Decodes `Value` from Base64 when the `Base64` switch is present, then resolves the macros of the decoded text. |
| Input Checks | Reports an error and sets nothing when the driver, the element, or the value is not valid. |

### Usages in RPA

| Use Case | Description |
| --- | --- |
| Row Selection | Selects the rows of a SAP grid before a toolbar action runs on them. |
| Scrolling | Moves the scroll position of a SAP table or screen area to reach more rows. |
| Grid Positioning | Sets the current row, the current column, or the first visible row of a SAP grid. |

### Usages in Automation Testing

| Use Case | Description |
| --- | --- |
| State Setup | Puts a SAP control into a known state before a test checks its behavior. |
| Selection Behavior | Verifies that a SAP screen reacts to a changed selection or scroll position. |

### Requirements and Limitations

A SAP driver session is required.
The SAP driver permits the selection and position properties of a grid, and the scroll positions of a table, a scroll area, or a screen area.
A property outside that list fails the step with the driver's own error.

## Examples

### Example No.1

### Set a property to a text value

The rule locates a SAP grid with the `Xpath` locator and sets its `selectedRows` property.
The `{{$ --Name:selectedRows --Value:"0"}}` parameter syntax binds the property name and one JSON value.
The plugin assigns the quoted value `"0"` as the text `0`.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetSapProperty",
    Argument = "{{$ --Name:selectedRows --Value:\"0\"}}",
    OnElement = "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetSapProperty")
    .setArgument("{{$ --Name:selectedRows --Value:\"0\"}}")
    .setOnElement("//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetSapProperty",
    argument: "{{$ --Name:selectedRows --Value:\"0\"}}",
    onElement: "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**JSON:**

```js
{
    "pluginName": "SetSapProperty",
    "argument": "{{$ --Name:selectedRows --Value:\"0\"}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetSapProperty",
    "argument": "{{$ --Name:selectedRows --Value:\"0\"}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

### Example No.2

### Set a property to a number value

The rule locates a SAP grid with the `Xpath` locator and sets its `firstVisibleRow` property.
The `{{$ --Name:firstVisibleRow --Value:20}}` parameter syntax binds the property name and one JSON value.
The plugin assigns the unquoted value `20` as a whole number.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetSapProperty",
    Argument = "{{$ --Name:firstVisibleRow --Value:20}}",
    OnElement = "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetSapProperty")
    .setArgument("{{$ --Name:firstVisibleRow --Value:20}}")
    .setOnElement("//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetSapProperty",
    argument: "{{$ --Name:firstVisibleRow --Value:20}}",
    onElement: "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**JSON:**

```js
{
    "pluginName": "SetSapProperty",
    "argument": "{{$ --Name:firstVisibleRow --Value:20}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetSapProperty",
    "argument": "{{$ --Name:firstVisibleRow --Value:20}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

### Example No.3

### Set the scroll position of a table

The rule locates a SAP table with the `Xpath` locator and sets its `verticalScrollbar.position` property.
The `{{$ --Name:verticalScrollbar.position --Value:10}}` parameter syntax binds the property name and one JSON value.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetSapProperty",
    Argument = "{{$ --Name:verticalScrollbar.position --Value:10}}",
    OnElement = "//GuiTableControl[@id='/app/con[0]/ses[0]/wnd[0]/usr/tblSAPLCOMKTCTRL_0120']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetSapProperty")
    .setArgument("{{$ --Name:verticalScrollbar.position --Value:10}}")
    .setOnElement("//GuiTableControl[@id='/app/con[0]/ses[0]/wnd[0]/usr/tblSAPLCOMKTCTRL_0120']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetSapProperty",
    argument: "{{$ --Name:verticalScrollbar.position --Value:10}}",
    onElement: "//GuiTableControl[@id='/app/con[0]/ses[0]/wnd[0]/usr/tblSAPLCOMKTCTRL_0120']"
};
```

**JSON:**

```js
{
    "pluginName": "SetSapProperty",
    "argument": "{{$ --Name:verticalScrollbar.position --Value:10}}",
    "onElement": "//GuiTableControl[@id='/app/con[0]/ses[0]/wnd[0]/usr/tblSAPLCOMKTCTRL_0120']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetSapProperty",
    "argument": "{{$ --Name:verticalScrollbar.position --Value:10}}",
    "onElement": "//GuiTableControl[@id='/app/con[0]/ses[0]/wnd[0]/usr/tblSAPLCOMKTCTRL_0120']"
}
```

### Example No.4

### Set a property with a Base64 value

The rule sets the `currentCellColumn` property of a SAP grid and passes the JSON value `"MATNR"` as Base64.
The `{{$ --Name:... --Value:... --Base64}}` parameter syntax binds the property name, the encoded value, and the switch.
The plugin decodes the value and assigns the text `MATNR`.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetSapProperty",
    Argument = "{{$ --Name:currentCellColumn --Value:Ik1BVE5SIg== --Base64}}",
    OnElement = "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetSapProperty")
    .setArgument("{{$ --Name:currentCellColumn --Value:Ik1BVE5SIg== --Base64}}")
    .setOnElement("//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetSapProperty",
    argument: "{{$ --Name:currentCellColumn --Value:Ik1BVE5SIg== --Base64}}",
    onElement: "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**JSON:**

```js
{
    "pluginName": "SetSapProperty",
    "argument": "{{$ --Name:currentCellColumn --Value:Ik1BVE5SIg== --Base64}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetSapProperty",
    "argument": "{{$ --Name:currentCellColumn --Value:Ik1BVE5SIg== --Base64}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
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

Carries the property name and its value as one parameter expression, such as `{{$ --Name:firstVisibleRow --Value:20}}`.
The plugin reads both from it, so a rule without it has nothing to set.

### Locator (Locator)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Xpath             |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String            |

Sets how the grid, table, or other control named in `OnElement` is found.
`Xpath` is the default, so a rule may leave it out when `OnElement` is an XPath.

### On Element (OnElement)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the SAP control whose property is set, such as a grid or a table.
The value is required, because the property changes on exactly this control and on no other.

## Parameters

### Base64 (Base64)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | Switch            |

Tells the plugin that `Value` holds the JSON value encoded as Base64 (UTF-8).
Use it when the text to assign holds a space followed by two dashes, which is otherwise read as the start of another parameter.
Macros inside the decoded value are resolved after decoding.
Text that is not valid Base64 reports an error and nothing is set.

### Name (Name)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the SAP GUI Scripting property to set, such as `selectedRows` or `verticalScrollbar.position`.
The name decides which state of the SAP control changes, so it must be a property the SAP driver permits for that control; letter case does not matter.

### Value (Value)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String\|Json      |

Holds the value to assign as one JSON value: quoted text, a number, `true`, `false`, or `null`.
The JSON type is kept, so `"0"` assigns the text 0 and `0` assigns the number 0, and SAP GUI receives the type the property expects.
A number with a fraction is assigned as a floating-point number.
A value that is not one plain JSON value reports an error and nothing is set.

## Scope

* Sap Native
