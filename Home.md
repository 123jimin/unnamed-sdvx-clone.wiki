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
* Automatic song offset computation
* gameplay UI improvement
    * Currently there's no promising design...
    * Delta bar overlay
    * Delta per button overlay
* Nautica downloading improvement
* Cleaning up default skin code

### Low-priority
* Improve how input commands work
* Explicit hard-mode
    * Display whether the play is "hard-mode" on gameplay / result w/ an icon
* Implement dual-mice on Linux

## Improve game judgement-related features
### Hard mode
- [ ] Score separation
    - [ ] Show hard-mode scores on suitable condition.
        - Implicit: when the timing window satisfies the hard-mode condition.
        - Explicit: when the user toggles between normal/hard mode.
    - [ ] For hard modes, only the hard mode replays will be displayed.
- [ ] UI displays
    - [ ] Display whether the play is hard-mode on `gameplay`
    - [ ] Display whether the play is hard-mode on `result`

### General UI improvement
* Refactor default skin's Lua codes
    * Extract common functions to another lua file (using `dofile` or something similar)
* Better UI navigation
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

## Improve Nautica downloading

## Improve how input commands work
* A command should be tied to a combination of buttons (controller or keyboard)
