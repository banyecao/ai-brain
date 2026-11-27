# Codex / 其他 AI 做的项目怎么进第二大脑

## 原则
- 第二大脑（本仓库）= 档案 + 规矩 + 经验 + 项目文件，**任何 AI 通用**（Codex/Claude Code/WorkBuddy 都能读写）
- 小项目（脚本、文档、提示词）：直接放进 `项目/` 对应子文件夹
- 大项目（带 node_modules/视频素材/几十MB以上的）：单独建一个 GitHub 仓库，本仓库 `项目/` 里只放一页简介+仓库链接

## 铁律
1. 上传前检查：**API key、密码、token 一律不进仓库**（.gitignore 排除 .env、*token*、*key*）
2. node_modules、缓存、临时文件不进仓库
3. 每次项目有阶段性成果，commit + push 一次

## git 凭证说明
- 本机已存授权（Git Credential Manager），任何终端里的 git push 都直接生效
- 新电脑第一次推送会弹 GitHub 授权页，点 Authorize 即可
