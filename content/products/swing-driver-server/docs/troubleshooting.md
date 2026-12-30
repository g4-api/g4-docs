# Troubleshooting

A failure is a WebDriver error. When the cause is known, `data.swingErrorKind` names it:

```json
{
    "value": {
        "error": "session not created",
        "message": "...",
        "stacktrace": "",
        "data": {
            "swingErrorKind": "ambiguousApplication"
        }
    }
}
```

## Error kinds

| `swingErrorKind` | Cause | Fix |
| --- | --- | --- |
| `agentNotConnected` | The application ended or did not answer before the start time was over | Start the application by hand to see its own error, or raise `startTimeout` |
| `ambiguousApplication` | Several applications match `attach` | Use `processId`, or a longer `windowTitle` |
| `applicationBusy` | The application did not finish the work in time | Wait until it is ready, or raise `SwingDriver:CommandTimeoutMilliseconds` |
| `applicationClosed` | The application ended during the session | Create a new session |
| `applicationNotStarted` | The program could not be started | Check `app`, `javaPath` and `workingDirectory` |
| `attachRefused` | Java refused to load the agent | Start the application through the driver instead |
| `attachRuntimeMissing` | No Java is available that can attach to an application of this bitness | Set `SwingAgent:AttachRuntime` or `SwingAgent:AttachRuntimeX86` |
| `installationIncomplete` | The jars of the agent are missing | Unpack the release again, or set `SwingAgent:AgentDirectory` |
| `noMatchingApplication` | No open application matches `attach` | Compare with `GET /swing/applications` |
| `noWindow` | The application opened no window in time | Raise `startTimeout` |

## WebDriver errors

| Error | Status | Meaning |
| --- | --- | --- |
| `element not interactable` | 400 | The control does not accept this action, for example because it is disabled |
| `invalid argument` | 400 | A value of the request is missing or wrong |
| `invalid selector` | 400 | The CSS selector is not supported |
| `invalid session id` | 404 | The session does not exist or has ended |
| `no such element` | 404 | No control matches the locator. For a mistake in an XPath, the message ends with `Reason:` and the cause |
| `no such window` | 404 | The window is closed |
| `stale element reference` | 404 | The control is no longer in the application. Find it again |
| `session not created` | 500 | The application was not started or attached to |
| `timeout` | 500 | The work took too long |
| `unsupported operation` | 500 | The driver does not offer this for the control |
| `unknown error` | 500 | Any other failure. The log of the driver has the details |

## Common situations

1. **Java prints a warning when a session attaches.** Java 21 and newer do that for every agent. Starting the
   application through the driver avoids it.
2. **A control has no items.** The application draws it itself, so the driver sees one control. JavaFX panels inside a
   Swing window are such controls.
3. **A field does not store its text.** Some fields do that only when they lose the focus. Click another field after
   typing. [Work in the background](controls.md#work-in-the-background) explains it.
4. **A context menu closes too early.** Use the `contextmenu` route, which opens it and selects in one request.
