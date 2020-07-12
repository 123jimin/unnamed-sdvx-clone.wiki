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

`Game` may be refactored into following hierarchical structure, although it may take too much work to actually do it:
* `class BaseChartViewScene : public I...Tickable`: Contains logic for chart viewing.
  * `class ChartViewScene : public BaseChartViewScene`: Contains logic for chart viewer mode.
  * `class BaseGamePlayScene : public BaseChartViewScene`: The chart is being played real-time, and `gameplay.lua` is used for this scene.
    * `class AutoPlayScene : public BaseGameScene`: The chart is not played by a player.
    * `class GamePlayScene : public BaseGameScene`: The chart is played by a player.
      * `class SPGameScene : public BaseGameScene`: For singleplay
      * `class MPGameScene : public BaseGameScene`: For multiplay

After examining `Game.cpp`, I decided that implementing this was feasible, but the B/C would be still too high.
Let's just use existing `Game` class.