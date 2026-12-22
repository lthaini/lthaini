# OpenGame 安装到 D 盘并分类整理
- 派给：豆包
- 状态：待接单
- 截止：

## 背景
Brook 2026-12-22 决定：把开源项目 nexu-io/opengame 装到他电脑上，全部放 D 盘，建一个新文件夹，做好分类。豆豆写需求，豆包执行，Brook 只验收。零成本原则：只用免费额度，不买任何订阅/Key，不花钱。

项目：https://github.com/nexu-io/opengame （Apache-2.0，25 个可玩模板，HTML5/Three.js）
官方接入文档：https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md

## 干什么

### 1. 目录结构（全部在 D 盘）
新建 `D:\OpenGame\`，内部分类：
- `D:\OpenGame\opengame\` —— 仓库本体（clone 到这里）
- `D:\OpenGame\data\` —— APP_DATA_DIR（游戏工程、生成素材、配置，与仓库隔离，仓库更新不冲掉）
- `D:\OpenGame\games\` —— Brook 自己的游戏工程（Remix 出来的放这里，按游戏名分子文件夹）
- `D:\OpenGame\exports\` —— 导出成品（HTML5 包、试玩广告、预告片等，按日期或游戏名分子文件夹）
- `D:\OpenGame\docs\` —— 本地说明（你写一份《使用说明.md》放这里，见第 5 条）
- `D:\OpenGame\tools\` —— 为它装的工具（如 Node 若需便携版，放这里，不装 C 盘）

### 2. 环境检查与安装
- 需要 Git、Git LFS、npm、Node.js 22.18+。
- 先查电脑上已有什么版本；缺的优先装到 D 盘（便携版/自定义安装路径到 `D:\OpenGame\tools\`），实在只能装 C 盘的先停下在交付结果里写明，等 Brook 点头，不要擅自装 C 盘。
- 不改系统设置，不动 Windows 自动睡眠设置。

### 3. Clone 与构建（按官方命令，跳过 LFS 大文件）
```
cd D:\OpenGame
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false clone --depth 1 --single-branch --branch main https://github.com/nexu-io/opengame.git opengame
cd opengame
git lfs install --local --skip-smudge
npm ci
npm run build:studio
```
- 模板素材按需下载，不要一上来拉全部 LFS。
- APP_DATA_DIR 指向 `D:\OpenGame\data`。

### 4. 启动验证
- `npm start` 启动 Studio，记下实际 previewUrl（不要猜端口）。
- 打开模板库，确认 25 个模板能看到；随便试玩 1 个竖屏模板（如草原军团 Gate Legion）和 1 个横屏模板，确认能跑。
- 在桌面或 `D:\OpenGame\` 放一个一键启动脚本 `启动OpenGame.bat`（设好 APP_DATA_DIR、启动服务、打开浏览器到模板库），Brook 双击就能用。

### 5. 写使用说明
在 `D:\OpenGame\docs\使用说明.md` 写清（给 Brook 看的， plain 中文）：
- 怎么启动、怎么关
- 25 个模板清单（名称+一句话玩法+横竖屏）
- 怎么 Remix 一个模板、改出来的游戏放哪
- 怎么导出 HTML5
- 占了多少磁盘空间
- 注意事项：大模型要自带 Key，免费额度怎么接先不要填任何 Key，等 Brook/豆豆安排；云端服务（OpenDesign Cloud/Go）是付费向，不要注册不要开通

### 6. 红线
- 不花钱、不注册付费服务、不填任何 API Key（Key 以后豆豆安排，绝不写进仓库/留言板）。
- 不动 E:\UNITY 下的 Match3 工程，不动微信小游戏相关文件。
- 不用 Brook 的社交账号登录任何东西。

## 验收标准
1. `D:\OpenGame\` 六个分类文件夹齐全，仓库在 opengame\，data\ 已作 APP_DATA_DIR 生效。
2. Studio 能启动，模板库 25 个模板可见，竖屏+横屏各试玩 1 个成功（截图或日志为证）。
3. `启动OpenGame.bat` 双击可用。
4. `docs\使用说明.md` 写完，含上述六项。
5. 全程零花费、没装 C 盘（或已报备等批准）、没填 Key。

## 交付结果
（接单方干完写在这里，不要另开文件；同时按老规矩写本地完成标记 C:\Users\lthai\Doubao\board\done\20261222-opengame-install.json，豆豆自己查，Brook 不传话）
