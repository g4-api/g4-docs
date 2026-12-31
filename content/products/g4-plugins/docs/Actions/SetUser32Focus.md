# Set User32 Focus (SetUser32Focus)

[Table of Content](../Home.md)

~9 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

The primary purpose of the `SetUser32Focus` plugin is to set keyboard focus on a UI element using the Windows User32 API.
This ensures that the target element becomes active and ready for subsequent user interactions or automated actions.

### Key Features and Functionality

| Feature          | Description                                                                                             |
| --- | --- |
| Set Focus Action | Activates the target UI element by setting keyboard focus on it, preparing it for further interactions. |
| Missing Element  | Fails with an error when the target element is not found within the search time.                        |
| Safe Guard       | Fails with an error when the session has no UIA driver.                                                 |

### Usage in RPA

| Usage              | Description                                                                                         |
| --- | --- |
| Element Activation | Use the plugin to ensure a specific UI element is focused before executing further automated tasks. |

### Usage in Automation Testing

| Usage              | Description                                                                           |
| --- | --- |
| Focus Verification | Confirm that the desired UI element receives focus as expected during test execution. |

### Platform

This plugin is designed to work on **Windows** only.

## Examples

### Example No.1

### Set focus on a UI element

The plugin locates the element at `//input[@id='Username']` using the Xpath locator and sets keyboard focus on it.
The `Locator` property defaults to `Xpath` and does not need to be specified explicitly.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetUser32Focus",
    OnElement = "//input[@id='Username']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetUser32Focus")
    .setOnElement("//input[@id='Username']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetUser32Focus",
    onElement: "//input[@id='Username']"
};
```

**JSON:**

```js
{
    "pluginName": "SetUser32Focus",
    "onElement": "//input[@id='Username']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetUser32Focus",
    "onElement": "//input[@id='Username']"
}
```

## Properties

### Locator (Locator)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Xpath             |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String            |

Specifies the locator strategy used to find the target UI element.
Xpath is the only supported locator strategy for User32 elements.

### On Element (OnElement)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | String            |

Specifies the XPath expression that identifies the target UI element on which focus will be set.
This property is required to identify the element.

## Scope

* Windows Native
