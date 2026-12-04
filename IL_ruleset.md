# IL ruleset

### Timer start

Timer starts on the frame of first registered movement.

![](https://speedrun.com/static/blob/3nv02vde.jpg)

> *One frame before timer start: pistol is raising and Doomguy still can't move*

---

![](https://speedrun.com/static/blob/dz44jqmz.jpg)

> *__Timer starts here:__ Doomguy moved by an inch, it's very minute, but it's there - therefore first possible movement*

---

### Timer end

Timer ends on a first frame of a switch press or teleport entry.

![](https://speedrun.com/static/blob/wzx9r37z.jpg)
> *One frame before timer end: switch is still inactive*

---

![](https://speedrun.com/static/blob/rz264joe.jpg)
> *__Timer ends here__: Switch was just activated (final time: 10.983s - see example below)*

---

### Run & emulation rules

- __Capture Settings:__ Recordings must use a __Constant Frame Rate__ with zero dropped or skipped frames during capture. Use either 30 or 60 FPS.
- __Individual Level (IL) Requirements:__
  - Runs must be __Pistol Start__ only.
  - Recordings must include the level selection prior to the run through main menu.
  - Emulation must run at 100% native speed.
  - No Out of Bounds/Wall skips.
  - No cheats, RTA Only.
- IL runs taken from full game runs are accepted, as long as they comply with all rules
- Using a save state is only allowed for main menu resets so you don't have to reboot the entire emulator, loading a save state during gameplay is strictly prohibited.
- *Tip: OBS is recommended for recording, as it allows you to easily set exact integer FPS values in the video settings.*

### Final time calculation

You can use the timeline in DaVinci Resolve to calculate the final time. Timeline framerate __MUST__ be in sync with recorded video framerate. Final time is always rounded into __3 decimal places__. You can either calculate time using total frames in your run like this:

- __(endFrame - startFrame) / FPS__
- __Example__: __1189 / 60 = 19.817s&#xA0;__

### If unsure of your final time, submit your run. Moderators will retime it if necessary.
