Things to do (or maybe not)

## Improve game judgement-related features
### Customizable timing window
- [X] Custom window settings for perfects, nears, and holds
    * Do not implement adjustements for error window.
- [X] There are two preset window values: "normal" (46/92/138 ms) and "hard" (23/46/138 ms)
    - [X] If any of the window is wider than "normal", then the score is not stored. (No cheating)
    - [X] Timing windows stored on replays
    - [X] Timing windows stored on the database
- [X] UI displays
    - [X] Pass timing window-related information to `gameplay`
    - [X] Display "Expand Judge" on `gameplay`, when the timing window is too large.
    - [X] Pass timing window-related information to `result`
    - [X] Display "Expand Judge" on `result`, when the timing window is too large.
- [X] Gameplay options
    - "Crit", "Near", "Hold", "Set to NORMAL", "Set to HARD"
    - Where to put these options?
        1. Put these in the 'Offsets' tab, and change the name of the tab into 'Timing'.
        2. Create a new tab named 'HitWindow'.
  
### Hard mode
- [ ] Score separation
    - [ ] Show hard-mode scores on suitable condition.
        - Implicit: when the timing window satisfies the hard-mode condition.
        - Explicit: when the user toggles between normal/hard mode.
    - [ ] For hard modes, only the hard mode replays will be displayed.
- [ ] UI displays
    - [ ] Display whether the play is hard-mode on `gameplay`
    - [ ] Display whether the play is hard-mode on `result`

### `gameplay` UI improvenet
`button_hit(idx, rating, delta)` exists, but it's currently unused by the default skin.

- [ ] Delta bar during play
- [ ] Show the optional button overlay

### `result` UI improvement
- [ ] Calculate and display "max abs offset" stat on `result`
- [ ] Display the dot graph (time-delta) on `result`
- [ ] Display the distribution graph (delta-frequency) on `result`

Informations to be displayed (***bold italic***: currently not available):
* Chart title
* Chart composer
* ***Chart effector***
* ***Jacket artist***
* Chart difficulty
* Chart level
* Gauge Type
* Gauge Graph
* Score
* ***Badge***
* End Gauge
* Crits
* Nears
    * Earlies
    * Lates
* Errors
* Max Combo
* Median Delta
* Mean Delta
* ***Max Delta***
* ***Median Abs. Delta***
* ***Mean Abs. Delta***
* ***Delta Dot Graph***
* ***Delta Distribution Graph***
* ***Practice Mission***
* ***Practice Retry Count***
* ***Playback Speed***
* Other Scores
    * Rank
    * Score
    * Date
    * ***Badge***
    * ***End Gauge***

### Other
- [ ] Display practice mode-related informations on `result`
    - [ ] Mission
    - [ ] Retry count

## Improve Nautica downloading
## Automatic song offset detection
- [ ] Create an option "automatically adjust song offset before first play".

This would be a nice exercise of dealing audio data in USC.
## Improve how input commands work
* A command should be tied to a combination of buttons (controller or keyboard)
