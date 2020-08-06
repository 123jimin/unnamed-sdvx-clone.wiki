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
    * 버튼을 누르면 현재 보고 있는 지점이 시작 지점으로 설정됩니다.
* Set the end point ... to here
    * 버튼을 누르면 현재 보고 있는 지점이 끝 지점으로 설정됩니다.
    * 끝 지점이 시작 지점의 이전이라면, 채보가 끝날 때 까지 연습이 진행됩니다.
* Loop on success
    * 이 옵션이 설정되어 있다면, 끝 지점에 도달했을 때 시작 지점부터 재시작합니다.
* Loop on fail
    * 이 옵션이 설정되어 있다면, 폭사했을 때 시작 지점부터 재시작합니다.
* Enable navigation inputs for the setup
    * 이 옵션이 설정되어 있지 _않다면_, 설정 화면에서 창이 닫혀 있을 때 FX키와 노브 등을 사용할 수 없게 됩니다.
    * 채보가 오토플레이 상태로 재생중일 때 연습하고 싶다면 유용합니다.
    * Back 버튼을 눌러 창을 다시 열 수 있습니다.
* Playback speed
    * 곡의 재생 속도를 조절합니다.
    * 이 옵션에는 알려진 버그가 좀 있습니다.
        * 100%보다 빠른 속도는 버그 때문에 막아놓았습니다.
        * 몇몇 FX 효과는 영향을 받지 않습니다.
        * 낮은 속도로 설정하였을 때, 오프셋이 맞지 않는 버그가 있습니다.
* Start practice
    * 이 버튼을 눌러 연습을 시작할 수 있습니다.
* Exit
    * 이 버튼을 눌러 연습 모드에서 나갈 수 있습니다.

다음 조건이 모두 맞으면 연습 모드에서도 점수가 저장됩니다.
* 재생 속도가 x1.0 (100%)로 설정되어 있음.
* 채보 전체를 플레이함.
    * 시작 지점이 0으로 설정되어 있음.
    * 끝 지점은 시작 지점과 동일하거나 이전임.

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
