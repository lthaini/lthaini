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
