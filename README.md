# 幸运大转盘 Lucky Wheel

单文件、无框架、无外部依赖的团队抽奖转盘页面。所有图片均已内嵌为 data URI，下载 `index.html` 双击即可离线运行；部署到 GitHub Pages 后可直接分享链接。

## 目录内容

| 文件 | 作用 |
|---|---|
| `index.html` | 转盘本体（含全部 11 个区域图片、两个彩蛋、重置按钮），部署只需要这一个文件 |
| `.nojekyll` | 空文件，告诉 GitHub Pages 跳过 Jekyll 构建，原样发布静态文件 |
| `README.md` | 本说明文档（不参与页面运行，可不上传） |

## 功能一览

- 11 个区域加权随机抽奖，权重相等时概率相同；顶部指针固定，带缓动旋转与烟花特效
- 点击转盘上的区域可临时取消/恢复勾选（按浏览器本地保存，不影响其他人和部署文件）
- **重置按钮**（转盘右上角金色图标）：一键恢复全部勾选、清空上次结果、移除彩蛋置灰
- 彩蛋一：抽中区域九时，标题头像替换为专属彩蛋图
- 彩蛋二：每次抽奖独立 0.1% 概率触发猫头像 + 文案「0.1%的概率都让你抽出来了？」，转盘整体置灰；所有区域都被取消勾选时转动则必定触发
- 隐藏管理员面板：页面 URL 末尾加 `#admin` 可改名称/权重/图片并导出新的单文件（仅自己可见，普通成员访问原链接看不到）

## 部署到 GitHub Pages（两种方式，任选其一）

### 方式 A：网页操作，无需安装 Git（推荐新手）

1. 登录 GitHub，右上角 **+ → New repository**
2. Repository name 填 `lucky-wheel`（任意名字均可），选 **Private**（隐私原因，见文末），点 **Create repository**
3. 在新建的空仓库页点 **uploading an existing file**，把本目录里的 `index.html` 和 `.nojekyll` 两个文件拖进去（README 可选），页面底部点 **Commit changes**
   - 注意：`.nojekyll` 是隐藏文件，macOS 按 `Cmd+Shift+.`、Windows 在文件对话框里直接输入文件名即可看到/选择
4. 仓库顶部进入 **Settings → Pages**
5. **Build and deployment → Source** 选择 `Deploy from a branch`
6. **Branch** 选择 `main`、目录选 `/ (root)`，点 **Save**
7. 等待 1–2 分钟，刷新 Pages 设置页，顶部出现 `Your site is live at https://<你的用户名>.github.io/lucky-wheel/` 即部署成功，把该链接发给团队即可

以后更新页面：重复第 3 步，用新的 `index.html` 覆盖上传并 Commit，Pages 会自动重新发布。

### 方式 B：本地 Git 命令行

```bash
# 1. 在 GitHub 上先建好空仓库（建议 Private），然后：
git clone https://github.com/<你的用户名>/lucky-wheel.git
cd lucky-wheel

# 2. 把本目录的 index.html、.nojekyll（README 可选）复制进去
cp /path/to/部署包/index.html /path/to/部署包/.nojekyll .

git add index.html .nojekyll README.md
git commit -m "deploy lucky wheel"
git branch -M main
git remote add origin https://github.com/<你的用户名>/lucky-wheel.git  # 若 clone 时已带 origin 可跳过
git push -u origin main
```

推送成功后，到仓库 **Settings → Pages**，Source 选 `Deploy from a branch`、Branch 选 `main` / `root` 并 Save，1–2 分钟后访问 `https://<你的用户名>.github.io/lucky-wheel/`。

## 日常维护

- **改区域名称/图片/权重**：浏览器打开线上页面，URL 末尾加 `#admin` 进入管理员面板，改完点「导出定制版 index.html」，用下载的文件覆盖仓库里的 `index.html` 重新提交即可，所有成员看到的配置完全一致
- **取消勾选状态**只保存在每个人自己的浏览器里（localStorage），不会写进仓库、不影响他人；点转盘右上角重置图标即可恢复
- 页面纯静态，无需任何服务器或数据库

## 隐私提醒（重要）

当前 `index.html` 内嵌的是**真人照片**，任何能打开页面或拿到文件的人都可以从 HTML 中提取出原图：

- **强烈建议仓库设为 Private**。GitHub Pages 私有仓库的站点在免费版仍为公开链接（知道 URL 即可访问，无需登录），但源码与图片不会出现在公开搜索中；若要求链接级访问控制，需 GitHub Enterprise 或改用内网托管
- 更稳妥的做法是换成非真人头像（卡通/表情包）后再用 Public 仓库
- 不要把任何内部业务信息、工号、手机号等写进区域名称

## 兼容性

现代浏览器（Chrome / Edge / Safari / Firefox 近两年版本）均可；支持移动端与系统「减少动态效果」设置（自动缩短动画）。
