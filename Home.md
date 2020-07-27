Things to do (or maybe not)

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

Things to store on the DB:
```sql
CREATE TABLE PracticeSetups (
  chart_id INTEGER,
  setup_title TEXT,
  loop_success INTEGER,
  loop_fail INTEGER,
  range_begin INTEGER,
  range_end INTEGER,
  fail_cond_type INTEGER,
  fail_cond_value INTEGER,
  playback_speed_pct INTEGER,
  inc_speed_on_success INTEGER,
  inc_speed_pct INTEGER,
  inc_streak INTEGER,
  dec_speed_on_fail INTEGER,
  dec_speed_pct INTEGER,
  min_playback_speed_pct INTEGER,
  max_rewind INTEGER,
  max_rewind_measure INTEGER,
  FOREIGN KEY(chart_id) REFERENCES Charts(rowid)
)
```

## Improve rendering performance on CPU side
Branch: `improve-render-cpu-perf`
## Improve Nautica downloading 
## Improve game judgement-related features
* Introduce ITG-like timing result and OSU-like judgement bar
* Introduce 'hard-mode': all button judges' timing windows are halved
## Improve how input commands work
* A command should be tied to a combination of buttons (controller or keyboard)
