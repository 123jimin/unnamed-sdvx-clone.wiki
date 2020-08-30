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

### `gameplay` UI improvement
`button_hit(idx, rating, delta)` exists, but it's currently unused by the default skin.

- [ ] Delta bar during play
- [ ] Show the optional button overlay

### Improve in-game timekeeping
Check whether there's an inconsistency between timestamp from SDL and timestamp from AudioPlayback.

### Other
- [ ] Display practice mode-related informations on `result`
    - [ ] Mission
    - [ ] Retry count

## Automatic song offset detection
This would be a nice exercise of dealing audio data in USC.
- [X] Implement automatic song offset detection.
- [ ] Add a button under 'song offset'

## Improve Nautica downloading

## Improve how input commands work
* A command should be tied to a combination of buttons (controller or keyboard)
