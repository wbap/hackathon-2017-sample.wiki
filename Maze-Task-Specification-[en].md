# Under Construction!
# Background
Tasks are designed to test the cognitive capabilities of a virtual mouse in certain terrains.  
The tasks are set up according to:
1. Cues for self-location
1. Complexity of the terrain
1. Gradual rise of difficulty in the same terrain

### Cues for self-location
Checkered walls and landmarks are placed as cues.

### Complexity of the terrain

A linear maze, a cross maze, and an arrow-head maze are used as terrains.  
In the cross maze, the start position is variable so that the mouse is not to follow the determined path.  
The arrow-head maze is designed so that it cannot be mapped with regular triangles, for the grid cells in the brain represent regular triangles.

### Gradual rise of difficulty in the same terrain

In the linear maze, task difficulty varies.  


### Reference
M Sato et al., eNeuro (2017)
http://www.eneuro.org/content/4/3/ENEURO.0369-16.2017

Video of a mouse VR experiment:
https://www.youtube.com/watch?v=uEM0a5utXGo

# Specification

## Common Spec.

* The mouse agent moves at 0.15 sec/step {1m/step or ±10 deg./step}.
* S is the start point for the episode.
* G is the goal point.
* The next episode begins if a certain condition is met.
* After Task 2, if a certain condition is met at R, reward can be obtained at R and G.
* Else a certain condition is met at R, reward cannot be obtained at G either.

## Linear Maze

### Form

* Maze length: 24m
  * S: 6, 4, 2, 4, 2, 4, 2 :G (m)
  * S: White, Green, White, Green, White, Green, White: G
* Maze width: 1m
* Wall color
  * Green wall: Green-black checkered wall (in 3 locations between S and G)
  * White wall: White-black checkered wall
* The landmarks (Mountain、Tower、Building) beyond the wall are the same as those in the video (Fig. Right).

TODO: Unity の画像を入れる

### Tasks and their aims

| No. | Tasks | Aims |
| --- | ----- | ------------ |
| 1 | Reward is unconditionally given at G. | To learn to get reward by reaching G |
| 2 | Reward is given when passing R and afterward at G. | To learn to get reward by reaching R besides G | 
| 3 | Reward is given at R having waiting for two seconds there and afterward at G.  Reward is not given if it does not wait at R (either at R nor G). | To learn to get reward after waiting for 2 seconds at R |
| 4 | R moves to another location. R moves to the green wall closest to G. Reward condition is the same as 3. | To learn to get reward after waiting for 2 seconds at R even if its location changes | 
| 5 | R moves to the green wall closest to S. Reward condition is the same as 4. | To learn to get reward after waiting for 2 seconds at R even if its location changes further |
| 6 | The location where an interim reward is given changes each time. | To generalize the tasks 4 and 5 |
| 7 | Geometrical figures  (○、△、□) are shown to the mouse agent at S. ○: Reward is given if it waits for 2 seconds at the green wall closest to G. △: Reward is given if it waits for 2 seconds at the green wall in the middle. □: Reward is given if it waits for 2 seconds at the green wall closest to S.| To learn the relation between the figures and locations; the condition for reward is the same. |
| 8.a-d | All wall parts become white-black checkered. | To learn the relation between the location (not the color) and reward |
| 8.a | If it waits for 2 seconds at a location that was a green wall in the middle, reward is given and afterwards at G (same as 4)  | - |
| 8.b | The location where reward is given changes as in 5.  | - |
| 8.c | The location where reward is given changes as in 6.  | - |
| 8.d | Geometrical figures are shown at S as in 7. | - |

## 十字迷路

### 形状

* 迷路の一辺（中央から奥の壁まで）の長さ：12m
* 迷路幅：1m
* 北東の方向に鉄塔
* 南西の方向に山

TODO: Unity の画像を入れる

### タスクと検証したいこと

| No. | タスク | 検証したいこと |
| --- | ----- | ------------ |
| 1 | S地点が壁奥にある。R地点が一箇所固定。S地点は3ヶ所あり、ランダムにスタート地点が決定する。 | 報酬の存在する位置を俯瞰的に把握することによって学習する（報酬の位置を相対的な位置関係で把握しない） | 
| 2 | S地点が十字の真ん中にある。報酬は壁の奥3ヶ所にある。壁奥にある報酬を全て（3つとも）取る。 | すでに一度通った場所には報酬が存在しないことを学習する。 |

TODO: タスク1 の Unity 画像を入れる

TODO: タスク2 の Unity 画像を入れる

## Arrow Head Maze

### Form

* Sがスタート地点である
* R地点で2秒待機すると報酬が与えられる。
* R地点で報酬条件を満たした後、G地点に行くとエピソードが終了する。
* ある任意のステップ数をこなしても条件を満たさない場合は、エピソードを打ち切り。
* 真ん中の道は、最初は壁があるため、行けない
* 下側ルートの方が短い
* 下側を二等辺三角形、中央の角度は120度

TODO: Unity 画像を入れる

### タスクと検証したいこと

| No. | タスク | 検証したいこと |
| --- | ----- | ------------ |
| 1 | 真ん中の道はなく、上周りか下回りでGへ行く。 | 1次元迷路と同じ条件で報酬を得て、最短距離（下周り）でG地点に到達することを学習する。 |
| 2 | 壁が出てきて、下周りでGに行けなくなる | 最短距離が妨害されても、1次元迷路と同じ条件で報酬を得て、別の経路（上周り）で、G地点に到達することを学習する。 |
| 3 | 真ん中の道ができる | 真ん中の道が最短距離でG地点に達成できるパスであることを認識し、1次元迷路と同じ条件で、（ゼロショットで）G地点に到達することができる。 |

TODO: タスク1 のUnity 画像を入れる

TODO: タスク2 のUnity 画像を入れる

TODO: タスク3 のUnity 画像を入れる