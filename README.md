# 🔥 坦克大战 (Tank Battle)

一个使用纯 HTML5 Canvas + JavaScript 实现的经典坦克大战小游戏，无需任何构建工具，直接在浏览器中打开即可游玩。

## 🎮 在线试玩

访问 GitHub Pages 即可游玩：

**https://你的用户名.github.io/html-tank-battle/**

（请将链接中的 `你的用户名` 替换为你的 GitHub 用户名）

## 🕹️ 操作说明

| 按键 | 功能 |
|------|------|
| `W` / `↑` | 向上移动 |
| `S` / `↓` | 向下移动 |
| `A` / `←` | 向左移动 |
| `D` / `→` | 向右移动 |
| `空格` | 射击 |
| `P` | 暂停游戏 |

## ✨ 游戏特性

- 🟢 玩家坦克（绿色）
- 🔴 智能敌人坦克（红色），会自动追踪玩家并射击
- 🧱 随机生成的砖墙地图，每次开局不同
- 💥 爆炸粒子特效
- 📈 波次系统：敌人越来越多、越来越强
- ❤️ 生命系统
- 🏆 分数系统
- ⏸️ 暂停功能

## 🚀 本地运行

直接双击 `index.html` 文件，或在终端运行：

```bash
# 使用 Python 启动本地服务器
python -m http.server 8080

# 然后访问 http://localhost:8080
```

## 📁 项目结构

```
html-tank-battle/
├── index.html   # 游戏主文件（包含 HTML + CSS + JavaScript）
├── README.md    # 项目说明
└── .gitignore   # Git 忽略文件
```

## 📄 开源协议

MIT License
