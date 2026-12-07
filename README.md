# 宁波大学主校区 3D 微缩模型

可直接在浏览器中旋转、缩放和查看的宁波大学主校区（不含梅山校区）三维微缩模型，并支持进入校园操控小人步行参观。

## 在线浏览

**在线体验：** <https://xltxl.github.io/ningbo-university-campus-maquette/>

- 交互式模型：`index.html`
- GLB 下载：[model.glb](./model.glb)
- 总览图：[screenshots/overview.png](./screenshots/overview.png)

![宁波大学主校区模型总览](./screenshots/overview.png)

![电脑端校园参观模式](./screenshots/visit-mode-desktop.png)

![手机端操控与虚拟摇杆](./screenshots/visit-mode-mobile.png)

![校园快速传送点](./screenshots/visit-mode-teleports.png)

![实体桥面与桥梁通行碰撞](./screenshots/visit-mode-bridge.png)

![宁波大学站高架站模型](./screenshots/metro-station-model.png)

![北校区南门](./screenshots/north-campus-south-gate.png)

![北校区北门](./screenshots/north-campus-north-gate.png)

![北区学生公寓入口连接](./screenshots/north-residence-gate.png)

![北区学生公寓](./screenshots/north-residence-model.png)

![北校区建筑底图核对](./screenshots/north-campus-audit.png)

![第一餐厅独立模型](./screenshots/first-dining-model.png)

![宁大步行街](./screenshots/ningda-pedestrian-street.png)

![忻元甫活动中心](./screenshots/xinyuanfu-activity-center.png)

![体育中心平屋面](./screenshots/sports-center-flat-roof.png)

![周亦卿综合体育馆平屋面](./screenshots/zhou-gymnasium-flat-roof.png)

![第一餐厅西侧入口](./screenshots/first-dining-west-entrance.png)

![西区餐厅独立立面](./screenshots/west-dining-model.png)

![北区第五餐厅](./screenshots/fifth-dining-model.png)

![云创与宾馆之间的沿河风华路](./screenshots/fenghua-road-river.png)

![云创入口门架朝向](./screenshots/yunchuang-gate-orientation.png)

![黄庆苗楼地面修复](./screenshots/hqm-ground-fixed.png)

![西区大门通行修复](./screenshots/west-campus-gate-accessible.png)

## 模型特色

- 新增单人校园参观模式：点击“进入参观”后可操控小人沿校园步行，支持建筑、围墙、树木与水域碰撞。
- 电脑端支持 `WASD`/方向键移动、`Shift` 跑步、`Space` 跳跃、鼠标拖动转向、滚轮调整距离和 `Esc` 退出。
- 手机端提供虚拟摇杆、触摸转向、双指缩放和独立跳跃按钮；同一页面自动适配桌面与移动布局。
- 提供南天门、大草坪、两座图书馆、包氏/包玉书教学楼、林杏琴会堂、潘艺楼、东西区运动场、西区大门、北校区南门/北门、北区学生公寓、宁大步行街、忻元甫活动中心、宁波大学站、云创小镇和学校北门等 20 个传送点。
- 单人版本使用 MeshWalk 的胶囊角色碰撞控制器（MIT License），碰撞世界包含 275 栋实体建筑、1543 段校园边界、957 段球场围网、914 株树木和 18 处水域。
- 传送点增加建筑与水域内点判定：不会再落入教学楼内部；角色若因调试或异常进入建筑，也会被碰撞系统完整推出。
- 道路穿水处自动生成 13 座实体桥，包含桥板、侧梁、桥墩、桥栏和两岸引道；水岸碰撞在桥头准确断开，桥面可正常步行，桥外水面仍不可进入。
- 西区大门、北校区南门和北校区北门的碰撞洞口会投影到实际校园围栏交点，不再因门模型位于围栏内侧而留下整面空气墙。
- 北校区北门前庭缩减到 7 米深，停止覆盖毓秀路；新增“北区学生公寓南门”，把毓秀路、宿舍内部环路和宿舍区步行系统真正连通。
- 北区学生公寓补齐楼栋入口、玻璃楼梯间、逐层阳台栏杆、空调机位、入口雨棚和屋顶水箱，并增加独立传送点。
- 全校建筑按 Astra × NBU 的 199 组 OSM 轮廓重新核对：以“轮廓中心 + 面积”匹配，而不是只按可能变化的 OSM ID 套名称；4 组缺失轮廓从参考底图补回，125 个重复或未核实的通用 Overture 体块已移除。
- 第一餐厅、西区餐厅和北区第五餐厅改用独立三层餐饮建筑模型，四面加入窗带、竖向构件、入口雨棚、屋面天窗和厨房排风；第五餐厅按毓秀路 488 号的实际位置补回并加入地图标注。
- 新建北区宁大步行街模型：沿 364 米步行轴线布置 32 个沿街店铺单元，增加连续铺装、中央色带、店面玻璃、二层窗带、招牌雨棚、路灯、花箱、座椅、南北入口门架和独立碰撞体。
- 忻元甫楼按北校区两座体育场馆之间的实际活动中心重建，采用平屋顶、白色立面肋、连续玻璃窗带、双高门厅、内部庭院和运动场馆标识；篮球馆、羽毛球馆、乒乓球馆功能通过屋顶采光带与门厅信息完整表达。
- 体育中心和周亦卿综合体育馆取消扁平椭球圆顶，改为带女儿墙、采光带、屋面板和通风设备的平屋面；周亦卿馆保留低层附馆与白色平行屋面构件。
- 第一餐厅主入口从自动选择的长边移至西侧内部道路，入口雨棚、台阶和主立面标识同步调整。
- 补回云创 1986 与宁波大学宾馆之间的完整“风华路928弄”沿河路段，并增加临水石质栏杆，使道路与东侧河道同时可见。
- 风华路928弄明确标记为“校外”，不再作为校园内部地面分区；云创 1986 入口门架移至步行街轴线上，并按街道方向旋转。
- 重做黄庆苗楼南侧景观轴线：将原来延伸到建筑下方的大块铺装拆成北侧步道和南侧入口广场，清除覆盖草坪和建筑的巨大贴图。
- 宁波大学站按轨道交通 2 号线高架站重建，包含双线轨道、混凝土桥墩、两侧站台、银灰拱形站棚、玻璃屏蔽门、A/B 出入口、蓝色线路标识和停站列车，替换原来的普通楼房模型。
- 主校区、北校区与北区学生公寓，不含梅山校区。
- 南天门为主校门，门楼坐南朝北，北面接 44 级红砖大踏步。
- 商学院定位在包玉书科学楼 11 号楼，MBA 教育中心位于 11 号楼 502 室。
- 甬江按 OpenStreetMap 河道中心线及 300 米标注河宽重建，包含西侧入水、南侧河湾和东南回折，配石质驳岸、滨江步道、栏杆与动态水面。
- 校园外轮廓采用石质墙基和金属围栏，并在各入口处保留门洞。
- 分层的草地、林地、道路、广场、水系与塑胶跑道材质，增加法线纹理、粗糙度和宏尺度色差。
- 南天门补充窗楣窗台、转角壁柱、檐下托架、门洞石框、铜色壁灯和屋脊饰件。
- 静态小构件按材质自动合批，阴影贴图只计算一次，桌面与移动端分别限制像素比。
- 建筑名称、道路要素与七处重点建筑／构筑物的独立几何同步参考项目 **Astra × NBU** 的 2026 年 9 月 OSM 快照和照片研究；两套局部坐标已按经纬度切线平面精确换算。
- 9 种建筑立面样式与 4 类屋面材质；包氏教学楼群、包玉刚图书馆及多栋老教学楼采用红砖立面，安中大楼采用玻璃幕墙，实验楼采用百叶和金属面板。
- 立面使用颜色贴图、法线贴图、粗糙度贴图和独立 UV 偏移，玻璃与金属还会反射程序化天空环境。
- 地表采用 1024 像素程序纹理，并叠加宏尺度植被色差、割草纹、花点和多尺度法线细节。
- 李兴贵篮球场按 6 片场地、12 个篮架独立建模，场地采用真实南北向长轴和 3 列 × 2 排布局，列间及两排之间保留铺装通道。
- 东区运动场西侧按实际顺序重建：李兴贵篮球场 6 片，往北为室外排球场 4 片，再往北为网球场 2 片。
- 东区运动场道路依据 2025 校园图重新核对：补齐操场东侧南北向环路和操场南侧东西向连接道路；西侧步行路在司令台处结束，不贯穿跑道或球场。
- 网球和排球场地均沿南北长轴布置，包含完整场线、球网、网柱、网球单双打线、排球进攻线和围网。
- 东区司令台包含看台、座椅与指挥台；体育馆采用独立屋面和玻璃门厅。
- 删除东区司令台与跑道之间三处误识别的微型建筑体块，恢复真实开阔通道。
- 校正西区操场周边建筑：将东侧误建为多层楼的狭长体量改为南北向张拉膜风雨跑道，并降低附属用房尺度。
- 移除西区操场旁重复的 OSM 建筑，并将西区餐厅屋顶运动场放回建筑屋面。
- 西区大门采用石质门柱、横向校名匾额、门卫房与绿化；学校北门严格与南天门共用 `x=-11` 中轴线，落在北侧校园边界，并补建连接风华路的接驳道路。
- 云创 1986 青年小镇采用低层商业街区尺度，补充连续玻璃店面、二层窗带、彩色雨棚和立面构件，并加入步行铺装、中央小广场、集市摊位、路灯、座椅与绿化。
- 包玉刚图书馆按南北不同立面重建，包含退进柱廊、拱形门廊、弧形阅览凸窗、四向钟面、南侧非对称翼楼、外置旋梯与屋顶栏杆。
- 真诚图书馆采用两个相接体量，补建五层竖向砖肋、开放与玻璃中庭、锯齿采光天窗、光伏阵列、低层弧形附体、玻璃门厅和南侧阶梯草坡。
- 包氏教学楼群保留 1—6 号楼连体轮廓，加入两处玻璃山墙门厅、横向窗带、连廊与暖砖立面。
- 包玉书科学楼使用 Relation 轮廓和完整内庭院，统一 7—12 号楼教学组团立面；林杏琴会堂按东向主入口重建赭色砖框、折面玻璃、弧墙、双层钢网架和花岗岩台阶。
- 潘天寿艺术楼采用参考项目的地图轮廓、四层高度和暖灰石材立面，重建长条形折转体量与连续窗带。
- 潘艺楼东北侧环形体采用 `relation/21215348` 的完整内外双环轮廓，保留中央露天庭院，并以暖灰大理石质感和深灰屋面替换原来的实心圆柱。
- 道路网络采用参考项目的 302 段 OSM 道路要素，并按类型区分沥青道路、步行道与校园路径；道路、人行道、广场与草坪继续使用增强的分层纹理和世界空间微观色差。

![商学院位置](./screenshots/business-school.png)

![建筑立面多样性](./screenshots/facade-variety.png)

![东区网球与排球场](./screenshots/tennis-volleyball.png)

![东区运动场建筑](./screenshots/east-sports.png)

![西区运动场建筑](./screenshots/west-sports.png)

![东区司令台跑道之间清理](./screenshots/east-track-cleared.png)

![东区运动场道路](./screenshots/east-sports-roads.png)

![西区田径场风雨跑道](./screenshots/west-track-corrected.png)

![李兴贵篮球场内部通道](./screenshots/lixinggui-aisles.png)

![西区大门](./screenshots/west-gate.png)

![学校北门](./screenshots/north-gate.png)

![包玉刚图书馆精修](./screenshots/reference-bao-library.png)

![真诚图书馆精修](./screenshots/reference-sincere-library.png)

![包氏教学楼群精修](./screenshots/reference-package-teaching.png)

![包玉书科学楼精修](./screenshots/reference-yushu-teaching.png)

![林杏琴会堂精修](./screenshots/reference-lin-auditorium.png)

![潘天寿艺术楼与东北侧环形体](./screenshots/reference-pan-arts.png)

![潘艺楼东北侧环形建筑](./screenshots/reference-pan-ring.png)

![参考道路整合总览](./screenshots/reference-campus-top.png)

![云创 1986 青年小镇](./screenshots/yunchuang-1986.png)

![云创街区细部](./screenshots/yunchuang-street.png)

![李兴贵篮球场朝向](./screenshots/basketball-orientation.png)

![真诚图书馆精细模型](./screenshots/sincere-library.png)

![真诚图书馆落地节点](./screenshots/sincere-library-grounding.png)

![地面材质细节](./screenshots/ground-detail.png)

![甬江与南门](./screenshots/yongjiang-river.png)

![校园边界围墙](./screenshots/campus-boundary.png)

## GitHub Pages 发布

1. 在 GitHub 新建一个空仓库，例如 `ningbo-university-campus-maquette`。
2. 将本目录内的全部文件上传到仓库默认分支的根目录。
3. 打开仓库 `Settings → Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. 选择默认分支（通常为 `main`）和根目录 `/`，保存。
6. 等待 GitHub Actions 完成部署后，网站地址通常为：

```text
https://<你的GitHub用户名>.github.io/ningbo-university-campus-maquette/
```

本仓库已经发布在：

```text
https://xltxl.github.io/ningbo-university-campus-maquette/
```

## 本地预览

在本目录运行：

```powershell
python -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 说明

- 校园边界、建筑基底和道路参考 © OpenStreetMap contributors，数据采用 ODbL 1.0。
- 重点建筑、道路快照与建筑名称参考 [Astra × NBU](https://github.com/Kitty-315/ningbo-university-3d) 项目；其 README 明确说明建筑高度、材质及照片推定细节不等同测绘或竣工资料。
- 角色移动、胶囊碰撞和地面贴合使用 [MeshWalk.js](https://github.com/yomotsu/meshwalk) 2.1.0（MIT License）；角色外观、触屏控制、传送点和界面由本项目实现。
- 建筑高度、门窗、屋顶设备与景观细节为微缩模型的艺术化补全，不是测绘或施工依据。
- 本模型用于校园空间展示与交流。
