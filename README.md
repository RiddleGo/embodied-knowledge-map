# 具身智能转型 · 知识地图（可打卡）

本地单页 HTML：按阶段展开知识点，点击卡片标记「已掌握」，进度保存在浏览器 `localStorage`，支持导出/导入 JSON。

## 使用

在浏览器中打开 `index.html`（或克隆本仓库后用静态页托管打开根目录）。

## 说明

内容与职业规划中的学习路径一致：阶段 0（AI 基础）→ 阶段 1（机器人学 + ROS2）→ 阶段 2（端侧小模型主赛道）→ 阶段 3（大模型协同）→ 阶段 4（仿真 / 真机 / 方案）→ 阶段 5（长期跃升）。

## 安全提示

请勿将个人打卡导出的 JSON 中含敏感信息时公开分享；本仓库不含任何密钥。

## 首次推送到 GitHub（由本机执行）

1. 若曾在聊天或文件中暴露过 Personal Access Token，请先到 GitHub → **Settings → Developer settings → Personal access tokens** **撤销**该 token，再**新建**一个（权限勾选 `repo` 即可）。
2. 在网页上新建空仓库（不要勾选 Add a README），仓库名示例：`embodied-knowledge-map`，用户 [RiddleGo](https://github.com/RiddleGo)。
3. 在本目录打开终端，执行：

```bash
git remote add origin https://github.com/RiddleGo/embodied-knowledge-map.git
git push -u origin main
```

推送时若提示登录：用户名 `RiddleGo`，密码处粘贴**新** PAT（或使用已登录的 GitHub Desktop / `gh auth login`）。

可选（已安装 GitHub CLI 时）：`gh auth login` 完成后执行 `gh repo create embodied-knowledge-map --public --source=. --remote=origin --push`（若尚未 `git remote add`）。
