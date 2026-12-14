# Stop Automation (StopAutomation)

[Table of Content](../Home.md)

~18 min · Action Plugin · [Roei Sabag](https://www.linkedin.com/in/roei-sabag-247aa18/)

## Description

### Purpose

Stops the whole automation the rule belongs to. The stop covers the run the rule is in, every other run that shares its automation id, and every data row of the same invocation. Stopped runs start no more stages, jobs or rules, so a flow can end everything at once when there is no reason to go on. A stopped run is not a failed run.

### Key Features and Functionality

| Feature | Description |
| --- | --- |
| Whole Automation Stop | Stops the run the rule is in and every other run that shares its automation id. |
| Data Row Stop | Stops every data row of the same invocation. Rows that have not started yet do not start. |
| No Further Steps | A stopped run skips the rest of the job, including the rest of a loop or a branch, and starts no later job or stage. |
| Own Driver Jobs and Stages | Jobs and stages that have their own `driverParameters` do not start either. |
| Parallel Lanes | Stops the lanes of a Parallel container, background lanes included. A lane that waits for its turn does not start. |
| Driver Cleanup | Each stopped run closes the driver sessions it opened itself and removes them from the driver registry. |
| Normal End | Skipped rules stay reported as not started. No exception is reported for the stop. The rule that was running when the stop arrived is reported as complete. |
| Same Stop as a Client | It is the same stop as the Stop request of a client, for example the Stop button of the workflow designer. |
| No Arguments | Takes no argument, no parameters and no element. |

### Usages in RPA

| Use Case | Description |
| --- | --- |
| Guard Condition | Place it inside a `SetCondition` branch to stop the automation when a guard condition fails. |
| Fatal State in a Data Row | Stop all data rows when one row finds a state that blocks them all, such as a system under maintenance or a locked login. |
| Stop from a Parallel Lane | Stop every lane of a Parallel container from one lane. |

### Usages in Automation Testing

| Use Case | Description |
| --- | --- |
| Precondition Guard | Stop the test run inside a `SetCondition` branch when a precondition check fails. The skipped rules are reported as not started, not as failed. |
| System Under Maintenance | Stop the remaining data rows of a data-driven test when one row finds the system under maintenance. |
| Locked Login | Stop all data rows when one row finds the test login locked, so the rows that have not started do not start. |

### Requirements and Limitations

| Topic | Description |
| --- | --- |
| Shared Automation Id | Two invocations that use the same automation id at the same time are both stopped. The id is all the engine has to tell them apart. |
| Drivers of Other Runs | A driver that the run reached with the `Id(...)` driver function was opened by another run and stays open. |
| StopFlow | `StopFlow` closes only the current driver and skips only the rules that run on that driver. A job or stage with its own driver still runs, so a flow can close one session and continue on another. |
| CloseBrowser | `CloseBrowser` only closes the browser. |

## Examples

### Example No.1

### Stop the Whole Automation

Stops the run the rule is in, every other run that shares its automation id, and every data row of the same invocation.
The rule needs no argument. Place it at the point where nothing more should run.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "StopAutomation"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("StopAutomation");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "StopAutomation"
};
```

**JSON:**

```js
{
    "pluginName": "StopAutomation"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "StopAutomation"
}
```

### Example No.2

### Stop All Data Rows When the System Is Under Maintenance

A `SetCondition` rule checks whether the text of the element `#statusBanner` equals `System under maintenance`.
When it does, the `true` branch runs `StopAutomation`, which stops every data row of the invocation, including rows that have not started yet.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetCondition",
    Argument = "{{$ --Condition:ElementText --Operator:Equal --Expected:System under maintenance}}",
    Locator = "CssSelector",
    OnElement = "#statusBanner"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetCondition")
    .setArgument("{{$ --Condition:ElementText --Operator:Equal --Expected:System under maintenance}}")
    .setLocator("CssSelector")
    .setOnElement("#statusBanner");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetCondition",
    argument: "{{$ --Condition:ElementText --Operator:Equal --Expected:System under maintenance}}",
    locator: "CssSelector",
    onElement: "#statusBanner"
};
```

**JSON:**

```js
{
    "pluginName": "SetCondition",
    "argument": "{{$ --Condition:ElementText --Operator:Equal --Expected:System under maintenance}}",
    "locator": "CssSelector",
    "onElement": "#statusBanner"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetCondition",
    "argument": "{{$ --Condition:ElementText --Operator:Equal --Expected:System under maintenance}}",
    "locator": "CssSelector",
    "onElement": "#statusBanner"
}
```

### Example No.3

### Stop the Automation When a Guard Condition Fails

A `SetCondition` rule compares the page URL with `https://portal.example.com/dashboard` using the `NotMatch` operator.
When the URL does not match, the `true` branch runs `StopAutomation` and no more stages, jobs or rules start.

**CSharp:**

```csharp
var actionRule = new ActionRuleModel
{
    PluginName = "SetCondition",
    Argument = "{{$ --Condition:PageUrl --Operator:NotMatch --Expected:https://portal.example.com/dashboard}}"
};
```

**Java:**

```java
ActionRuleModel actionRule = new ActionRuleModel()
    .setPluginName("SetCondition")
    .setArgument("{{$ --Condition:PageUrl --Operator:NotMatch --Expected:https://portal.example.com/dashboard}}");
```

**Javascript:**

```js
var actionRule = {
    pluginName: "SetCondition",
    argument: "{{$ --Condition:PageUrl --Operator:NotMatch --Expected:https://portal.example.com/dashboard}}"
};
```

**JSON:**

```js
{
    "pluginName": "SetCondition",
    "argument": "{{$ --Condition:PageUrl --Operator:NotMatch --Expected:https://portal.example.com/dashboard}}"
}
```

**Python:**

```python
action_rule = {
    "pluginName": "SetCondition",
    "argument": "{{$ --Condition:PageUrl --Operator:NotMatch --Expected:https://portal.example.com/dashboard}}"
}
```

## Scope

* Any
