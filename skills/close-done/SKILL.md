---
name: close-done
description: Close this agent's Rider terminal tab when the work is finished, or the whole Rider window if no other agent tab is open in it. Trigger - "/close-done", "close the window in the end", "закрой окно в конце".
---

Closing ends this session, so it is the very last step of the turn.

1. Finish everything else the user asked for in this turn first (edits, builds, commits, pushes).
2. Write the complete final reply now, before closing, including any changed-files list: nothing written after the close will be seen.
3. As the last tool call, run `agent-hub close-done`. It closes only this terminal tab when other agent tabs are open in the same Rider window, otherwise the Rider window itself; the Unity editor stays open. Its result may never arrive, and that is fine.
4. If the command fails (for example "this session has no Rider terminal tab"), tell the user its error in one line and do not close anything another way.
