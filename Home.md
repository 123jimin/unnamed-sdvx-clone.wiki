Things to do (or maybe not)

## Improve Nautica downloading 
## Improve game judgement-related features
### Stat improvement
* Calculate "max abs offset" stat

### `gameplay` UI improvement
* Delta bar during play (like Osu)
* Hard mode display

`button_hit(idx, rating, delta)` exists, but it's currently unused by the default skin.
* Show the delta bar for overall judges (optional)
    * Show recent deltas
* Show the button overlay (optional)
    * Color-code the deltas from 0 to near (customizable)

### `result` UI improvement
* Graphs for deltas (like ITG)
    * Dot graph (time-delta)
    * Distribution graph (delta-frequency)
* Hard mode display
* Timing window display
* Practice mode-related informations

### Hard mode
* Custom window settings for perfects and nears
    * Windows for hold notes also adjusted accordingly
    * Windows for error is _not_ adjusted
    * How about lasers? (Current thought: laser-related timings are not modified.)
    * There are two preset window values: "normal" and "hard"
        * If both windows are narrower than "hard", then the score's thought to be played on "the hard mode".
        * If any of the window is wider than "normal", then the score is not stored. (No cheating)
    * Timing windows stored on the database and on the replays

## Improve how input commands work
* A command should be tied to a combination of buttons (controller or keyboard)
