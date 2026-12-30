# Troubleshooting the Learning Path

[⬅ Back to overview](README.md)

Look for what you see. The reference for every error is in [Troubleshooting](../troubleshooting.md) of the driver.

## The driver says that .NET is missing

- **Symptom:** the driver ends at once with *You must install or update .NET*.
- **Cause:** the driver needs the .NET 10 runtime with ASP.NET Core.
- **Fix:** install the **ASP.NET Core Runtime 10** from
  [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/10.0). See
  [Module 1](01-install-and-start.md).

## The port is in use

- **Symptom:** the driver ends with *address already in use*.
- **Cause:** another driver or program uses port 5557.
- **Fix:** start it with another port, such as `--port 5600`, and change `$driver` in
  [Module 2](02-open-the-simulator.md).

## The session is not created

- **Symptom:** the request ends with `session not created` and `applicationNotStarted`.
- **Cause:** the path of the jar is wrong, or Java is not on the search path.
- **Fix:** run the same jar by hand with `java -jar`. If that fails, set `javaPath`. See
  [Module 2](02-open-the-simulator.md).

## PowerShell shows only the status code

- **Symptom:** a command prints *The remote server returned an error: (404)* and no reason.
- **Cause:** Windows PowerShell hides the answer of a failed request.
- **Fix:** run `$_.ErrorDetails.Message` in a `catch` block, or try the locator in the inspector, which shows the
  reason. See [Module 6](06-use-the-inspector.md).

## A locator finds nothing

- **Symptom:** `no such element`.
- **Cause:** the text is different from what you expect, or the control appears later.
- **Fix:** copy a locator from the inspector. If the message ends with `Reason:`, the locator itself has a mistake. See
  [Module 3](03-find-controls.md).

## The inspector lists no application

- **Symptom:** *No Swing application is running on this computer.*
- **Cause:** the application is closed, is no Swing application, or runs as another user or as administrator.
- **Fix:** start the inspector as the same user, and press the round arrow. See
  [Module 6](06-use-the-inspector.md).

## The inspector does not start on Linux

- **Symptom:** a message about the *SUID sandbox helper*.
- **Cause:** the system does not allow the sandbox without extra rights.
- **Fix:** run the two commands of [Module 8](08-linux-and-mac.md).

## A Mac says that the program is damaged

- **Symptom:** *is damaged and can't be opened*, or *Apple could not verify*.
- **Cause:** the files are not signed by Apple.
- **Fix:** run the `xattr` command of [Module 8](08-linux-and-mac.md) on the extracted folder.
