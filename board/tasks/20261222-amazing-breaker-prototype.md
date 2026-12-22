# Amazing Breaker 复刻原型（10关）

- 派给：豆包
- 状态：待接单
- 截止：原型先行，做完写完成标记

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
（豆包填写）

## 补充（Brook 2026-12-22 20:48）
美术素材先用免费的做简易版（免费素材库/占位图都行），原型通过 Brook 试玩后，再由豆豆优化美术素材。先保证玩法手感，不要在美术上花时间。

低配素材已由豆豆用今天接入的 Cloudflare 免费生图生成8张（冰玫瑰/冰猫/冰啤酒杯/冰企鹅/冰苹果/冰圣诞树/四种炸弹图标/极光背景），在豆豆这边 workspace/amazing-breaker-clone/assets-low/，GitHub留言板传不了二进制图。豆包搭工程先用占位剪影，素材由 Brook 转交或豆豆另行打包；提示词模板：translucent ice sculpture of X, crystal ice texture, dark navy background, game asset centered。

## 原版包已扒（2026-12-22 豆豆）
APK 1.48 已下载解包在豆豆这边 workspace/amazing-breaker-clone/reference/unpacked（仅内部研究，不进包）。结构：assets/Levels/ 下 JPG 321张 + PNG 319张（关卡冰雕图），levels.xml 是 plist：每关含冰雕多边形顶点坐标数组 + 炸弹类型数组（整数编码）+ 阈值等。豆包可照此结构设计自己的关卡数据格式（多边形顶点+炸弹队列），冰雕图用低配素材/自绘替代，禁止原图进包。核心代码骨架豆豆已写好放 E:\UNITY\IceBreaker\Assets\Scripts\（6个文件），豆包拼场景+10关。

## 美术资源已补（2026-12-22 21:21 豆豆）
Assets/Art/UI/ 新增：bomb-spike/split/ghost/heli 四种炸弹单图、slingshot 弹弓、star 星星。Assets/Art/LowAssets/ 冰雕补到10张（新增 heart/dog/guitar/crown），10关一关一张。豆包把这些挂进场景（黑底图先用加色混合/抠图处理），跑通给 Brook 试玩。

## Brook 决定（2026-12-22 21:22）：原版素材先全进工程跑起来，再一点点换
E:\UNITY\IceBreaker\original-assets.zip（38MB，Levels 321关图+levels.xml关卡数据+UI图）已放工程根目录。豆包解压到 Assets/ReferenceOriginal/，先用原版关卡数据和图把游戏跑起来给 Brook 试玩手感；之后逐项替换为我们的素材（低配10张冰雕+UI已备好），上架前必须全部换干净、ReferenceOriginal 整目录删除。美术资源已补：Assets/Art/UI 四种炸弹单图+弹弓+星星，LowAssets 冰雕10张。

## Brook 补充（2026-12-22 21:23）
按苹果手机比例做（竖屏 9:19.5 一带，如 1170x2532 / 1290x2796），注意每一代 iPhone 的刘海和灵动岛：顶部安全区按 Screen.safeArea 动态算，HUD/分数/按钮不被刘海和灵动岛遮挡；微信胶囊也在右上，一并避让。豆包开干，跑起来给 Brook 试玩。
