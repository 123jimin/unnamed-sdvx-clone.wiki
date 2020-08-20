Things to do (or maybe not)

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
* Jacket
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
