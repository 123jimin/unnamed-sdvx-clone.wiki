Things to do (or maybe not)

## TODO list
* Option for filtering highscores during gameplay / result
    * Display all
    * At least as strict as current timing window
* Audio playback speed improvement
    * Enable supporting >1.0 speed
    * Fix offset problem on low speed
    * Make SFXs respect playback speed
    * Maintain constant pitch for different speed
* gameplay UI improvement
    * Currently there's no promising design...
    * Delta bar overlay
    * Delta per button overlay
* Nautica downloading improvement
* Cleaning up default skin code

### Bugfixes
A collection of small bugfixes for the next PR

Things can be merged to `master`:
- [X] Crash on offset computation: commit be7f070
- [X] Fix wrong unzipping for certain Nautica downloads (issue #444)

Things can be merged to `develop`:
- [X] Fix wrong window positions on application boot (monitor does not exist, window position out of visible range, etc...)
    - [X] Add "fix window positions on startup" which is enabled by default
- [X] Add fullscreen toggle to settings
- [ ] Fix setting can't be done after unplugging a controller (issue #439)
    - Storing device by its id would be done in another PR
- [X] Increase the bottom margin


Several small improvements for practice mode (to `develop`):
- [ ] Change the default setting of 'loop on success' to on 
- [ ] Add an option to increase scroll speed for lower playback speed (issue #440)

### Scroll speed support
- Improve performance by caching visual offsets on `Beatmap` or `BeatmapPlayback`
- Compute and store "earliest appearance time", and use it to return re-appearing objects in `GetObjectsInViewRange` and `GetBarPositionsInViewRange`
- Test long notes / lasers involving negative scroll speeds
- Tie bg with scroll speedc
- Do performance analysis on low speed / many notes / many scroll speed changes
- Test cmod
- Confirm the naming `scroll_speed` and its usage

### "NotUSC"
- Add clipping support
    - Confirm the naming `clip_near` and `clip_far`
    - Either by # of ticks or % between the judge line and the default track end
    - Always by track pos (not note time), handled by renderer
- Support multiple effect timelines
    - Most effects: additive
    - Scroll speed: multiplicative
    - Clipping: prefer aux


### Settings improvement
- Store controller device ID (`SDL_JoystickGetDeviceGUID`) instead of index
    - Note: "gamepad" is a specific kind of "joystick" in SDL
- Profile creation / rename / reset / deletion on profiles tab
- Input preset for keyboard / controller

### UI improvement
* Refactor default skin's Lua codes
    * Extract common functions to another lua file (using `dofile` or something similar)
* Better UI navigation
    * Title: Navigation using arrow key
    * Do something with "hidden" keys (F12 for opening the folder of a chart, tilde for practice mode, ...)
    * Enable using mouse to navigate
    * Do something with currently-awkward practice mode setup
* Better manual chart offset adjustment
    * Enable for skins to set chart offsets in the result page (create a Lua API)
    * Devise a way for users to set chart offsets in the result page (implement it in the default skin using above API)

### `gameplay` UI improvement
`button_hit(idx, rating, delta)` exists, but it's currently unused by the default skin.

- [ ] Delta bar during play
- [ ] Show the optional button overlay

### Improve in-game timekeeping
Check whether there's an inconsistency between timestamp from SDL and timestamp from AudioPlayback.

### Improve Nautica downloading
* Implement search functionality
* Handle interrupted downloads
* Implement 'download all in this page' (if puddi doesn't hate it)
* ESC closes level selection / etc overlay instead of exiting the download page

### Low-priority
* Improve how input commands work
    * A command should be tied to a combination of buttons (controller or keyboard)
* Implement dual-mice on Linux
