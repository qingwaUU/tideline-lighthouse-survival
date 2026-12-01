[![make.fun · best-survival-game-20261130-2200](https://make.fun/badge/best-survival-game-20261130-2200.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![rank](https://make.fun/badge/best-survival-game-20261130-2200/qingwaUU/tideline-lighthouse-survival/rank.svg)](https://make.fun/bounty/best-survival-game-20261130-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![reward](https://make.fun/badge/best-survival-game-20261130-2200/qingwaUU/tideline-lighthouse-survival/reward.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)

# TIDELINE · Lighthouse Survival

你在退潮时抵达 Cape Vesper。搜索沉船、主岛和东侧瞭望台，找齐三个信标零件。用木头搭桥和庇护所，入夜后点亮灯塔，撑到救援船靠岸。

## 游玩

将 ZIP 完整解压，用桌面 Chrome 或 Edge 打开 `game/index.html`。可以全程离线游玩，无需安装依赖。界面为英文，一局最快约两分钟。

- **WASD 或方向键**移动，**E** 与附近物品互动，**F** 吃浆果。
- 点击地面可以移动，点击物资或建造点会走过去互动。
- 木头、浆果和零件分别用琥珀色、珊瑚色和青色标记。
- 西侧浅滩会被淹。收集 3 个木头，在西侧旗子处建桥，涨潮后也能往返。
- 另花 3 个木头可建庇护所。留在篝火附近能挡住夜间生物。只要饥饿值足够，篝火也能帮你回血。
- 找齐零件后在灯塔旁互动，即可发出信号。救援船在首夜靠近岛屿。
- 游戏结束后按 **R** 重开。右上角可开关音效。

## 构建 make.fun 游戏输出

需要 Node.js 22.18 或以上版本。从本目录运行：

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

Windows PowerShell：

```powershell
$env:MAKEFUN_OUTPUT_DIR = 'out'
node main.ts
```

输出目录包含游戏、四张真实游玩截图和由官方库生成的 `dossier.json`。这个 ZIP 是可玩源码包。正式参赛还需要参赛者的提交身份、赛事要求的 GitHub 提交或带签名的新鲜度锚点的 Git bundle，以及平台能核验的原始构建会话记录。

## Credits

Original game, graphics and synthesized sound effects. Bundled DejaVu fonts retain their own license in `game/fonts`. The make.fun game library is from the contest kit.
