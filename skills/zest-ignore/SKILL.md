---
name: zest-ignore
description: Stops Zest tracking the current folder in every agent on this computer, and deletes the sessions it already has from it within about an hour, for good. Use only when the user runs /zest-ignore.
---

Run this shell command once, from the current folder, and wait for it to finish:

```sh
zest-antigravity command ignore
```

Then show the user its output exactly as printed, and stop. Do not run any other command, change any file, or try to fix what it reports.
