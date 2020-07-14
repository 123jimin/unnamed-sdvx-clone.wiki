Things to do (or maybe not)

## Improve rendering performance on CPU side
Branch: `improve-render-cpu-perf`
## Improve Nautica downloading 
## Improve game judgement-related features
* Introduce ITG-like timing result and OSU-like judgement bar
* Introduce 'hard-mode': all button judges' timing windows are halved
## Improve how input commands work
* A command should be tied to a combination of buttons (controller or keyboard)
## Implement practice mode
Branch: `practice-mode`

* From game selection scene, user may enter *chart viewer* mode.
* From the chart viewer mode, user may set *practice mode* options and enter the *practice mode*.

The chart viewer mode and the practice mode would be implemented using `Game`.

The settings for the practice mode would be:
* Toggle looping: disabled, always, on mission fail
* Auto-restart on mission fail: disabled, enabled
* Mission: One of the following
  * Gauge at lest __%
  * Score not less than __
  * Grade not less than __ (actually aliases for the score condition)
  * Miss count not more than __
  * Miss+near count not more than __
* Playback speed

Basic functionality is implemented.
* Enable some game configs (speed, song offset)
* Investigate how to fix global offset
* Clear the messed up code (the dialog class, `enum class GradeMark`)
* Create various gamesettings:
  * InitialLeadIn
  * PracticeRetryLeadIn
  * Practice mode hold duration
  * Practice mode settings (perhaps per song?)