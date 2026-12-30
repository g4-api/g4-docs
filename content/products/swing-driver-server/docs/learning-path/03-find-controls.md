# Module 3: Find Controls

[⬅ Back to overview](README.md) · [⬅ Module 2](02-open-the-simulator.md)

⏱️ **About 10 minutes**

Before you can click a control, you tell the driver which one you mean. The most flexible way is **XPath**, a small
language that describes a place in a tree. The windows, panels and buttons of an application form such a tree.

In this module, you will:

- Look at the tree of the application.
- Find a field by its name and a button by its text.
- Use a function of XPath 3.1.

---

## Step 1: Look at the tree

Ask for the page source. It is the whole application as text.

```powershell
Invoke-Driver Get "/session/$session/source"
```

Every control is an element, and its type is the name of the Java class. This is a shortened part of it:

```xml
<JTextField id="/JFrame[0]/..." name="order" text="1001" label="Order" editable="true" />
<JButton id="/JFrame[0]/..." text="Save" />
```

---

## Step 2: Find by name and by text

Developers can give a control a **name**. It does not change with the language of the application, so it is the best
choice.

```powershell
$order = Find-Control "//JTextField[@name='order']"
$order
```

A button often has no name, but it always has a text.

```powershell
$save = Find-Control "//JButton[@text='Save']"
$save
```

Each command prints a short reference, such as `c17`. You use it in the next module.

In the inspector, which you meet in Module 6, the same locator looks like this:

![The inspector frames the field that the locator found](images/03-find-locator.png)

---

## Step 3: Use more of XPath

The driver knows XPath 3.1, so a locator can also compare the start of a text or ignore upper and lower case.

```powershell
Find-Control "//JButton[starts-with(@text, 'Sa')]"
Find-Control "//JButton[lower-case(@text) = 'save']"
Find-Control "//JTextField[@label='Order']"
```

The last one finds a field by the label in front of it. [Locators](../locators.md) has all the rules.

> **💡 Tip:** Names such as `frame0` are made up by Java and can change from run to run. Do not use them.

---

## ✔ Check your work

- [ ] The page source contains `JTextField`.
- [ ] `$order` and `$save` hold a reference.
- [ ] All three locators of step 3 find something.

---

**Next up** 👉 [Module 4: Click, type and read](04-click-type-read.md)
