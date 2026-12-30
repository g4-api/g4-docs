# Set Swing Property (SetSwingProperty)

[Table of Content](../Home.md)

~14 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

Sets one property of a Java Swing control, such as the value of a slider or the position of a divider.
The value is a whole number, or `true` or `false`.
A flow uses it to reach an exact position that is hard to hit with the mouse.

### Key Features and Functionality

| Feature | Description |
| --- | --- |
| Property Change | Writes `Value` to the property named by `Name` on the control found by `OnElement`. |
| Exact Position | Sets a slider, a scroll bar or a divider to a number instead of dragging it. |
| Selection by Position | Selects a tab, a list entry or a combo box entry by its position from 0. |
| Early Check | Reads the value before the control is searched, so a wrong value changes nothing. |

### Usages in RPA

| Use Case | Description |
| --- | --- |
| Setting Levels | Sets a discount or a volume slider to the number from a data source. |
| Scrolling | Moves a scroll bar to bring the wanted part of a form into view. |
| Tab Changes | Opens a tab by its position when its title changes with the language. |

### Usages in Automation Testing

| Use Case | Description |
| --- | --- |
| Boundary Values | Verifies how a form reacts to the lowest and the highest value of a slider. |
| Layout Checks | Verifies that both sides of a divider stay usable at a given position. |

### Requirements and Limitations

A Swing driver session is required.
The driver permits the value of sliders and scroll bars, the divider position, the caret position of text fields, and the selected position of tabs, lists and combo boxes; another property fails the step.
The text of a field is no property here; type it with a keyboard action.
To check the result with the `ElementAttribute` condition of `Assert`, write the attribute as `Value` with a capital letter; the lower-case name is read as a browser value and comes back empty.

## Examples

### Example No.1

### Set a slider to an exact value

The rule finds a slider with the `Xpath` locator and sets its `value` property.
The `{{$ --Name:value --Value:70}}` parameter syntax binds the property name and a whole number.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetSwingProperty",
    Argument = "{{$ --Name:value --Value:70}}",
    OnElement = "//JSlider[@name='discount']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetSwingProperty")
    .setArgument("{{$ --Name:value --Value:70}}")
    .setOnElement("//JSlider[@name='discount']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetSwingProperty",
    argument: "{{$ --Name:value --Value:70}}",
    onElement: "//JSlider[@name='discount']"
};
```

**JSON:**

```js
{
    "pluginName": "SetSwingProperty",
    "argument": "{{$ --Name:value --Value:70}}",
    "onElement": "//JSlider[@name='discount']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetSwingProperty",
    "argument": "{{$ --Name:value --Value:70}}",
    "onElement": "//JSlider[@name='discount']"
}
```

### Example No.2

### Open a tab by its position

The rule finds a group of tabs with the `Xpath` locator and sets its `selectedIndex` property.
The `{{$ --Name:selectedIndex --Value:1}}` parameter syntax binds the property name and the position of the second tab.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetSwingProperty",
    Argument = "{{$ --Name:selectedIndex --Value:1}}",
    OnElement = "//JTabbedPane[@name='mainTabs']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetSwingProperty")
    .setArgument("{{$ --Name:selectedIndex --Value:1}}")
    .setOnElement("//JTabbedPane[@name='mainTabs']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetSwingProperty",
    argument: "{{$ --Name:selectedIndex --Value:1}}",
    onElement: "//JTabbedPane[@name='mainTabs']"
};
```

**JSON:**

```js
{
    "pluginName": "SetSwingProperty",
    "argument": "{{$ --Name:selectedIndex --Value:1}}",
    "onElement": "//JTabbedPane[@name='mainTabs']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetSwingProperty",
    "argument": "{{$ --Name:selectedIndex --Value:1}}",
    "onElement": "//JTabbedPane[@name='mainTabs']"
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

Carries the property name and its value as one parameter expression, such as `{{$ --Name:value --Value:70}}`.
The step has nothing to set without it.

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

Names the control whose property is set, such as a slider or a group of tabs.
Only this control changes, so an exact locator protects the others.

## Parameters

### Name (Name)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the property to set, such as `value` or `selectedIndex`.
The name decides what changes on the control, and its letter case has to match the Java property.

### Value (Value)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String\|Json      |

Holds the new value: a whole number, `true` or `false`.
A position is counted from 0, so `0` selects the first tab or entry.
Any other text fails the step before the control changes.

## Scope

* Swing Native
