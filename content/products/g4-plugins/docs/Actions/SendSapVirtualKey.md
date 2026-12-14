# Send Sap Virtual Key (SendSapVirtualKey)

[Table of Content](../Home.md)

~15 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

Sends one SAP virtual key to a SAP GUI window through SAP GUI Scripting.
A virtual key is the number SAP GUI gives to a key or function, such as `0` for Enter and `3` for Back.
A flow uses it to confirm a screen, go back, or trigger a function key without typing on the keyboard.

### Key Features and Functionality

| Feature | Description |
| --- | --- |
| Key by Number | Sends the SAP virtual key named by the `Key` number, such as `0` for Enter or `3` for Back. |
| Window Targeting | Sends the key to the window that owns the element located by `OnElement`. |
| Current Window | Sends the key to the current window when `OnElement` is empty. |
| Input Checks | Reports an error and sends nothing when the driver, the key number, or the window is not valid. |

### Usages in RPA

| Use Case | Description |
| --- | --- |
| Confirm a Screen | Sends Enter after the fields of a SAP transaction are filled. |
| Navigate Back | Sends Back to leave a SAP screen and return to the previous one. |
| Answer a Popup | Sends a key to a popup window by locating the popup or a control inside it. |

### Usages in Automation Testing

| Use Case | Description |
| --- | --- |
| Keyboard Navigation | Verifies that a SAP screen reacts to Enter, Back, and other virtual keys. |
| Popup Handling | Verifies that a key sent to a popup window closes or confirms that popup. |

## Examples

### Example No.1

### Send Enter to a located SAP window

The rule locates the SAP main window with the `Xpath` locator and sends virtual key `0`, which is Enter.
The `{{$ --Key:0}}` parameter syntax binds the `Key` parameter at run time.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SendSapVirtualKey",
    Argument = "{{$ --Key:0}}",
    OnElement = "//GuiMainWindow[@id='/app/con[0]/ses[0]/wnd[0]']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SendSapVirtualKey")
    .setArgument("{{$ --Key:0}}")
    .setOnElement("//GuiMainWindow[@id='/app/con[0]/ses[0]/wnd[0]']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SendSapVirtualKey",
    argument: "{{$ --Key:0}}",
    onElement: "//GuiMainWindow[@id='/app/con[0]/ses[0]/wnd[0]']"
};
```

**JSON:**

```js
{
    "pluginName": "SendSapVirtualKey",
    "argument": "{{$ --Key:0}}",
    "onElement": "//GuiMainWindow[@id='/app/con[0]/ses[0]/wnd[0]']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SendSapVirtualKey",
    "argument": "{{$ --Key:0}}",
    "onElement": "//GuiMainWindow[@id='/app/con[0]/ses[0]/wnd[0]']"
}
```

### Example No.2

### Send Back to the current SAP window

The rule sends virtual key `3`, which is Back, and gives no `OnElement` value.
The `{{$ --Key:3}}` parameter syntax binds the `Key` parameter at run time.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SendSapVirtualKey",
    Argument = "{{$ --Key:3}}"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SendSapVirtualKey")
    .setArgument("{{$ --Key:3}}");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SendSapVirtualKey",
    argument: "{{$ --Key:3}}"
};
```

**JSON:**

```js
{
    "pluginName": "SendSapVirtualKey",
    "argument": "{{$ --Key:3}}"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SendSapVirtualKey",
    "argument": "{{$ --Key:3}}"
}
```

### Example No.3

### Send Enter to a popup through a control inside it

The rule locates a button inside a SAP popup with the `Xpath` locator and sends virtual key `0`, which is Enter.
The `{{$ --Key:0}}` parameter syntax binds the `Key` parameter at run time.
The plugin sends the key to the popup window that owns the button.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SendSapVirtualKey",
    Argument = "{{$ --Key:0}}",
    OnElement = "//GuiButton[@id='/app/con[0]/ses[0]/wnd[1]/usr/btnOK']"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SendSapVirtualKey")
    .setArgument("{{$ --Key:0}}")
    .setOnElement("//GuiButton[@id='/app/con[0]/ses[0]/wnd[1]/usr/btnOK']");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SendSapVirtualKey",
    argument: "{{$ --Key:0}}",
    onElement: "//GuiButton[@id='/app/con[0]/ses[0]/wnd[1]/usr/btnOK']"
};
```

**JSON:**

```js
{
    "pluginName": "SendSapVirtualKey",
    "argument": "{{$ --Key:0}}",
    "onElement": "//GuiButton[@id='/app/con[0]/ses[0]/wnd[1]/usr/btnOK']"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SendSapVirtualKey",
    "argument": "{{$ --Key:0}}",
    "onElement": "//GuiButton[@id='/app/con[0]/ses[0]/wnd[1]/usr/btnOK']"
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

Carries the key number as a parameter expression, such as `{{$ --Key:0}}`.
The plugin reads `Key` from it, so a rule without it sends nothing.

### Locator (Locator)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Xpath             |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String            |

Sets how the window or control named in `OnElement` is found; `Xpath` is the default.
It has no effect when `OnElement` is empty, because the key then goes to the current window.

### On Element (OnElement)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | No                |
| **Multiple**      | No                |
| **Value Type**    | String            |

Names the SAP window that receives the key, or any control inside that window.
Use it to reach a popup, because a key sent without it goes to the current window of the SAP session.
Leave it empty to send the key to the current window.

## Parameters

### Key (Key)

| Attribute         | Value             |
| ----------------- | ----------------- |
| **Default Value** | Null              |
| **Depends On**    | None              |
| **Mandatory**     | Yes               |
| **Multiple**      | No                |
| **Value Type**    | Number            |

Sets the SAP virtual key number to send, such as `0` for Enter or `3` for Back.
The number decides which key or function SAP GUI runs, so a wrong number triggers another action on the screen.
The value must be a whole number; any other value reports an error and no key is sent.
The SAP driver accepts numbers from 0 to 99.

## Scope

* Sap Native
