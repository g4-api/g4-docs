# Invoke Sap Method (InvokeSapMethod)

[Table of Content](../Home.md)

~23 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

Calls one SAP GUI Scripting method on a SAP control, such as setting the current cell of a grid or pressing a toolbar button.
The arguments are written as a JSON array, so each value keeps its type on the way to SAP GUI.
A flow uses it for SAP control actions that a plain click or typed text cannot perform.

### Key Features and Functionality

| Feature | Description |
| --- | --- |
| Method Call | Calls the method named by `Method` on the control located by `OnElement`. |
| Typed Arguments | Passes the `Arguments` JSON array in call order; text stays text, whole numbers stay whole numbers, and `true` or `false` stay Booleans. |
| No Arguments | Calls the method without arguments when `Arguments` is left out. |
| Base64 Arguments | Decodes `Arguments` from Base64 when the `Base64` switch is present, then resolves the macros of the decoded text. |
| Input Checks | Reports an error and calls nothing when the driver, the element, or the arguments are not valid. |

### Usages in RPA

| Use Case | Description |
| --- | --- |
| Grid Selection | Sets the current cell of a SAP grid, or clears its selection, before a row is read or changed. |
| Toolbar Actions | Presses a button on the toolbar of a SAP grid by its identifier. |
| Context Menu Items | Picks an item of a SAP context menu by its text. |
| Tree Navigation | Expands or selects a node of a SAP tree by its key. |

### Usages in Automation Testing

| Use Case | Description |
| --- | --- |
| Control Behavior | Verifies that a SAP grid, tree, or toolbar reacts to a scripted method call. |
| Test Setup | Puts a SAP grid, tree, or toolbar into the state a later assertion checks. |

### Requirements and Limitations

A SAP driver session is required.
The SAP driver permits methods for a grid, a tree, a toolbar, a picture, a text editor, and a table; a method outside its list fails the step with the driver's own error.
The value a method returns is not kept, so a method that only reads data has no effect in a flow.

## Examples

### Example No.1

### Call a method with typed arguments

The rule locates a SAP grid with the `Xpath` locator and calls `setCurrentCell` on it.
The `{{$ --Method:... --Arguments:...}}` parameter syntax binds the method name and the JSON array `[1,"MATNR"]`.
The rule passes the row `1` as a whole number and the column `MATNR` as text.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "InvokeSapMethod",
    Argument = "{{$ --Method:setCurrentCell --Arguments:[1,\"MATNR\"]}}",
    OnElement = "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("InvokeSapMethod")
    .setArgument("{{$ --Method:setCurrentCell --Arguments:[1,\"MATNR\"]}}")
    .setOnElement("//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "InvokeSapMethod",
    argument: "{{$ --Method:setCurrentCell --Arguments:[1,\"MATNR\"]}}",
    onElement: "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**JSON:**

```js
{
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:setCurrentCell --Arguments:[1,\"MATNR\"]}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:setCurrentCell --Arguments:[1,\"MATNR\"]}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

### Example No.2

### Call a method without arguments

The rule locates a SAP grid with the `Xpath` locator and calls `clearSelection` on it.
The `{{$ --Method:clearSelection}}` parameter syntax binds only the method name.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "InvokeSapMethod",
    Argument = "{{$ --Method:clearSelection}}",
    OnElement = "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("InvokeSapMethod")
    .setArgument("{{$ --Method:clearSelection}}")
    .setOnElement("//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "InvokeSapMethod",
    argument: "{{$ --Method:clearSelection}}",
    onElement: "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**JSON:**

```js
{
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:clearSelection}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:clearSelection}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

### Example No.3

### Press a toolbar button

The rule locates a SAP grid with the `Xpath` locator and calls `pressToolbarButton` on it.
The `{{$ --Method:... --Arguments:...}}` parameter syntax binds the method name and the JSON array `["&MB_FILTER"]`.
The rule passes the button identifier `&MB_FILTER` as text.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "InvokeSapMethod",
    Argument = "{{$ --Method:pressToolbarButton --Arguments:[\"&MB_FILTER\"]}}",
    OnElement = "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("InvokeSapMethod")
    .setArgument("{{$ --Method:pressToolbarButton --Arguments:[\"&MB_FILTER\"]}}")
    .setOnElement("//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "InvokeSapMethod",
    argument: "{{$ --Method:pressToolbarButton --Arguments:[\"&MB_FILTER\"]}}",
    onElement: "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**JSON:**

```js
{
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:pressToolbarButton --Arguments:[\"&MB_FILTER\"]}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:pressToolbarButton --Arguments:[\"&MB_FILTER\"]}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

### Example No.4

### Call a method with Base64 arguments

The rule calls `selectContextMenuItemByText` on a SAP grid and passes the JSON array `["Print --Preview"]` as Base64.
The `{{$ --Method:... --Arguments:... --Base64}}` parameter syntax binds the method name, the encoded array, and the switch.
The plugin decodes the array before the call.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "InvokeSapMethod",
    Argument = "{{$ --Method:selectContextMenuItemByText --Arguments:WyJQcmludCAtLVByZXZpZXciXQ== --Base64}}",
    OnElement = "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("InvokeSapMethod")
    .setArgument("{{$ --Method:selectContextMenuItemByText --Arguments:WyJQcmludCAtLVByZXZpZXciXQ== --Base64}}")
    .setOnElement("//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "InvokeSapMethod",
    argument: "{{$ --Method:selectContextMenuItemByText --Arguments:WyJQcmludCAtLVByZXZpZXciXQ== --Base64}}",
    onElement: "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
};
```

**JSON:**

```js
{
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:selectContextMenuItemByText --Arguments:WyJQcmludCAtLVByZXZpZXciXQ== --Base64}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:selectContextMenuItemByText --Arguments:WyJQcmludCAtLVByZXZpZXciXQ== --Base64}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlGRID/shellcont/shell']"
}
```

### Example No.5

### Expand a tree node

The rule locates a SAP tree with the `Xpath` locator and calls `expandNode` on it.
The `{{$ --Method:... --Arguments:...}}` parameter syntax binds the method name and the JSON array `["0001"]`.
The rule passes the node key `0001` as text.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "InvokeSapMethod",
    Argument = "{{$ --Method:expandNode --Arguments:[\"0001\"]}}",
    OnElement = "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlTREE/shellcont/shell']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("InvokeSapMethod")
    .setArgument("{{$ --Method:expandNode --Arguments:[\"0001\"]}}")
    .setOnElement("//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlTREE/shellcont/shell']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "InvokeSapMethod",
    argument: "{{$ --Method:expandNode --Arguments:[\"0001\"]}}",
    onElement: "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlTREE/shellcont/shell']"
};
```

**JSON:**

```js
{
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:expandNode --Arguments:[\"0001\"]}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlTREE/shellcont/shell']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "InvokeSapMethod",
    "argument": "{{$ --Method:expandNode --Arguments:[\"0001\"]}}",
    "onElement": "//GuiShell[@id='/app/con[0]/ses[0]/wnd[0]/usr/cntlTREE/shellcont/shell']"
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

Carries the method name and its arguments as one parameter expression, such as `{{$ --Method:clearSelection}}`.
The plugin reads the method from it, so a rule without it has nothing to call.

### Locator (Locator)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Xpath             |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String            |

Sets how the SAP control named in `OnElement` is found.
`Xpath` is the default, which fits a control addressed by its SAP identifier, as in `//GuiShell[@id='...']`.

### On Element (OnElement)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the SAP control the method is called on, such as a grid, a tree, or a toolbar.
The value is required, because the method runs on exactly this control and on no other.

## Parameters

### Arguments (Arguments)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String\|Json      |

Lists the values passed to the method as a JSON array, in call order, such as `[1,"MATNR"]`.
Each value keeps its JSON type, so a row index arrives as a whole number and a column name as text, which is what SAP GUI expects.
Leave it out to call a method that takes no values.
A value that is not a JSON array of text, number, `true`, `false`, or `null` items reports an error and nothing is called.

### Base64 (Base64)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | Switch            |

Tells the plugin that `Arguments` holds the JSON array encoded as Base64 (UTF-8).
Use it when a method argument, such as a menu text, holds a space followed by two dashes, which is otherwise read as the start of another parameter.
The plugin decodes the array and then resolves the macros of the decoded text.
Text that is not valid Base64 reports an error and nothing is called.

### Method (Method)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the SAP GUI Scripting method to call, such as `setCurrentCell` or `pressToolbarButton`.
The name decides which action the SAP control performs, so it must be a method the SAP driver permits for that control; letter case does not matter.

## Scope

* Sap Native
