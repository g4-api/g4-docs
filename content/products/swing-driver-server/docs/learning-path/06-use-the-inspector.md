# Module 6: Use the Inspector

[⬅ Back to overview](README.md) · [⬅ Module 5](05-tables-menus-dialogs.md)

⏱️ **About 10 minutes**

Until now you knew the names of the controls. For your own application you have to find them out. The **inspector**
shows you every control, suggests locators and lets you try actions.

In this module, you will:

- Start the inspector and choose an application.
- Select a control and copy a locator.
- Try a locator of your own.
- Run an action.

---

## Step 1: Start the inspector

1. Download `Swing.DriverServer.Inspector.<version>` for your system from the
   [releases page](https://github.com/g4-api/swing-driver-server/releases) and extract it.
2. Start **G4 Swing Inspector**. It brings its own driver, so it needs nothing else.
3. Choose the simulator at **Application**. The button with the round arrow reads the list again.

   ![The inspector with the running applications](images/06-applications.png)

4. Press **Inspect**. The tree and a screenshot appear.

---

## Step 2: Select a control and copy a locator

1. Move the mouse over the simulator. The control under the mouse gets a blue frame.
2. Stop at the field **Order** and press **Shift+F5**. The selection now stays.
3. Open the **Locators** tab. The driver has already searched for each suggestion.

   ![Suggested locators, each with the number of matches](images/06-locators.png)

4. Press the copy button next to one that says **Unique**.

> **💡 Tip:** You can also click a control in the screenshot or in the tree. That selects it and pauses for you.

---

## Step 3: Try a locator of your own

1. In the **Locators** tab, scroll to **Test a locator**.
2. Enter `//JButton` and press **Find**.

Every button gets an orange frame, and the text next to the buttons says how many there are.

---

## Step 4: Run an action

1. Select the field **Order** and open the **Actions** tab.
2. Enter a text at **Text** and press **Type text**.
3. Open the **Advanced** tab. It sends keys, chooses menu items and reads properties.

   ![The Advanced tab with keys, window commands and members](images/06-advanced.png)

> **⚠️ Important:** Actions change the real application. In your own application, a click on **Delete** deletes.

---

## ✔ Check your work

- [ ] The control under the mouse gets a frame.
- [ ] At least one locator of the field **Order** is **Unique**.
- [ ] Testing `//JButton` frames several buttons.

---

**Next up** 👉 [Module 7: Attach to a running application](07-attach.md)
