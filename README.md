# Saltline（盐线）

单文件 WebGL 第一人称射击游戏。基于 Three.js r180，所有模型、纹理与音效均为程序化生成，无外部资源请求。

## 在线玩

| 版本 | 链接 |
| --- | --- |
| 新版 | https://aiinv.github.io/Saltline/ |


## 模型检视页（十个入口）

在新版地址后追加 `?show=<模块名>`，即可绕过游戏流程，直接进入对应模块的独立展示场景。例如：

```
https://aiinv.github.io/Saltline/?show=mats
https://aiinv.github.io/Saltline/?show=player&char=buddy&ppose=walk
```

入口如下：

| 入口 | 展示内容 | 常用附加参数 |
| :--- | :--- | :--- |
| `?show=player` | **人物全身视检**：士兵模型，正面／侧面／背面／低角度／俯视／行走／冲跑／下蹲／跳跃／瞄准／射击／第一人称低头姿态； | `&char=buddy\|player`<br>`&ppose=walk\|run\|...`<br>详见下方「人物视检参数」 |
| `?show=mats` | **材质库**：以球体、地面、立方体三种载体陈列程序化材质（金属、油漆、木材、混凝土、玻璃、网布等），含贴花预览 | `&only=paint_red,steel`<br>按材质名筛选，逗号分隔 |
| `?show=props` | **场景道具**：集装箱（20 尺／40 尺／高柜）、隔离墩、灯杆、发电机、垃圾箱、工具车，按尺寸自动排布 | `&names=container20,light_mast`<br>按道具名筛选 |
| `?show=enemies` | **敌人单位**：机械猎犬与机械飞鸥的静态、巡逻、战斗姿态 | `&eshow=gull\|hound`<br>另有 `fight\|dead\|both`，默认 `both` |
| `?show=weapon` | **武器检视**：盐线九式突击步枪的侧面／右侧／顶部／手部／枪口／瞄具／下挂分解视角，以及开火／换弹／空仓／瞄准／冲刺动作 | `&wpose=hip\|ads\|fire\|reload`<br>另有 `&wt=`、`&cam=`、`&fov=`、`&exposure=` |
| `?show=fx` | **特效演示**：爆炸、火花、烟尘、弹孔与命中反馈，可冻结逐帧观察 | `&fxshow=<类型>`、`&fxage=<秒>`、`&fxsize=<倍率>`<br>默认 `all` |
| `?show=render` | **渲染管线**：粗糙度／金属度渐变材质球与测试几何体，观察色调映射、阴影与后处理效果 | `&cam=`、`&fov=`、`&exposure=` |
| `?show=ground` | **地面系统**：沥青、混凝土、积水等程序化地面与参考道具组合 | `&cam=`、`&exposure=` |
| `?show=backdrop` | **远景与天空**：起重机、货轮、疏散艇、天空盒四个独立镜头 | `&bshow=crane\|ship`<br>另有 `boat\|sky`，默认 `crane` |
| `?show=level` | **完整关卡**：集装箱堆场、仓库、码头与中继站的整场景，可观察布局与动态更新 | `&cam=`、`&fov=` |

### 人物视检（`?show=player`）

直接在地址后拼接参数即可进入对应人物与姿态，例如：

```
https://aiinv.github.io/Saltline/?show=player&char=buddy&ppose=walk
https://aiinv.github.io/Saltline/?show=player&char=player&ppose=aim
```

| 参数 | 取值 | 说明 |
| :--- | :--- | :--- |
| `&char=` | `player`（默认）／`buddy` | 突击队员（冷蓝）／护送队友（沙黄），两者共用同一套骨骼，仅配色不同；按 `9` 可现场切换 |
| `&ppose=` | `front`（默认）／`side`／`back`／`low`／`top`／`walk`／`run`／`crouch`／`aim`／`shoot`／`fp` | 姿态与机位；`low` 低角度专看靴子，`fp` 为第一人称看向地面（自动隐藏手臂与枪） |
| `&spin=` | `1` | 自动缓慢旋转展示（默认关闭，可拖动手动旋转） |

- **动态姿态与接地**：`walk`／`run` 为实时骨骼动画，踝关节带动鞋底前后倾斜——前伸脚跟着地时脚尖上抬、后摆蹬地时脚跟抬起，摆动期略背屈清地；按蒙皮后的真实鞋底最低点补偿身体高度，避免鞋底穿地。
- **据枪与射击**：`aim`／`shoot` 共用同一套骨骼姿势。右手位于扳机握把，左手前伸托住护木下方；枪身略向画面左侧收拢，枪托尾端贴合右肩前方，枪口保持朝人物正前方。射击时枪身短促后坐并轻微上跳，枪托不离开肩部，双手保持握持。
- **跳跃分段**：蓄力下蹲 0.16 s → 直腿蹬伸起跳 → 空中收腿 → 下落伸腿 → 落地缓冲下蹲 0.24 s → 站直。视检页动态跳跃只由角色根节点承担实际跳高，不重复叠加身体节点高度。
- **键盘操作**：`方向键` 或 `W`／`S`／`A`／`D` 控制走位——`↑`／`W` 向前走、`↓`／`S` 向后退、`←`／`A` 向左走、`→`／`D` 向右走，方向按**屏幕左右**换算，人物朝移动方向转身，**机位视角保持不变**（只随人物平移）；`Shift` + 前进／后退键为对应方向的加速跑；`Space` 跳跃；`C` 下蹲。`1`–`8` 切换预设视角（front/side/back/low/top/walk/crouch/fp），`R` 冲跑、`Q` 瞄准（无火光无声）、`F` 射击（枪口火光 + 枪声）、`9` 切换人物；鼠标拖动旋转、滚轮缩放。
- 姿态与人物会实时写回地址栏，方便复制分享当前视角。

### 检视页参数速查（完整枚举）

- **人物** `&char=`：`player`（默认）｜`buddy`；`&ppose=`：`front`（默认）｜`side`｜`back`｜`low`｜`top`｜`walk`｜`run`｜`crouch`｜`aim`｜`shoot`｜`fp`；另有 `&spin=1`
- **敌人** `&eshow=`：`gull`（飞鸥）｜`hound`（猎犬）｜`fight`（战斗）｜`dead`（死亡）｜`both`（默认）
- **武器** `&wpose=`：`hip`（默认）｜`ads`｜`fire`｜`reload`｜`empty`｜`sprint`｜`side`｜`right`｜`top`｜`hands`｜`rhand`｜`muzzle`｜`optic`｜`lower`；另有 `&wt=<秒>`、`&cam=x,y,z,tx,ty,tz`、`&fov=N`、`&exposure=N`
- **特效** `&fxshow=`：默认 `all`；`&fxage=<秒>`、`&fxsize=<倍率>` 控制爆炸帧与规模
- **远景** `&bshow=`：`crane`（默认）｜`ship`｜`boat`｜`sky`

说明：这些页面是只读检视场景，不加载玩家、任务与 HUD；参数与游戏本体完全兼容，可与 `&q=`、`&bench=`、`&noaudio=1` 等组合使用。模块名区分大小写，必须使用表中给出的小写形式。

## 操作（游戏本体）

- 点击画面锁定鼠标；`WASD` 移动，鼠标瞄准，左键射击，`Shift` 冲刺
- `Space` 跳跃：与视检页一致，先在地面蓄力下蹲 0.16 s，再蹬伸、空中收腿，落地后屈膝缓冲并站直；蓄力期间松开可取消起跳。`C` 下蹲
- 第一人称低头可见胸口、腰腹、骨盆和动态双腿；身体中心位于眼睛后方约 8 cm，隐藏第三人称手臂与重复枪械，避免遮挡既有第一人称武器
- `Esc` 释放鼠标；设置中可调整灵敏度、视角反转、音量、FOV 与全屏
- 支持触屏虚拟摇杆与手柄
- 护送队友：与主角拉开 **10 米以上**才会跑来汇合，接近到约 **5.5 米**停下待命，不做贴身跟随；行进中朝向实际跑动方向，站定时才举枪迎敌
- 任务目标：切断堆场、仓库、码头三处上行中继，最后前往撤离艇

## 可用 URL 参数

| 参数 | 作用 |
| --- | --- |
| `?show=<模块>` | 进入上表所列的模型检视页（`mats`/`props`/`enemies`/`weapon`/`fx`/`render`/`ground`/`backdrop`/`level`/`player`） |
| `?q=low\|medium\|high\|ultra` | 指定画质档位 |
| `?bench` | 显示性能测试面板（帧时间、GPU、draw call）；同时自动开启 `?noaudio=1` 与 `?autostart=1` |
| `?noaudio=1` | 跳过音频合成 |
| `?autostart=1` | 跳过标题菜单直接进入关卡 |
| `?noweapon=1` | 隐藏手中武器（便于观察角色本体与第一人称视角） |
| `?seed=<数值>` | 固定随机种子，用于复现同一场景布局 |
| `?delay=<秒>` | 设定敌人刷新间隔（秒） |
| `?regen=<数值>` / `?heal=<数值>` | 调整生命回复速率 |
| `?wet=<数值>` | 调整地面湿度／积水表现 |

参数可组合，例如：`?bench`、`?q=medium&noaudio=1`、`?show=enemies&eshow=fight`、`?autostart=1&seed=42`。

各检视页自身的参数（`&char=`、`&ppose=`、`&eshow=`、`&wpose=` 等）见上文速查表。

## 浏览器要求

需要支持 WebGL2 的桌面浏览器（Chrome / Edge 推荐）。首次点击画面后才会锁定鼠标并启动音频，这是浏览器的自动播放策略要求。若设备有独立显卡，建议在浏览器系统设置中指定高性能 GPU。
