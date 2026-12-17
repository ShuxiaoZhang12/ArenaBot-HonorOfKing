# ArenaBot-Mac

[简体中文](#简体中文) · [English](#english)

> **一套用于学习 ADB 自动化 / 计算机视觉 / 路径规划 / 进化算法的实战项目。**
> A hands-on project for learning ADB automation, computer vision, pathfinding and evolutionary strategies.

---

<a id="简体中文"></a>
## 简体中文

### 简介

本项目把两个思路融合在一起：

1. **「人机自动循环 - ADB」**：ADB 通道 + 页面状态机（大厅 → 匹配 → 选人 → 对局 → 结算 → 循环）+ 每局战绩记录 + 结算金币/铭文识别；
2. **「双模态切换辅助跟随（自动版）」**：YOLO 小地图检测（369 类英雄）+ 血条识别 + A\* 寻路 + 双模态跟随 + 技能门控。

在原方案基础上，把 Windows 专用的 `pydirectinput + mss` 换成 **ADB 统一输入/截屏通道**（macOS 免辅助功能权限），新增 **孙权远程拉扯流**、**连续移动线程**、**走线发育/清兵推塔**、**进化策略训练器**、**一键远程诊断** 和 **真实对局数据记录**。

> **定位**：面向游戏 **人机（PVE）模式** 的自动化学习项目。它是个“会走线、会清兵、会自保的挂机 bot”，**不是上分工具**。任何形式的游戏自动化都可能违反用户协议，请仅在自己账号风险自担的前提下用于学习研究。

### 功能一览

- **页面状态机**：自动识别大厅/匹配/选人/加载/对局/结算，自动点「继续」循环下一局
- **两套打法**：`--hero sunquan`（孙权：拉扯 + 军旗消耗 + 二技能连射 + 健康才开大）、`--hero follow`（瑶/蔡文姬式跟随射手）
- **智能走位**：小地图 YOLO 检测己方/队友/敌人 + A\* 寻路绕障碍 + 目标速度预测提前量 + 连续摇杆线程（不卡顿）
- **决策优先级**：撤退自保 > 支援残血队友 > 警戒避战 > 跟随队友 > 走线发育
- **普攻节拍**：看不到敌人时也按节拍普攻，沿路自动清兵线、磨防御塔
- **技能门控**：血量/距离/冷却三重判定，自动买装加点、残血恢复、队友残血治疗
- **策略训练**：`(1+λ)` 进化算法，跟随档 60 代、孙权档 80 代×3 种子已训练，参数固化在 `params*.json`
- **可视化 GUI**：实时显示决策状态、敌距、血量、释放的技能、每局记录表
- **远程诊断**：`python3 diagnose.py` 生成 `diagnosis/`（标注图 + 识别结果报告），便于排查坐标/识别问题
- **遥测记录**：每局自动写 `telemetry/<对局编号>.csv`，记录状态/敌距/血量/技能，作为继续训练的原料

### 快速开始

```zsh
# 1. 依赖
brew install --cask android-platform-tools
pip3 install -r requirements.txt
pip3 install torch torchvision ultralytics

# 2. 手机 USB 调试打开并授权（或开 MuMu 模拟器），确认能看到设备
adb devices

# 3. 自检（无需设备）
python3 arena_bot.py --selftest

# 4. 启动（手机插着自动发现/自动适配分辨率，或双击 Start-手机直连.command）
python3 arena_bot.py --hero sunquan

# 常用参数：
#   --hero follow|sunquan   打法        --res 2380x1080  指定分辨率预设
#   --serial <序列号>        多设备指定   --wifi IP:5555   无线 ADB
#   --wireless-setup        开启无线     --probe          输入通道诊断（真机移动测试）
#   --no-autodetect         禁用自动发现
```

详细说明见 **[使用说明.md](使用说明.md)**；训练与结构见下方各节。

### 目录结构

| 文件 | 作用 |
| --- | --- |
| `arena_bot.py` | 总控：GUI + 页面状态机 + 智能引擎 + CLI |
| `adb_control.py` | ADB 设备发现/连接/截屏/点击/滑动 |
| `input_backend.py` | 输入抽象层（ADB / 本地键鼠）+ 连续移动线程 |
| `capture.py` | 截屏抽象层（ADB / mss） |
| `minimap_tracker.py` | YOLO 小地图检测（CLASSES_G/B/R）+ 目标速度估计 |
| `health_monitor.py` | YOLO 血条识别 |
| `follow_controller.py` | 跟随/撤退/支援/警戒/走线 状态机 + A\* 寻路 |
| `hero_sunquan.py` | 孙权专属走位 + 技能门控 |
| `skill_logic.py` | 通用技能/治疗/买装/加点逻辑 |
| `astar.py` / `map_grid.txt` | 70×70 障碍网格 A\* 寻路 |
| `game_manager.py` / `game_vision.py` / `reward_reader.py` | 页面/菜单模板匹配与结算奖励识别 |
| `strategy_trainer.py` | 策略进化训练器（跟随档 + 孙权档双仿真场景） |
| `diagnose.py` | 一键诊断打包工具 |
| `params.json` / `params_sunquan.json` | 训练好的参数（开箱即用） |
| `models/` | `best_perfect.pt`（小地图检测）、`WZRY-health.pt`（血条检测） |
| `tempt/` / `image/` / `name.txt` | 菜单模板、参考截图、369 类英雄名表 |
| `Start-手机直连.command` / `Start-孙权.command` | macOS 双击启动器 |

### 训练

```zsh
python3 strategy_trainer.py --gen 60                 # 跟随档：网格仿真进化训练
python3 strategy_trainer.py --gen 80 --hero sunquan  # 孙权档：拉扯博弈仿真
python3 arena_bot.py --train                         # 按当前 --hero 训练
```

跟随档 fitness 从约 −77 收敛到 −17.5；孙权档从 −40 收敛到 1476（3 种子取最优）。
适应度综合考虑跟随误差/拉扯距离、支援及时率、撤退存活、死亡惩罚与转向抖动惩罚。
训练产物写入 `params.json` / `params_sunquan.json`，启动自动加载。

### 自检

```zsh
python3 arena_bot.py --selftest     # 22 项通过 / 1 项跳过（无 GUI 环境）
```

覆盖：A\* 路径正确性、双 YOLO 模型加载推理、页面识别、每局记录、手机直连（设备发现/分辨率换算）、孙权走位与补线普攻、训练收敛等。

### 已知限制

- 小地图 YOLO 类别表收录到 2024 年英雄，**没有孙权类别**；孙权打法只依赖“己方标记 + 敌我血条”，不受影响
- `SKILL_TAPS` 按钮坐标与 `MINIMAP_ROI` 随游戏布局/分辨率变化，换设备请跑 `python3 diagnose.py` 按标注图校准
- 反应链路约为“截屏 → YOLO → 决策 → ADB 注入”，延迟 0.3~1 秒，达不到真人操作水平
- 模型文件来自第三方分享项目，使用请遵守其原始授权；本项目代码使用 MIT 许可证

### 上传到 GitHub

```zsh
cd ArenaBot-GitHub
git init
git add .
git commit -m "Initial commit: ArenaBot-Mac"
# 在 GitHub 网页新建空仓库后（把 <URL> 换成你的仓库地址）：
git remote add origin <URL>
git branch -M main
git push -u origin main
```

> `models/` 里两个 `.pt` 文件合计约 40 MB，GitHub 单文件上限 100 MB，可以直接提交；
> 若想走 Git LFS，把 `.gitignore` 里 `# *.pt` 的注释去掉，再 `git lfs install && git lfs track "*.pt"`。

### 免责声明

仅供学习研究自动化技术，面向人机（PVE）模式。游戏自动化可能违反游戏用户协议，账号风险自负。

---

<a id="english"></a>
## English

### Overview

This repository combines two ideas:

1. **"ADB auto-loop"** — an ADB-driven page state machine (lobby → match → hero select → battle → results → repeat), per-match records and in-game reward (gold / emblems) template recognition.
2. **"Dual-mode assist follower"** — YOLO minimap detection (369 hero classes) + health-bar detection + A\* pathfinding + dual-mode following + gated skill usage.

On top of the originals, the Windows-only `pydirectinput + mss` pipeline was replaced by a unified **ADB capture/input backend** (no accessibility permissions needed on macOS). Added: a **Sun Quan kiting build**, a **continuous movement thread**, **lane pushing / minion clearing**, an **evolutionary strategy trainer**, **one-click remote diagnostics** and **real-match telemetry logging**.

> **Scope**: an educational automation project for **PVE / human-vs-AI modes**. It is a "bot that walks lanes, clears minions and protects itself" — **not a ranked ladder tool**. Any game automation may violate the game's terms; use it only for learning, at your own risk.

### Features

- **Page state machine**: detects lobby/matching/select/loading/battle/result, taps "Continue" and loops automatically
- **Two playstyles**: `--hero sunquan` (kiting + banner poke + rapid-fire S2 + gated ultimate) and `--hero follow` (support-style following an ADC)
- **Smart movement**: YOLO minimap detection + A\* obstacle avoidance + lead prediction + a **continuous joystick thread** (no stuttering)
- **Decision priority**: retreat > support a low-HP ally > stay alert > follow > push the lane
- **Attack rhythm**: basic attack is tapped periodically even without visible enemies, clearing minions and wearing down towers
- **Gated skills**: HP / distance / cooldown checks, auto item purchase and skill leveling, self-heal and ally heal
- **Trained strategies**: `(1+λ)` evolution — 60 generations for the follower, 80×3 seeds for Sun Quan; tuned params shipped in `params*.json`
- **GUI**: live decision state, enemy distance, HP bars, used skills and per-match history
- **Remote diagnostics**: `python3 diagnose.py` writes `diagnosis/` (annotated screenshot + detection report) for troubleshooting
- **Telemetry**: each match writes `telemetry/<id>.csv` with state/distance/HP/skills, ready for further training

### Quick start

```zsh
# 1. Dependencies
brew install --cask android-platform-tools
pip3 install -r requirements.txt
pip3 install torch torchvision ultralytics

# 2. Enable USB debugging on your phone (or use MuMu emulator)
adb devices

# 3. Self-test (no device required)
python3 arena_bot.py --selftest

# 4. Run (auto-detects USB phone / adapts resolution; or double-click Start-手机直连.command)
python3 arena_bot.py --hero sunquan

# Common flags:
#   --hero follow|sunquan   playstyle      --res 2380x1080   resolution preset
#   --serial <serial>       pick a device  --wifi IP:5555    wireless ADB
#   --wireless-setup        enable Wi-Fi   --probe           input-channel test (moves the hero)
#   --no-autodetect         disable auto-discovery
```

See **[USAGE.md](USAGE.md)** for the English walkthrough.

### Project layout

| File | Purpose |
| --- | --- |
| `arena_bot.py` | Main controller: GUI + state machine + engine + CLI |
| `adb_control.py` | ADB discovery/connect/screenshot/tap/swipe |
| `input_backend.py` | Input abstraction (ADB / local keyboard) + continuous mover thread |
| `capture.py` | Capture abstraction (ADB / mss) |
| `minimap_tracker.py` | YOLO minimap detection + velocity estimation |
| `health_monitor.py` | YOLO health-bar reading |
| `follow_controller.py` | Follow/retreat/support/alert/push FSM + A\* |
| `hero_sunquan.py` | Sun Quan-specific movement + gated skills |
| `skill_logic.py` | Generic skill/heal/item/level-up logic |
| `astar.py` / `map_grid.txt` | 70×70 grid A\* pathfinding |
| `game_manager.py` / `game_vision.py` / `reward_reader.py` | Template matching & result recognition |
| `strategy_trainer.py` | Evolutionary trainer (follower + kiting sims) |
| `diagnose.py` | One-click diagnostics bundle |
| `params.json` / `params_sunquan.json` | Pre-trained parameters |
| `models/` | `best_perfect.pt` (minimap), `WZRY-health.pt` (health bars) |
| `tempt/` / `image/` / `name.txt` | Menu templates, references, 369 class names |
| `Start-手机直连.command` / `Start-孙权.command` | macOS launchers |

### Training

```zsh
python3 strategy_trainer.py --gen 60                 # follower: grid simulation
python3 strategy_trainer.py --gen 80 --hero sunquan  # Sun Quan: kiting duel simulation
python3 arena_bot.py --train                         # train the current --hero
```

Follower fitness converges from about −77 to −17.5; Sun Quan from −40 to 1476 (best of 3 seeds).
Fitness combines tracking error / kiting distance, support timing, retreat survival, death penalty and turning jitter.
Results are saved as `params.json` / `params_sunquan.json` and loaded automatically.

### Self-test

```zsh
python3 arena_bot.py --selftest     # 22 passed / 1 skipped in headless environments
```

Covers A\* correctness, YOLO model loading & inference, page recognition, match records, phone auto-discovery & resolution scaling, Sun Quan movement / attack fallback, training convergence, etc.

### Known limitations

- The YOLO class list stops at 2024 heroes — **Sun Quan is not a class**; his playstyle only needs "own marker + health bars", so this is fine.
- `SKILL_TAPS` and `MINIMAP_ROI` depend on layout/resolution; run `python3 diagnose.py` and calibrate from the annotated image.
- The loop ("screenshot → YOLO → decision → ADB input") has a 0.3–1 s latency; it cannot match human reflexes.
- Model files come from a third-party shared project; check their original license. Project code is MIT-licensed.

### Uploading to GitHub

```zsh
cd ArenaBot-GitHub
git init
git add .
git commit -m "Initial commit: ArenaBot-Mac"
# Create an empty repository on GitHub, then (replace <URL> with yours):
git remote add origin <URL>
git branch -M main
git push -u origin main
```

> The two `.pt` model files total about 40 MB — below GitHub's 100 MB per-file limit, so they can be committed directly.
> For Git LFS instead: uncomment `# *.pt` in `.gitignore`, then run `git lfs install && git lfs track "*.pt"`.

### Disclaimer

For learning automation techniques in PVE mode only. Game automation may violate terms of service — use at your own risk.
