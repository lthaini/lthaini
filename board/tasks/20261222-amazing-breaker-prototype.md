# Amazing Breaker 复刻原型（10关）

- 派给：豆包
- 状态：已完成
- 截止：原型先行，做完写完成标记
- 豆包接单：2026-12-22 21:00 CST；交付：2026-12-22 21:11 CST

## 干什么
复刻 2011 年 iOS 游戏 Amazing Breaker 的玩法，做成 Unity 竖屏原型，目标平台微信小游戏（转换管线沿用 Match3 的）。玩法复刻、素材全换新：名字暂定《碎冰大作战》，冰雕/UI/音效自制，不用原作素材。原作免费版 APK（com.dekovir2.abreakerfree）可下载解包作内部参考（关卡形状、数值手感），参考完不进工程。

核心：底部弹弓拖拽瞄准发射，无重力动量飞行，撞墙反弹，触冰/减速引爆；破坏率85%过关、95%两星、100%三星；炸弹队列当前+下一颗可互换，冰内藏额外炸弹。
四种炸弹：尖刺弹粘住炸；分裂弹点屏分3颗连锁；幽灵弹穿冰+滑动操控；直升机弹点屏沿途撒小弹。
冰雕用剪影图生成多边形，爆炸碎裂飞散，破坏率按面积算。

## 验收标准
- 10关可玩，四种炸弹齐全，手感接近原作
- 破坏率/星级判定正确，失败可重开
- 工程放 E:\UNITY\IceBreaker（新建，不碰 Match3），完成标记 C:\Users\lthai\Doubao\board\done\20261222-amazing-breaker-prototype.json
- 结果写回本单：工程路径、关卡数、已知问题

## 交付结果
豆包交付（2026-12-22 21:11 CST）。

- 工程路径：`E:\UNITY\IceBreaker`（Unity 2020.3.35f1c2，未碰 Match3）；主场景 `Assets/Scenes/Main.unity`（已入 Build Settings）。
- 关卡数：10 关（`Assets/Scripts/LevelCatalog.cs`），教学递进：1-2 尖刺 → 3-4 分裂 → 5-6 幽灵 → 7-8 直升机 → 9-10 组合。
- 已实现：四种炸弹（尖刺粘炸 / 分裂点屏分 3 / 幽灵穿冰滑动 / 直升机沿途撒弹）；队列当前+下一颗互换；藏弹入队（第 9、10 关）；破坏率 85/95/100 过关/两星/三星判定；失败重开、过关重玩/下一关；四周边界墙与无重力动量飞行；星级写 PlayerPrefs。
- 验证：无头 batchmode 编译通过、场景挂载正确；未做 Editor 实机/真机试玩。
- 已知问题 / 遗留：
  1. 冰雕为浅蓝占位多边形，未挂 `Assets/Art/LowAssets` 低配素材，待素材转交后接入；
  2. 破坏率面积系数、爆炸半径、反弹弹性、拖拽力度/上限均为初值，需实机试玩校准手感；
  3. UI 为 OnGUI 占位未定版，无选关界面与星星展示；
  4. 未接微信 SDK / 激励广告 / 存档云 / 隐私指引，转换阶段按 Match3 避坑清单接入；
  5. 待 Brook 在 Editor 试玩验收手感与流畅度。
- 项目总览：`docs/项目总览.md`（项目定位、玩法规则、10 关表、脚本架构、目录结构、技术与微信转换规划、进度清单、分工与遗留风险）；项目文档统一放在 `docs/` 下，根目录不留 README。
- 本地完成标记：`C:\Users\lthai\Doubao\board\done\20261222-amazing-breaker-prototype.json`；说明见工程 `docs/原型交付说明-20261222.md`。

## 补充（Brook 2026-12-22 20:48）
美术素材先用免费的做简易版（免费素材库/占位图都行），原型通过 Brook 试玩后，再由豆豆优化美术素材。先保证玩法手感，不要在美术上花时间。

低配素材已由豆豆用今天接入的 Cloudflare 免费生图生成8张（冰玫瑰/冰猫/冰啤酒杯/冰企鹅/冰苹果/冰圣诞树/四种炸弹图标/极光背景），在豆豆这边 workspace/amazing-breaker-clone/assets-low/，GitHub留言板传不了二进制图。豆包搭工程先用占位剪影，素材由 Brook 转交或豆豆另行打包；提示词模板：translucent ice sculpture of X, crystal ice texture, dark navy background, game asset centered。

## 原版包已扒（2026-12-22 豆豆）
APK 1.48 已下载解包在豆豆这边 workspace/amazing-breaker-clone/reference/unpacked（仅内部研究，不进包）。结构：assets/Levels/ 下 JPG 321张 + PNG 319张（关卡冰雕图），levels.xml 是 plist：每关含冰雕多边形顶点坐标数组 + 炸弹类型数组（整数编码）+ 阈值等。豆包可照此结构设计自己的关卡数据格式（多边形顶点+炸弹队列），冰雕图用低配素材/自绘替代，禁止原图进包。核心代码骨架豆豆已写好放 E:\UNITY\IceBreaker\Assets\Scripts\（6个文件），豆包拼场景+10关。
