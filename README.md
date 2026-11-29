# moky-cli · Moky 命令行工具

[English](README.en.md) | **中文**

所有 Moky 技能共用的命令行工具：查找游戏、登录、免费云部署、链接游戏、管理我的游戏。单个文件，只依赖 Python 3 标准库。

```bash
curl -fsSLO https://raw.githubusercontent.com/MokyAI/moky-cli/main/moky.py
python3 moky.py --help
```

## 命令

| 命令 | 做什么 | 要令牌 |
|---|---|---|
| `find [关键词] [--cat 分类] [--sort plays\|new] [--limit N] [--region cn\|intl] [--json]` | 查找平台上的游戏 | 是 |
| `token` | 用手机号 + 密码换令牌（7 天有效） | — |
| `status` | 我的游戏：状态、玩家数、审核状态、地址 | 是 |
| `stats <网址名> [--days 30]` | 每天的新玩家和进入次数 | 是 |
| `report [网址名] [--days 7] [--md]` | 运营报告：本期 vs 上期、审核进度、下一步建议 | 是 |
| `preflight <目录>` | 发布前自检（deploy 会自动先跑；有「必须改」就拦下） | 否 |
| `deploy <目录> --name --title --intro --cat [--cover]` | 免费云部署（打包、上传、等上线） | 是 |
| `key <游戏链接>` / `check <链接> <密钥>` / `submit --key --name --title --intro --cat [--cover]` | 链接游戏 | 是 |
| `cover <图片>` | 单独上传封面 | 是 |
| `remove <网址名> --yes` | 下架（地址立刻失效，先征得用户同意） | 是 |

分类：动作、射击、跑酷、治愈、休闲、策略、解谜、竞速。

## 账号和令牌（所有技能都要先登录）

1. 用户在 https://moky.com.cn 右上角用手机号注册并设置密码。
2. 用户自己运行下面这条命令换令牌（7 天有效），只把令牌交给 AI 助手，不要把密码告诉它：

```bash
export MOKY_TOKEN="$(python3 moky.py token)"
```

令牌只放在环境变量 `MOKY_TOKEN` 里，不要写进任何文件、不要提交到代码仓库、不要打印到日志。

> 目前账号相关的技能支持蒙奇大陆国内站（moky.com.cn）的账号；海外站（moky.ai）的令牌接口上线后会加上 `--region intl`。

## Moky 技能家族（开发 → 检查 → 发布 → 运营）

| 仓库 | 做什么 |
|---|---|
| [moky-build-ai-games](https://github.com/MokyAI/moky-build-ai-games) | 开发：规范、起步模板、发布前自检 |
| [moky-deploy-ai-games-free](https://github.com/MokyAI/moky-deploy-ai-games-free) | 发布：免费云部署 |
| [moky-release-ai-games-free](https://github.com/MokyAI/moky-release-ai-games-free) | 发布：免费链接你网站上的游戏 |
| [moky-manage-my-games](https://github.com/MokyAI/moky-manage-my-games) | 运营：状态、审核、运营报告、更新、下架 |
| [moky-find-ai-games](https://github.com/MokyAI/moky-find-ai-games) | 查找 AI 游戏 |
| [moky-skills](https://github.com/MokyAI/moky-skills) | 全部技能合集 |

## 联系我们

合作、投诉、账号问题：hi@moky.ai
