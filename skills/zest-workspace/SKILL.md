---
name: zest-workspace
description: Shows or switches the Zest workspace. Use only when the user runs /zest-workspace.
---

Run this shell command once, from the current folder, and wait for it to finish:

```sh
zest-antigravity command workspace
```

If the user wrote anything after /zest-workspace (a workspace name or number), add it after `workspace`, quoted.
Then show the user its output exactly as printed, and stop. Do not run any other command, change any file, or try to fix what it reports.
