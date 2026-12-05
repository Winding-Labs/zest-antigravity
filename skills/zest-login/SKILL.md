---
name: zest-login
description: Signs this computer in to Zest so Antigravity sessions reach the Zest workspace. Use only when the user runs /zest-login.
---

Run this shell command once, from the current folder, and wait for it to finish:

```sh
zest-antigravity command login
```

The first run downloads the plugin's runtime (about 30 MB) and may open a browser to approve the sign-in: it can take a few minutes, so keep waiting until it exits. If it prints a link and a code, show them to the user right away.
Then show the user its output exactly as printed, and stop. Do not run any other command, change any file, or try to fix what it reports.
