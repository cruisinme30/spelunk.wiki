The VS Code side: commands, settings, editors, and supervising the daemon. Lives in [`extension/src`](https://github.com/cruisinme30/spelunk/blob/main/extension/src).

| File | Owns |
| --- | --- |
| [`extension.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/extension.ts) | Commands, context keys, settings, the status bar, opening editors, and the open editor tabs `is:open` matches |
| [`daemon.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/daemon.ts) | Spawns the daemon: handshake, crash restarts (up to 3 a minute), restarting one that stops answering while requests wait, graceful stop |
| [`jsonRpc.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/jsonRpc.ts) | The JSON-RPC client: Content-Length framing that finds the next frame again after stray output or a miscounted body, and writes that wait while the daemon isn't reading, a newer settings, watches or roots notification replacing an older one still waiting |
| [`controller.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/controller.ts) | Turns panel messages into daemon calls. No `vscode` import, so it's tested against the real daemon in plain Node |
| [`watches.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/watches.ts) | What query watches found since each query last ran, saved in the workspace's state, and the pop-up's text |
| [`replaceEdits.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/replaceEdits.ts) | The one write path: reads a replace's files 16 at a time and keeps those whose lines still read as indexed, editing a file the plan lists twice once; `extension.ts` applies the edits as one `WorkspaceEdit` |
| [`webviewMessages.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/webviewMessages.ts) | Defines what webviews may post and validates each message; the webview isn't trusted |
| [`panel.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/panel.ts), [`helpPanel.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/helpPanel.ts), [`welcomePanel.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/welcomePanel.ts) | Host the search panel, help page and welcome page, each opened by [`webviewPanel.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/webviewPanel.ts) on [`webviewPage.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/webviewPage.ts) |
| [`commitDocuments.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/commitDocuments.ts), [`commitText.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/commitText.ts) | Show commits as read-only diffs |
| [`revisionDocuments.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/revisionDocuments.ts), [`revisionPath.ts`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/revisionPath.ts) | Show a file as it was at a revision (an `at:` result), read-only, and name its diff against the file now |
| [`e2e/`](https://github.com/cruisinme30/spelunk/blob/main/extension/src/e2e) | End-to-end tests run in a real VS Code by `scripts/e2e.mjs` |

Logs go to the **Spelunk** output channel.
