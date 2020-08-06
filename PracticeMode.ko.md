## 연습모드란?
연습모드는 USC에서 채보의 일부분을 반복해서 플레이 할 수 있게 해 주는 모드입니다.
연습모드는 다음과 같은 상황에서 매우 유용합니다.

* 특정 클리어 마크 (클리어, 얼체, 퍼얼체)나 점수(S, AAA+, AAA, ...)를 얻을 때까지 박기
* 채보의 일부분을 반복해서 연습하기
* 채보의 일부분을 낮은 속도로 연습

### 연습모드에 들어가기 전에
![](https://i.imgur.com/dKpXdoK.png)
* 설정화면에서 Back 버튼에 해당하는 키를 설정 해 주세요.
* 기타 스킨을 사용하고 있다면, 기본 스킨의 `scripts/gamesettingsdialog.lua`를 사용할 것을 강력히 권장합니다.

## 연습모드로 들어가는 방법
곡 선택 화면에서, 연습하고 싶은 채보를 선택한 다음, 다음 두 가지 중 한 방법으로 들어갈 수 있습니다.

**첫 번째 방법:**
1. 물결키(\~)를 누릅니다. 이 키는 보통 숫자키 1의 왼쪽, ESC키의 아래쪽에 있습니다.

**두 번째 방법:**
1. 두 FX 버튼을 동시에 눌러, 게임플레이 설정 창을 띄웁니다.
2. FX 버튼을 이용해 "Game" 탭을 엽니다.
3. 왼쪽 노브 (또는 위/아래 방향키)를 이용해 "Practice" 버튼으로 커서를 이동합니다.
    * 스킨에 따라, 버튼 대신 체크박스 혹은 다른 입력 요소로 표시될 수 있습니다.
4. START 버튼을 누릅니다.

이렇게 하면, 연습모드와 관련된 각종 옵션을 설정할 수 있는 연습모드 설정 화면으로 이동하게 됩니다.

## 연습모드 설정 메뉴 조작법
![](https://i.imgur.com/6Rkoqzk.png)

연습모드 설정 창을 조작하는 방법은 게임플레이 설정 창을 조작하는 방법과 동일합니다.
* 두 FX 버튼을 동시에 누르거나, Back 버튼을 눌러 창을 열고 닫습니다.
* FX 버튼을 이용해 여러 탭을 오고 갈 수 있습니다.
* 왼쪽 노브 (또는 위/아래 방향키)를 이용해 각 옵션을 오갈 수 있습니다.
* 오른쪽 노브 (또는 좌/우 방향키)를 이용해 숫자값 옵션을 조절할 수 있습니다.
* START 버튼을 눌러 버튼이나 체크박스를 조작할 수 있습니다.

설정 창이 닫혀 있을 때, 채보는 오토플레이 상태로 재생됩니다.
* 일시정지하려면 FX 버튼 한 개를 누르면 됩니다.
* 노브를 사용하여 채보를 스크롤할 수 있습니다. (오른쪽 노브를 사용하면 더 빠르게 스크롤 할 수 있습니다.)

간단하게 연습 모드를 설정하는 방법은 다음과 같습니다.
1. 창을 닫습니다.
2. 시작하고 싶은 지점으로 스크롤합니다.
3. 창을 열고, "Set the start point ... to here" 버튼을 누릅니다.
4. 창을 다시 닫습니다.
5. 연습을 끝내고 싶은 지점으로 스크롤합니다.
6. 창을 열고 "Set the end point ... to here" 버튼을 누릅니다.
7. "Loop on success" 체크박스를 체크합니다.
8. "Start practice" 버튼을 눌러 연습을 시작합니다.

## 기본 설정
![](https://i.imgur.com/tTjODaV.png)

* Set the start point ... to here
    * The start point is where the chart will be started upon starting the practice.
    * By triggering the button, the start point will be set to the moment which you're currently viewing.
* Set the end point ... to here
    * The end point is where the practice will be finished.
    * Similarly for the start point, triggering this button will set the end point.
    * If the end point is before the start point, the chart will be played until the end of the chart is reached.
* Loop on success
    * If this option is set, then upon reaching the end point, the chart will be restarted from the start point.
* Loop on fail
    * If this option is set, then upon failing, the chart will be restarted from the start point.
* Enable navigation inputs for the setup
    * If this option is _not_ set, then FX buttons and knobs will be disabled when the dialog is closed.
    * This is useful for practicing while the chart is being autoplayed.
    * Use the Back button to reopen the dialog.
* Playback speed
    * Adjust the playback speed of the song.
    * There are several known bugs related to this setting.
        * Higher than 100% is currently not supported due to a critical bug.
        * Some FX effects will be unaffected.
        * For lower speeds the offset will be messed up.
* Start practice
    * Trigger this button to start the practice.
* Exit
    * Trigger this button to exit the practice mode.

The score will be saved if the following conditions are met:
* The playback speed is x1.0
* The whole chart is being played
    * The start point is 0
    * The end point is located at or before the start point

## 고급 설정
There are four tabs for advanced options.
* **Looping**: for setting the start/end points
* **LoopControl**: for controlling how the looping is done
* **Mission**: for setting missions, where failing it will fail the practice
* **Settings**: for setting other options related to gameplay

### Examples on using advanced options
* Grind a chart until PUC
    * Disable "loop on success" and enable "loop on fail".
    * Clear both the start point and the end point".
    * Set the mission to "Grade" and set the relevant value to "PUC".
* Practice a part, starting from 50% playback speed and increasing it by 10%p upon UCing two times in a row
    * Enable both "loop on success" and "loop on fail".
    * Set the playback speed to "50%".
    * Set the start point and the end point the the position where you want them to be.
    * Enable "Increase speed on success", set the increment to "10%p", and set the streak to "2".
    * Set the mission to "Miss" and set the relevant value to "0".

### Looping
![](https://i.imgur.com/ct2Lq6v.png)

You can fine-control the loop points, by specifying the measure number or the timestamp in milliseconds.

### LoopControl
![](https://i.imgur.com/Gv1sib7.png)

You can control what happens when a play is restarted due to looping.

* Increase speed on success
    * If the last play was not failed, increase the playback speed by given amount.
    * You can specify the increment in %p, and the required amount of streaks.
* Decrease speed on fail
    * On fail, decrease the playback speed by given amount.
    * You can also specify the minimum speed for this feature.
* Set maximum amount of rewinding on fail
    * On fail, instead of going back all the way to the start point, go back maximal amount of measures specified.

### Mission
![](https://i.imgur.com/NkQgKfh.png)

You can specify a fail condition, where satisfying it will immediately result in a fail.

Hence, the mission will be avoiding the fail condition.

* None
* Score (Score less than)
    * If the max possible score is less than the specified value, then the play will fail.
* Grade (Grade less taan)
    * If the max possible grade is less than the specified value, then the play will fail.
* Miss (Miss more than)
    * If the # of misses is above the specified value, then the play will fail.
* MissAndNear (Miss+Near more than)
    * If the # of misses and nears is above the specified value, then the play will fail.
* Gauge (Gauge less than)
    * If the gauge is less than the specified value, then the play will fail.
    * Note that this option is only useful when the hard gauge is being used.

### Settings
![](https://i.imgur.com/bxPN5XS.png)

* Global offset, chart offset
* Temporary offset
    * You can specify additional offset, which will not be stored.
    * This is intended as a workaround for the offset problem related to setting a low playback speed.
* Lead-in time for practices
    * You can specify the wait time until the chart appears.
* Revert to the setup after the result is shown
    * Instead of going back to the song selection scene, revert to the practice setup again.
