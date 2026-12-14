# IL ruleset

### Timer start

Timing begins on the first frame of registered player movement.

![](https://speedrun.com/static/blob/3nv02vde.jpg)

> *One frame before timer start: the pistol is still raising and the player has not moved.*

---

![](https://speedrun.com/static/blob/dz44jqmz.jpg)

> *__Timer starts here:__ The first visible player movement occurs, however slight.*

---

### Timer end

Timing ends on the first frame of exit switch activation or exit teleport entry.

![](https://speedrun.com/static/blob/wzx9r37z.jpg)

> *One frame before timer end: the switch remains inactive.*

---

![](https://speedrun.com/static/blob/rz264joe.jpg)

> *__Timer ends here:__ The exit switch is activated.*

---

### Run & emulation rules

- __Recording:__ Footage must be continuous, recorded at a constant 30 or 60 FPS, with no dropped or skipped capture frames.
- __Individual Level (IL) Requirements:__
  - Pistol starts only.
  - Recordings must show level selection through the main menu.
  - ILs extracted from full-game runs are prohibited under this ruleset and fall under the Stocked Entry category.
  - Emulation must run at 100% native speed.
  - Out-of-bounds movement and wall skips are prohibited.
  - Cheats and tool-assisted gameplay are prohibited. RTA only.
  - __Pausing is prohibited.__ Any in-game or emulator-level pause or manual suspension between level entry and the timing endpoint invalidates the run, regardless of duration or intent.
- Save states may only be used to return to the main menu. Loading save states during gameplay is prohibited.
- *OBS is recommended for recording at a constant frame rate.*

### Final time calculation

The timing timeline must match the recording's frame rate. Calculate the final time using:

- __(endFrame - startFrame) / FPS__
- __Example:__ 1189 / 60 = 19.817s

Final times must be rounded to three decimal places.

### Verification

All submitted runs are manually retimed by moderators. Autosplitter results are not authoritative. If unsure of your final time, submit the run for verification.
