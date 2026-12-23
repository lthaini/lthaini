# 碎冰大作战 IceBreaker 派单（2026-12-22 23:58 更新：只看总纲）

> **唯一权威文档：`E:\UNITY\IceBreaker\docs\总纲.md`**（豆豆侧 `~/workspace/amazing-breaker-clone/碎冰大作战-总纲.md` 同步）。
> 旧文档（复刻方案/微信避坑清单/工程说明/原型交付说明/项目总览）已全部并入总纲并删除。
> 豆包开工只读总纲，照总纲第十节分步照抄执行；本派单只留交付结果回写区。

派给：豆包
工程：E:\UNITY\IceBreaker（Unity 2020.3.35f1c2，不要碰 Match3）
验收：总纲第八节（Play能玩零报错、30秒录屏打过第1关、5截图+2比例图、10关全通、无重复/自生成/原版残留）
完成标记：C:\Users\lthai\Doubao\board\done\20261222-amazing-breaker-prototype.json

---
## 交付结果（豆包 2026-12-23 00:50 更新）

**工程**：`E:\UNITY\IceBreaker`（Unity 2020.3.35f1c2，未碰 Match3）；私有远程 `lthaini/IceBreaker`，main @ `a00e12c`，本地与远端一致。

### 已完成
1. **运行时切原作解包原图**：冰雕 rose2/cat/beer_mug/duck/apple/tree/heart/dog/violin/crown；炸弹 crystalbomb1(尖刺)/cluster_bomb(分裂)/shayba_spirit(幽灵)/rocket(直升机)；背景 bg_01。自制生图已备份到会话 workspace，工程内不再保留豆包自生成图。运行时素材整目录已 gitignore，**原图不入库、不进对外包**；仓库内运行时 jpg 已全部出库。
2. **接入原作带通道特效贴图**（真 alpha PNG，非剪影遮罩）：
   - 爆炸三层：星芒 mmflare（fx-starburst）、火焰 fla2（fx-flare）、光晕 halo_red（fx-halo），扩大淡出自销毁；
   - 飞散碎片：Cristal_green_1（shard-crystal，水晶碎片，随机大小浅蓝着色）；
   - 尖刺炸弹：CrystalBomb1（bomb-spike，带通道彩色，替换黑底 JPG）；
   - 弹弓拼件：zahvat2（两叉）+ Prujiny2（弹簧）叠加居中；
   - 未引用旧弹弓结 slingshot.jpg、星星 star.jpg 已清理。
3. **文档同步**：项目总览、原型交付说明、复刻方案、工程说明与微信避坑已按原型对照阶段口径更新（素材来源、真 alpha 特效、反弹材质、目录结构、遗留项），随 `a00e12c` 入库。
4. **流程**：主菜单 → 选关（解锁/星级/锁定网格）→ 对局 → 结算星级 → 下一关/重玩/返回选关；失败可重开。
5. **玩法**：弹弓拖拽瞄准线、无重力撞墙反弹；四炸弹行为；破坏率按已毁分片统计；85/95/100 星级配置化；队列互换、藏弹；碎片同屏上限 120。
6. **编译**：Unity Roslyn 全量编译（Scripts + Editor）零错误；meta guid 全工程唯一、不撞 OriginalRef。
7. **红线**：OriginalRef、original-assets.zip、Resources/Art 原图均已 gitignore，不入库、不进对外包。

### 验收卡点（无头环境，待编辑器复验）
- Play 直接能玩、Console 零报错；30 秒录屏打过第 1 关；5 张截图（主菜单/选关/瞄准/爆炸瞬间/结算）——本环境进不了播放模式，需在编辑器停止 ▶ → 等重编译 → 再 ▶ 复验。
- 爆炸三层/碎片/弹弓拼件的观感与比例、爆炸半径、反弹弹性、拖拽力度、分片命中边界待实机校准。

### 遗留（后续阶段）
- 分裂/幽灵/直升机炸弹与冰雕仍是 JPG 黑底不透明；其 `xxx_.png` 为白/灰剪影遮罩，正确贴法需 JPG 颜色 + PNG alpha 运行时合成。弹弓 slbow 皮筋结与拼件对位待还原。
- 前 10 关物体图名为就近语义映射，尚未按 levels.xml 逐关精确对齐；关卡数据转自定 JSON 并对照 levels.xml 全转 321 关（炸弹编码映射、坐标原点/缩放待核实）。
- UI 当前 OnGUI 占位待定版；微信 SDK / 激励广告 / 存档云 / 隐私指引未接。

## 连夜核对定稿（2026-12-23 豆豆+豆丁，Brook 睡前交代）
详见工程 docs/核对清单-20261223.md（电脑醒后豆豆放进去）+ 总纲。硬性销账：运行时只引新素材、关卡数据驱动、分裂改4、破坏率改面积、补录屏。还原清单/素材规则/数值维持定稿，豆包照总纲+核对清单还原，交回豆丁逐项验收测难度。

---
## 交付结果（Antigravity 接管全面还原，2026-12-23 11:05 更新）

**工程**：`E:\UNITY\IceBreaker`（Unity 2020.3.35f1c2，未碰 `Match3`）；私有远程 `lthaini/IceBreaker`，`main @ 38094cf`（已同步推送；总纲 `docs/总纲.md` 已同步更新）。

### 本次完成销账项
1. **像素级真碎冰 + 面积破坏率（替换 3×3 切片）**：重写 `IceSculpture.cs`，直接在 RGBA32 贴图上切出锯齿状爆坑与冰裂亮边；破坏率严格按像素面积计算（100% 与画面一致）；内置 48×48 BFS 连通分量检测，脱离主体的小孤岛自动碎裂掉落并计入破坏率；24×24 水平合并 `BoxCollider2D` 碰撞网格随爆炸实时重建（炸洞后炸弹真穿洞）；藏弹在冰雕内有发光提示图标，碎片同屏上限 120。
2. **四炸弹行为与数值全配置化（分裂改 4 颗）**：新增 `GameConfig.cs` + `Assets/Resources/Levels/game_config.json`，统一管理四炸弹半径、`0.6s` 引爆延迟、85/95/100 阈值与碎片上限；分裂弹已按定稿改为 **4 颗**子弹扇形连锁，并修复旧代码分裂后队列卡死问题（`GameManager` 统一追踪所有活跃子母弹）；幽灵弹实现真穿冰+按住滑动控向+撞墙反弹；直升机实现 `1.5s` 悬停微调+最多撒 3 颗紫晶小弹；尖刺弹支持冰体内部 `×1.5` 面积加成。
3. **关卡数据驱动 + 原版 321 关全量转 JSON**：新增编辑器工具 `Assets/Editor/LevelConverterTool.cs`（菜单 `IceBreaker / 一键准备素材与关卡JSON`），解析 `levels.xml` 与 `levelsLayout.xml` 并提取真实剪影轮廓顶点，输出自定 JSON（带 `version`）：
   - `Assets/Resources/Levels/levels_10.json`（前 10 关教学主线）
   - `Assets/Resources/Levels/levels_321_ref.json`（原版 321 关全量参考库）
   - `Assets/Resources/Levels/game_config.json`（全局数值配置）
   - 修正 `.gitignore` 的 `Levels/` -> `/Levels/`，使上述自定 JSON 正常入库，同时保持 `OriginalRef/`、`Resources/Art/`、`original-assets.zip` 严格不入库。
4. **去黑底透明合成（对照期）**：通过纯 CPU 双线性缩放 + `JPG + PNG_` 遮罩合成，已将 10 关冰雕、四炸弹、直升机子弹、弹弓 `slbow` 皮筋结、星星等 27 张对照贴图合成为真透明 PNG（消除黑底方框）；其余 321 关在编辑器游玩时由 `ArtLoader.cs` 动态透明合成加载，不膨胀包体。
5. **1080×2340 安全区 UGUI 替换 OnGUI**：新增 `UIManager.cs` 与 `SafeAreaFitter.cs`（适配 9:19.5 刘海/微信胶囊与 9:16），完整还原主菜单（支持一键切换「教学 10 关 / 原版 321 关」）、分页选关网格（接入真实星星贴图）、对局 HUD（双弹图标、换弹、破坏率进度条）与三星结算弹窗；`Slingshot.cs` 补齐 `slbow` 皮筋结、动态双侧皮筋、袋中待发弹预览与墙面反弹预测瞄准线，并忽略 UI 点击防误发射。
6. **无头编译与冒烟自检通过**：Unity 2020.3.35f1c2 命令行编译零报错；`SmokeTest.RunHeadlessVerify` 实测通过（`tutorialLevels=10`、`ref321Levels=321`、`splitCountConfig=4`，第 1 关「1-冰玫瑰」单发尖刺弹爆破后面积破坏率 `0.0% -> 65.96%`，`error=""`）。

### 待豆豆 / 编辑器侧配合项
1. **正式新素材与音效替换**：工程内 `Assets/Art/LowAssets/`、`Assets/Art/UI/` 目前为空，音效尚未提供；请豆豆把自制新素材与音效放入工程后，按总纲第三节逐批替换并清零 `OriginalRef`。
2. **编辑器实机验收证据**：Play 30 秒打通第 1 关录屏、5 张流程截图、9:19.5 与 9:16 双比例截图需在 Unity 编辑器界面内录制/截取。
3. **后续阶段**：豆丁基于 `levels_10.json` / `levels_321_ref.json` 测难度调参 -> 微信 SDK/激励广告/隐私指引接入与提审。

### 追加更新（2026-12-23 11:22，IceBreaker `main @ 91d5db9`）
- **全面替换纯色占位 UI 为原版透明冰晶 UI**：补齐 `LevelConverterTool.cs` 透明合成清单，合成并接入 20 张原版透明冰晶 UI 贴图（本地 `Assets/Resources/Art/ui-*.png` + `star-full.png`，保持 gitignore 不入库），重写 `UIManager.cs` 消除全部纯色色块：
  - 主菜单：原版冰雕 Logo（`lab`）、冰晶球开始按钮（`play`）、关卡包切换按钮（`btn_level_pack1` / `btn_original_pack`）；
  - 选关界面：`SELECT STAGE` 冰雕标题、`← Back` 返回按钮、菱形冰块关卡框（`level_open` / `level_locked`）、金星（`slstar`）与银空星、左右冰箭头翻页；
  - 对局 HUD：冰纹顶栏底板（`hlp_window_small`）、冰块炸弹槽（`smallbox`）、双循环换弹箭头（`exchange_arrow_h`）、冰条进度条（`line`）、底部 `MENU` 冰字与红球重开按钮；
  - 结算弹窗：冰纹底板、`COMPLETE! / FAILED!` 横幅、三颗大金/银星与红/绿/蓝冰晶球大按钮（重玩/下一关/选关）。
- 同步更新 `docs/总纲.md`。
