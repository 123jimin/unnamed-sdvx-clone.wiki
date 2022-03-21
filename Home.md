Things to do (or maybe not)

## TODO list
### Practice setup improvement
Basically, rebrand it as a 'chart viewer' which can be used in conjunction with the k-shoot mania editor.
* Remove assumption that `mapTime >= 0` (a big bug)
* Enable refreshing chart / lua script
* Enable changing gameplay settings such as RAN&MIR
* Adjust/preview zoom parameters on-the-fly
* Mouse-friendly UI
* Presets for chart range

### Playback speed improvement
* Enable >1.0 speed
* Make SFXs respect playback speed
* Add an option to adjust scroll speed for different playback speeds (issue #440)

### Scroll speed improvement
* Compute and store "earliest appearance time" to properly support negative scroll speeds for `GetObjectsInViewRange` and `GetBarPositionsInViewRange`
* Decide what to do with long notes / lasers on negative playback speed

### "NotUSC" support
For `background` / `foreground` lua scripts:
* Make current scoring info (combos, # of crits/nears/errors, ...) available 
* Make chart data / RANMIR info (which lane goes to which button) available
* Add `LoadSample` function to load chart-specific sound samples
* Add a version of `gfx.ImageRect` which can draw partial image
    * Reference: `CanvasRenderingContext2D.drawImage` on HTML5
    * Using `gfx.IntersectScissor` is super annoying.
* Add support for rendering videos
    * Which format to use? - by Drewol
    * How to make an API that's easy to use and performant?
* Add support for rendering GIFs / drawing individual frame

### Settings improvement
* Input preset for keyboard / controller
* Profile management (create/rename/reset/delete profiles)
* More sophisticated offset calibration
    * Show delta bar instead of just listing delta values
    * Implement audio calibration mode (blindfolded play), video calibration mode (muted play), and sync mode (sync audio and video)
    * Statistics-based offset calibration
    * Better calibration music
    * Implement calibration using microphone (experimental)

### I18N support
See PR #455

### Nautica integration improvement
* Implement search functionality
* Handle interrupted downloads
* Implement 'download all in this page' (if puddi doesn't hate it)
* ESC closes level selection / etc overlay instead of exiting the download page

### KSH support
Following is a list of suggestions _for the KSH spec_.
* Add `scroll_speed` and `center_split` to KSH
* Add bezier curve defs for lasers and zoom variables (something like `bezier-a_laser-l=0.5`)

### UI improvement
* Improve delta display for the default skin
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

### Misc improvements/suggestions
* Make CMOD non-storable (like autoplay)
* Improve how input commands work (note: conflict with PR #543)
    * A command should be tied to a combination of buttons (controller or keyboard)
* Implement dual-mice on Linux
* Better offset computation
    * Use FFT for convolution
    * Store info on whether the offset is manually adjusted
* Investigate annoying OpenGL error log

