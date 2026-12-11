# 特殊画风与形态

适用于提取画风、迁移画风或加强指定效果。以下条目是分析参考，不要求全部写入提示词。严格分开画风与人物内容：线条、笔触、铺色、色彩光影、边缘和表面质感写入画风段；头身比例、五官布局、身体结构、具体剪影和部件设计写入人物段。除非用户明确要求迁移人物形态，不因其出现在画风参考图中就复制。最终只选对当前任务影响最大的整体规律，用专业术语简洁表达，避免逐个部件指定画法。

## 造型与剪影

- **Q 版 / Chibi。** Q版比例属于人物造型控制。用户明确要求 Q 版、或人物参考明确提供该比例时，才在人物段写头身、脸宽、下巴、眼睛位置及手脚尺度；画风段另写线条、铺色和阴影如何表现这些形体。不要仅因为画风参考是 Q 版，就默认改变新角色的头身比例。 [MediBang Paint · Let’s Draw Chibi-Characters’ Facial Expressions](https://medibangpaint.com/en/use/2021/11/how-to-draw-a-deformed-characters-facial-expression/)
- **漫画式夸张与挤压拉伸。** 按参考判断哪里被压扁或拉长、朝哪个方向，以及状态怎样沿着动作线延续。写清指向、承重、接触点和相邻形体的变化。若参考图只有镜头透视缩短，按实际透视和前后遮挡写。 [Animation Mentor · Squash and Stretch](https://www.animationmentor.com/blog/squash-and-stretch-the-12-basic-principles-of-animation/)
- **几何化与剪影夸张。** 找出轮廓在重复圆弧、尖楔、方块还是折线，以及大小、方向、疏密如何变化。把这种概括用在脸、衣服、附属结构等关键大形，写清剪影和肢体间的留空。 [Getty · Understanding Formal Analysis](https://www.getty.edu/education/teachers/building_lessons/formal_analysis2.html)
- **非人形与混合形态。** 对兽化、拟人化、变形或拟物形态，先写躯干与头的主要连接、关键关节的朝向、支撑点和剪影。对照角色图确认角、耳、翼、尾或多肢的数量、长短、连接位置与遮挡。按参考确定拟人程度，保留在本次视角可辨认的结构。

## 配色、光照与光学效果

- **高饱和炫彩。** 写最大色面和最强的强调色各占哪里，颜色在相邻色块间怎样交接，是否有重复的色序。把高饱和区域约束在参照位置，写清周围托住它的明暗和低饱和底色。 [James Gurney · The Shapes of Color Schemes](https://gurneyjourney.blogspot.com/2008/02/shapes-of-color-schemes.html)
- **全图色偏与分区偏色。** 先看中性色和多个不同固有色的区域是否同向偏色，再分别观察亮部、中间调和暗部。写清偏向、强弱、覆盖范围、相对冷暖，以及辨识色在不同亮度下仍清楚的区间。若只在暗部偏紫，按遮挡和受光写出哪些暗面带紫。 [GIMP · Color Balance](https://docs.gimp.org/3.0/en/gimp-tool-color-balance.html)
- **有限配色、双色与粉彩配色。** 写出主色、阴影和点色之间的面积、明度和饱和度关系。双色画面写清高低明度如何由两色承担。浅粉彩画面写清大亮面和淡色转折的差距，以及深线或亮点的位置。 [James Gurney · The Shapes of Color Schemes](https://gurneyjourney.blogspot.com/2008/02/shapes-of-color-schemes.html)
- **彩色灯光与霓虹辉光。** 先定位主光、侧光或背光。概括彩色受光的方向、强度与覆盖范围，让提示词按目标人物的实际朝向呈现受光。存在发光时写亮芯、外侧光晕和附近染色的大致范围、宽度、衰减与亮暗对比，不预设参考人物的具体受光部位。 [GIMP · Bloom](https://docs.gimp.org/3.0/en/gimp-filter-bloom.html)
- **虹彩、珠光与镭射质感。** 确认变色带贴着哪片表面或哪条反光，写清它沿曲面、折面或斜边变化的色序、宽窄和亮度。若参考图只在斜边显色，保留正面相对稳定的主色。 [Khronos · KHR_materials_iridescence](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_iridescence)
- **色散与彩边。** 明确彩边偏离轮廓的方向、颜色组合、间距与连续程度。观察它集中在高反差外缘、画角还是局部叠印处。参考图有连续的渐变时，把变色宽度与轮廓关系写清。
- **明暗对比与舞台式打光。** 写最亮的面在哪里、暗部连成哪些大形、物体朝向光源时哪里才有轮廓亮边。用遮挡、投影和背景明度维持亮暗分组，反差强度以参考图为准。 [Tate · Chiaroscuro](https://www.tate.org.uk/art/art-terms/c/chiaroscuro)

## 绘画媒介与铺色

- **赛璐璐上色 / 动画色块。** 看亮暗大致分几层、投影边界总体偏硬还是局部软化，以及轮廓线和高光的整体规律。把这套铺色与边缘方式概括写入画风段，不逐一列举头发、脸和衣褶的局部投影。
- **透明水彩。** 观察亮区是露白还是淡染，相邻洗色如何叠出深浅，边缘哪里洇开、哪里干净收住。把纸白、颜料积边、干刷痕写在可见的部位。 [Tate · Watercolour](https://www.tate.org.uk/art/art-terms/w/watercolour)
- **水墨与写意淡彩。** 写墨色由浓到淡的分布、墨痕的起落方向、湿边扩散或枯笔断纹的位置。用浓墨与留白组织大形，根据参考说明少量设色落在哪里、边缘怎样与墨层相接。 [Tate · Ink](https://www.tate.org.uk/art/art-terms/i/ink)
- **水粉与不透明铺色。** 从覆盖性找线索。写哪几块哑光大色面互相盖叠，浅色如何压在已铺底色上，何处露出笔边或留有不均匀的底层。 [Tate · Gouache](https://www.tate.org.uk/art/art-terms/g/gouache)
- **油画厚涂。** 关注哪些笔痕有可见的厚度和起伏，宽笔和短笔各在哪些形体上沿转面铺叠，暗部是否相对平整。一并描述轮廓哪里用笔触松开、哪里因交叠而利落。 [Tate · Impasto](https://www.tate.org.uk/art/art-terms/i/impasto)
- **粉彩与干性笔触。** 看颗粒落在亮面还是阴影，色粉在纸纹上留下的断续边在哪里，层与层是干擦并置还是轻轻揉合。 [Tate · Pastel](https://www.tate.org.uk/art/art-terms/p/pastel)
- **铅笔、炭笔与排线。** 写线条的深浅、压力和走向。亮面留出纸白，暗部依参考用同向线、交叉排线或擦开的灰面塑形。指出最密的排线怎样绕着主要体面转折。

## 图形、漫画与印刷质感

- **平面矢量与极简图形。** 用干净的几何轮廓、连续的纯色面与交叠关系组织画面。按参考写清线宽、圆角或尖角的重复规律，以及形体内部保留哪些可辨构造。
- **像素画。** 用可见像素阶梯描述斜线和轮廓转折。写清颜色如何归成成簇的像素块、相似区域共用的有限色阶、明暗交界是否用交错像素过渡。能从参考辨认网格或精确画幅时再写具体数值。 [Derek Yu · Pixel Art Basics](https://derekyu.com/makegames/pixelart.html)
- **黑白漫画网点与半色调印刷。** 写实黑、留白和网点各放在哪里，圆点的大小、疏密、规则方向以及是否有渐变。让网点沿着同一套明暗结构落在参考位置，保留焦点的轮廓和表情。 [GIMP · Newsprint](https://docs.gimp.org/3.0/en/gimp-filter-newsprint.html)
- **Risograph 孔版印刷质感。** 观察每层专色的覆盖、边缘和墨粒，以及重叠处呈现的综合色。参考图有套印偏移时写清哪一层往哪个方向偏、偏移集中在哪些边。 [RISOTTO Studio · What Is Risograph Printing?](https://risottostudio.com/pages/what-is-risograph-printing)
- **木刻与油毡版画。** 先写印墨大黑块和纸面留白，再写细长缺口、粗糙刀边、平行刻痕怎样在暗面中走向。多色版画观察分版轮廓和可见的套印关系。 [Tate · Linocut](https://www.tate.org.uk/art/art-terms/l/linocut)
- **剪纸与层叠拼贴。** 用片状剪影和清楚的叠放关系塑造图形。描述剪边是平滑、齿状还是有撕裂纤维，哪些层缘的窄影或纸纹可见。 [Tate · Henri Matisse: The Cut-Outs](https://www.tate.org.uk/whats-on/tate-modern/henri-matisse-cut-outs)
- **复古漫画与印刷磨损。** 逐项核对暗部线网、偏黄纸底、低反差褪色、墨迹颗粒、色版错位的位置与强度。把老化纹理写到看得见的范围，并交代什么小形应保持清晰。

## 三维、材质与定格质感

- **低多边形。** 以可见三角面和折面搭出头、躯干与附属物。说明折面尺度、同向面片怎样归入亮暗、轮廓在何处呈直线或棱角。
- **三维卡通 / Toon 渲染。** 写清整体体积感、受光带的数量和边界、轮廓线的变化，以及平滑反光的总体特征。画风段概括共同的渲染规律，人物段再决定各部分的形态和受光朝向。
- **黏土定格与实体小模型。** 看边角是否软钝、接合缝是否外露、哑光表面的受光是否宽软。参考图确有指印、刻痕或微小不平时，写清它们集中在哪些表面。
- **玻璃、树脂或金属的三维质感。** 观察反光的宽窄、亮度、边缘、透明程度及是否看得见背后形体。沿着同一光源和视角写反光怎样绕过曲面、在哪个转折截断，以及不同表面在哪些可见条件下改变反光。 [Khronos · glTF Metallic-Roughness Material](https://github.com/KhronosGroup/glTF/blob/main/specification/2.0/Specification.adoc#metallic-roughness-material)

## 写进提示词的示例

- **Q 版胸像。** 人物段写头宽相对肩宽、脸部比例与五官位置，并按人物设定保留瞳色、耳朵和挂饰。画风段独立写粗平的上睑线、简洁的圆润线条和少层次的阴影色块。不从画风参考自动沿用歪头、手势或饰品。
- **紫偏色与青色侧光。** 画风段写亮部偏奶白和浅金、中间调微暖、背光整体偏灰紫。窄青色侧光从画面右后方切入，在朝向光源的外缘形成冷色亮边，明暗层级保持清楚。具体受光表面服从人物姿势与材质设定。
- **局部虹彩与整体干净铺色。** 画风段概括虹彩沿斜向表面由青过渡到紫、正面减淡，边界柔和而范围克制。整体仍以干净的大色块和统一的明暗关系呈现；具体由人物段决定哪些表面具有虹彩质感。
