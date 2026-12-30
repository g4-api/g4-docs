# Module 8: Linux and Mac

[⬅ Back to overview](README.md) · [⬅ Module 7](07-attach.md)

⏱️ **About 5 minutes**

The driver, the inspector and the simulator also run on Linux and macOS. Only the first start is different.

In this module, you will:

- Extract and start the driver.
- Start the inspector.
- Learn what is different from Windows.

---

## Step 1: Start the driver

Extract the file for your system and start the program.

```bash
mkdir -p ~/swing/driver
tar -xzf Swing.DriverServer.*-linux-x64.tar.gz -C ~/swing/driver
~/swing/driver/Swing.DriverServer
```

On a Mac, use the `osx-arm64` or `osx-x64` file. The files are not signed by Apple, so macOS blocks them after a
download. Allow the folder once before the first start:

```bash
xattr -dr com.apple.quarantine ~/swing/driver
```

> **📝 Note:** The driver needs a desktop, because Swing opens real windows. On a Linux server without one, start a
> virtual screen with `Xvfb` and a small window manager such as `openbox`.

---

## Step 2: Start the inspector

On a Mac, extract the file, allow it in the same way, and open **G4 Swing Inspector**.

On Linux, extract it and start the program:

```bash
mkdir -p ~/swing/inspector
tar -xzf Swing.DriverServer.Inspector.*-linux-x64.tar.gz -C ~/swing/inspector
~/swing/inspector/g4-swing-inspector
```

Some Linux systems, such as Ubuntu 24.04, stop it with a message about the **SUID sandbox helper**. The sandbox protects
your computer from the page inside the window. Give its helper the rights it needs, once:

```bash
sudo chown root ~/swing/inspector/chrome-sandbox
sudo chmod 4755 ~/swing/inspector/chrome-sandbox
```

---

## Step 3: Know the differences

| Topic | Windows | Linux and Mac |
| --- | --- | --- |
| Attach by window title | Works | Use `processId` or `mainClass` |
| List of applications | Programs with a Swing window | Every Java program |
| 32-bit Java | Works | Not supported |
| Frames on the desktop | Work | Linux needs X11. Under Wayland, use the screenshot in the inspector |
| System-wide shortcuts | Work | macOS can ask for a permission, and Wayland can ignore them |

Everything else in this path works the same way. Only the paths and the shell are different.

---

## ✔ Check your work

- [ ] `curl http://localhost:5557/status` answers with `"ready":true`.
- [ ] The inspector lists the simulator after you start it.

---

**Next up** 👉 [Module 9: Use it in a G4 flow](09-g4-flow.md)
