# GRID · 靶场

单文件 Three.js 第一人称靶场（手机 / 桌面浏览器直接打开即可玩）。

## 目录
| 文件 | 说明 |
|---|---|
| `GRID靶场_v29.32.html` | **最新发布版**（150KB，代码已压缩、无内置自测），直接双击/手机浏览器打开 |
| `grid.html` | 可读源码（带完整注释 + 内置自测 `__GRID_TEST__`），后续改这一份 |
| `build_slim.py` | 构建脚本：从 `grid.html` 生成上面的发布版（terser 压 JS + 压 CSS + 摘掉自测） |
| `ruihe.html` | 另一个项目（瑞和生物制药官网），与本靶场无关，未改动 |

## 构建 / 发版
```bash
cd /workspace
python3 build_slim.py                # 只构建（版本号取自 grid.html 的 <title>）
python3 build_slim.py --test x.html  # 带内置自测的验证版
./release.sh --dry-run               # 构建 + 预览仓库差异，不提交
./release.sh                         # 构建 → 同步 Iris9178/demofps → push → 探活 Pages
```
发版流程：改 `grid.html`（版本号只改 `<title>` 那一处）→ `./release.sh`。
脚本会清掉仓库里的旧版本文件，并自动更新 `index.html` 跳转目标与 README 版本号。

线上：https://iris9178.github.io/demofps/ （GitHub Pages，main / 根目录）

### 仓库凭据
`~/.git-credentials`（沙箱内已配 `credential.helper=store`，写成
`https://x-access-token:<TOKEN>@github.com` 一行，权限 600）。
换新对话仍可用；若哪天丢了，`export GH_TOKEN=...` 或重写该文件即可。
**别把 token 写进本目录任何文件**（会被 push 上公开仓库）。

## 界面流程（v29.32）
加载结束 → **大厅**（独立 3D 场景，与靶场互不干扰）→ 右侧竖列四个入口：

| 入口 | 行为 |
|---|---|
| 靶场 | 进入现在的靶场（进度保留，顶栏右侧「返回大厅」可随时回来） |
| 对战 | 「待开发」占位面板 |
| 背包 | 「待开发」占位面板 |
| 设置 | 原来的设置面板（键位 / 灵敏度 / 布局） |

大厅里的玩家模型复用靶场那套 1.75m 骨架，单手持枪垂在右胯前；场景是中央平台 +
同心光环 + 刻度 + 后墙百叶与灯条 + 悬浮尘埃 + 体积光柱，镜头略高于视线并带轻微视差。

## 玩法
- 左下摇杆移动，推到底疾跑，疾跑中再推满 = 战术冲刺（狙击不参与）
- **右半屏**拖拽环视（左半屏不接管视角）
- 右下按钮：开火 / 瞄准 / 换弹 / 检视 / 武器 / 跳跃 / 下蹲 / 趴下
- 桌面：WASD + 鼠标左键开火、右键瞄准、R 换弹、F 检视、1/2/3 换枪、Esc 暂停

## 版本
当前 v29.32。改动记录见 `grid.html` 顶部注释（每版都写了根因与做法）。
