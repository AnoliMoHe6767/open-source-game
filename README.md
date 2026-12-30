# 《无尽荒野》Endless Wilds

一款在浏览器里直接游玩的开放世界生存游戏：等轴 3D 视角、无限大陆与海洋、昼夜天气、四季般的群系、建造与制作、职业与法术、四大 Boss、天界与冥界、五层地下城，还能与朋友联机。无需安装，打开网页即可开始探索。

**▶ 在线游玩：https://anolimohe6767.github.io/open-source-game/**

当前版本：**3.7.7 · 并层版**（2026-12-29）

3.7.7 并层版（补丁并入阶段8：update 最后两层 40 两界净化/补刷与 41 游泳氧气哨兵并入底层三明治，纯等价重构，顺序与异常语义不变，update 中间件链清零）。3.7.6 探毕版（全系统探针第4批收官：界面/地图/性能/音频/联机/宠物/船深查；自动升极致整画布上传净负横跳、手机竖屏背包截断、快捷栏恒空、横屏标题顶出、宠物累倒永久丢失、驴骡补真骑乘繁殖、琼浆可航行、两界环境音门控等真bug修复；联机协议逻辑层验过、双设备真机未验证）。3.7.5 结构版（结构走动与屋顶真修复：屋顶虚化按结构归属、邻居屋顶不陪虚化，mansion/desertTemple/hall8 出口可走，oldsave 结构移位叠加清理，witchHut 自然生成放宽）。3.7.4 探界版（全系统探针第3批：结构模板/倒塌/掉落、世界生成地理全图、两界隔离/刷怪禁区、天气/云、地下城深查；河流穿村庄/对角断连、两界刷怪落点进流体与双路刷怪、屋顶层绕包装丢材料、两界旧存档天气残留、地下城隐藏房不隐藏、棕榈/仙人掌/珊瑚死生成等真bug修复）。3.7.3 深查版（全系统探针第2批：战斗/Boss/法术/附魔/制作/NPC/死亡深查，骷髅风筝、试炼远程清波、附魔覆盖、新装备耐久0、背包剧透等真bug修复）。3.7.2 真修复版（全系统探针第1批：船搁浅脱困、树木全武器采集、Boss空气墙删除、存档备份轮换、宠物绘制、两界保护吸附绕过、耐久/配方/套利等真bug修复）。3.7.1 精修版（antigravity 改进并入源码）：CSS 后代选择器修复（Boss 过场/技能冷却/职业卡）、glowSprite 同名冲突改名、版本号轮询删除统一 __wildsBuildVer、联机日志转义、辉光排序去 hypot、画布 try/finally 恢复。3.6.14 游泳掉落+传送门禁区：深水格不再被碰撞判为阻挡（此前游泳姿态/氧气在跑但人动不了），浅水/深水/琼浆/冥血四种水体均可移动游泳上岸；结构方块破坏掉落修复——悬空倒塌不再把天界/冥界/主世界模板整座当悬空删掉返还材料（此前拆一块整座消失、背包多出数百材料），破坏前清帧缓存防挖错地面，村庄/两界主线建筑保护不可拆、主世界结构逐层拆逐层掉落、家具/工作站返还补齐；天界/冥界传送门与两界落点半径 10 格刷怪禁区（禁区内不刷怪、普通怪不仇恨不攻击，区外密度与 Boss 主线不变）。3.6.13 屋顶流畅：base/roof 两层烘焙进屋屋顶虚化至 5%、GPU 后处理改极致档专属。3.6.12 性能飞行：冥界宫殿进出修复、进结构分层烘焙。3.6.11 氧气 HUD 读真实值。

3.6.10 两界刷怪/水体紧急修复：根除 3.6.9 刷怪隔离接线失效（IIFE 内 globalThis 包装落空），天界只刷天使系列、冥界只刷阴差/鬼卒/地狱恶鬼，主世界生物（野生宠物/鸡等被动生物/宠物坐骑）零入两界；琼浆琥珀金、冥血鲜红水面波纹可见，落点旁新增琼浆池/冥血池，模板地板不再盖池。3.6.9 村庄与两界主线建筑逐格模板化、深水游泳。3.6.8 地图帧时。3.6.7 两界建筑重做+补丁并入阶段5：天界/冥界装饰与主线建筑逐座重做——柱子柱础柱身柱头成排对齐、横梁连接、分层坡屋顶屋脊檐口、穹顶鼓座，天界石英圣金云石/冥界血魂魂砖骨岩体系，清除遍布异类方块；天界虚空不再填石英陆地；包装212→198、中间件31→12；基准15/15、两轮自检18+13、两界逐座截图。3.6.6 补丁链并入底层阶段4：函数重赋值包装低风险批次 34 处并入底层具名定义（246→212，嵌套 IIFE 作用域不合的 8 段回退保留）；审计深层项修复——结构选址逐格校验、结构保留区按查询坐标确定性计算（不再随玩家位置变化）、自然方块邻格支撑须同层；基准 15/15、两轮自检 18+13、世界审计违规 0，画面手感不变。3.6.5 手机畅玩版：砍树树种/挖矿矿斑全程固定不交替；深水区不生成浅水植物、物件与真实群系兼容（扫描违规=0）；海草海带珊瑚采后再生冷却、结构宝箱迁移不复活防重复领取；技能栏定宽不压缩、横屏 Boss 追踪恢复、60Hz 画质可升回、区块预取随视口扩大无未加载边缘；死亡重生补发职业起始武器、营火/木墙/石墙入制作面板、村庄方向提示不被选职业吞掉；进屋虚化加深+室内补光更清晰。3.6.4 补丁链并入底层阶段3：render/drawBigMap 绘制层与前置迁移段并入底层，中间件链 61→31 层，基准对照画面不变。3.6.3 补丁链并入底层阶段2：update 纯后置 tick 六段（流体/天象/ECS/结构生成守卫/结构 Boss 技能/进屋虚化）并入基础 update，中间件链 32→26 层，基准对照与两轮自检验证画面手感不变。3.6.2 阶段1：不改变框架内容与画风界面，锁行为基准后把第一批低风险补丁层并入基础模块（HUD 两层、存档钩子），对照验证画面手感不变。3.6.1 结构真实化：修复方块生成错乱（内陆沙滩、红树林/绿洲离水、自然方块孤块压结构、Boss领地群系直贴、河道穿村庄），结构模板整体盖章、材质主辅点缀、真实坡面屋顶（屋檐低屋脊高逐行抬升、山墙瓦行）、NPC/Boss 生成在结构内部、进屋屋顶墙虚化、门口净空、梁柱支撑、占位互斥不重叠，保留旧版细致真实画风与原界面地图按键。

3.6 全结构重构：旧结构（村庄/遗迹/地标、地下城五层、天界神圣王座/炽天使神殿/石英阶梯、冥界血魂宫殿/十殿/忘川桥等主线建筑）与 17 种新结构统一编号打包（主世界 M 包/地下 D 包/天界 H 包/冥界 N 包，共 59 处），全部逐格真实方块构建，不用特效字符冒充；新建 10 种方块（彩虹块/往生石/石英砖/魂砖/骨砖/云砖/栏杆块/雕纹石砖/圣金块/血魂砖，注册 block id 只增不改）。底层统一分层方块模型：地面方块替换地形格本身（同 z 同图层不叠加），地面以上参照村庄等轴斜向逐层累积木叠加（墙/柱/屋顶逐层收分，屋顶同样真实方块），玩家进入结构内部屋顶与遮挡墙平滑虚化至几乎透明（8%），离开恢复，室内探索战斗不受遮挡。每个结构有可探索机关（拉杆暗格，含陷阱与宝藏）、独立小 Boss（专属外观/技能/掉落，死亡冷却刷新）与主题小怪。天界/冥界新结构生成在虚空浮岛上，中间用彩虹桥/往生桥连接（真实方块桥面+栏杆，可通行，坠落规则与两界虚空一致），桥与结构占位统一登记互斥。

3.5 把 3.4 的 17 种结构全部推倒重做：每个结构逐格用实际方块构建（地板/墙/柱/阶梯屋顶/门窗/机关/宝箱都是走 block id 注册表的真实方块，有碰撞、可破坏掉落，不用特效、字符或贴图冒充）；虚拟结构原点方块与占位方块在代码层标记每座结构的原点与完整范围（玩家看不见，测试模式可开线框调试），所有结构生成前按优先级预订占位、包围盒加安全边距互斥不重叠，与村庄/遗迹/地标/Boss 领地/两界固定建筑/玩家建筑冲突时确定性移位或放弃；选址严格按群系/位面命中（沙漠神殿必在沙漠、海底神殿必沉深海、雪屋必在雪原），footprint 加边距清树木装饰不卡模型，海底结构不再被托成草地平台；地下城五层特征同步实际方块化；旧存档结构自动迁移重建（已开宝箱不重复、玩家建筑不覆盖）。

此前 3.4 · 群系过渡与全结构（2026-12-22）：3.4 让世界更连贯、更能逛：群系过渡平滑（气候场双频混排、交界楔形色加深、植被渐变，不再硬切贴边）；新增 17 种结构（女巫小屋、掠夺者前哨站、雪屋、海底神殿、沙漠神殿、丛林神庙、林地府邸、废弃营地、埋藏的宝藏、海底废墟、沉船、废弃传送门、堡垒遗迹、冥界要塞、冥界化石、天界城、天界船），地下城五层各有特征（废弃矿井、古迹废墟、要塞、试炼密室、远古城市），全部结构走 spacing/separation/salt 注册表选址互斥、战利品分级；村庄可交易（15 职业 + 流浪商人、守护者与雪傀儡守村，绿宝石货币，交易等级/库存/需求涨价，NPC 昼夜作息）；海洋活起来（海草海带珊瑚、鱼群、溺尸与守卫者、潜水氧气、船尾迹）；23 种新怪物与 23 种被动生物；云本体恢复可见；角色动作更真实、高度临界阻尼平滑、动作放慢；物品（306 种）与结构（29 种）统一 `wilds:<snake_case>` id 注册表，测试模式带 ID 生成面板。

此前 3.3 · 后续清零（2026-12-22）：

3.3 把此前列为后续的项目做掉：路径追踪式光照（光源采样+地面反照率间接光+接触 AO+软阴影近似，非 RTX 真路径追踪，低画质档自动关）、ECS（粒子/掉落/投射物迁入组件表+系统调度，怪物/NPC/宠物混合注册）、Teardown 物理（拆支撑悬空结构倒塌、爆炸按方块硬度档破坏）、新原木/树叶按树种掉落、建筑蓝图捕获/盖章。

3.2 按 Minecraft 结构/群系生成逻辑学习后改动：村庄样式由群系决定（沙漠砂岩村/雪原雪顶村/针叶云杉村/稀树金合欢村/平原橡木村，材料与地基就地取材）、房屋陈设模板池加权抽取、道路终结件、遗迹结构完整性分档与苔藓随群系湿度、石岸过渡、雪线积雪、地物不压结构。3.1 生成重构：新方块是地形格本身的一部分（同高同图层）、海滩只在海岸、新方块不顶替固定结构地貌、云层漂移平滑。

## 版本亮点（3.5）
- 实际方块结构：17 种结构 + 地下五层特征全部逐格实际方块（分层模板：地板/墙/柱/阶梯屋顶/玻璃窗/门/机关/宝箱），可破坏采集掉落对应方块。
- 虚拟原点/占位方块：代码层标记结构原点（id/坐标/朝向/变体/种子/位面）与完整占位范围，不渲染不碰撞；测试模式可开关线框调试。
- 结构互斥：统一占位注册表，包围盒加边距两两不相交，冲突确定性移位或放弃，不硬叠。
- 选址与清场：群系/位面严格命中，水下结构沉水不托地，footprint 加边距清树木/装饰/自然方块，守卫刷在可达空地。

## 版本亮点（3.4）
- 群系过渡：双频气候场混排 + 交界楔形色加深 + 植被渐变，群系交界自然衔接。
- 全结构：17 种新结构 + 地下城五层特征（废弃矿井/古迹废墟/要塞/试炼密室/远古城市），spacing/separation/salt 注册表、分级战利品。
- 村庄交易：15 职业 + 流浪商人 + 守护者/雪傀儡，绿宝石、交易等级/库存/需求涨价、NPC 作息。
- 海洋：海草/海带/珊瑚、鱼群、溺尸/守卫者、潜水氧气、船尾迹。
- 生物与动作：23 种新怪物、23 种被动生物；云本体可见修复；动作真实化、高度临界阻尼平滑、动作放慢。
- ID 注册表：物品 306 种 / 结构 29 种，`wilds:<snake_case>`（如 `wilds:emerald` #284），测试模式 ID 生成面板。

## 玩法概览

- **无限世界**：种子决定一切的世界生成——多块大陆与海洋交错、岛弧群岛、海峡与半岛、河流从高山流向大海、湖泊与瀑布；沙滩只在海岸、雪山在高纬高海拔、沼泽在低洼近水，地形按真实地理逻辑生成，并可无限向外探索。每局出生点与地形都不同。
- **生存**：采集木材、石头、矿石与浆果，猎鹿、钓鱼、种田；夜晚点起营火抵挡怪物。天气（晴/雨/雷雨/雪/沙尘/雾）真实影响战斗与移动，昼夜有太阳与月亮的光影变化。
- **建造**：智能吸附放置/破坏、拖动连续作业、撤销；房屋、门窗、屋顶、栅栏、箱子、营火与灯，村庄与遗迹散布世界。数十种方块（含红砂岩、陶瓦、玄武岩、紫水晶等自然方块）可在对应群系自然生成并采集。
- **制作与装备**：六级工具与铠甲、弓箭长矛枪械法杖等武器、附魔、药水、图腾；制作台→熔炉→高炉的完整阶梯，未解锁配方不剧透。
- **职业**：战士 / 射手 / 法师开局三选一，各有技能与专属武器线；法师可学习数十种法术。还有隐藏的进阶之路，留待探索。
- **Boss**：四大 Boss 各守一方地形（熔火虫母、泰坦蛮王、极寒巫妖、厄兆法皇），接讨伐任务后挑战；地下城深处与世界尽头还有更强的存在。
- **天界与冥界**：两个独立位面——天界永远白天，太阳悬于炽天使神殿之上，琼浆池回复加速；冥界永远夜晚，月亮照着忘川桥，冥血有毒。两界各有建筑群、守卫与 Boss 阶梯。
- **地下城**：五层独立地下城，矿洞、暗河、熔岩、遗迹、竞技场分区，岩浆河与机关（压力板、箭塔、落石、毒雾、移动墙、拉杆门）遍布，最深处是深渊之主的专属场地。
- **伙伴与坐骑**：驯服宠物、骑马、乘船（木船与钢铁船）；怪物、Boss、NPC 都有寻路 AI。
- **联机**：WebRTC 手动配对，邀请码/回应码即可与朋友同世界游玩。
- **双语**：全游戏中英双语，可在设置中切换。

## 操作

| 操作 | 键盘 | 手机 |
|---|---|---|
| 移动 | WASD | 浮动摇杆 |
| 攻击 / 采集 | 左键 | 点按 |
| 放置 / 破坏 | 先点底部「放置」「破坏」进入模式，再右键 | 点底部按钮后点按 |
| 格挡 | 战斗中右键 | 弧形按钮 |
| 跳跃 / 飞行 | 空格（长按起飞，空中按空格降落） | 跳跃键 |
| 背包 / 制作 | E / C | 底部菜单 |
| 大地图 | M 或点小地图 | 点小地图 |
| 互动 | F | 点按 |
| 上下马 / 船 | K / G | 弧形按钮 |

底部菜单只有四个：放置、破坏、制作、背包。界面极简，不挡视野；游戏不给攻略，未获得的物品不剧透——探索的乐趣留给玩家。

## 版本亮点（3.1）
- 生成重构：新方块不再叠在地形上——旧地形生成时按地理规则把一部分地形格换成新方块材质，那一格本身就是新方块，高度/图层/光照/碰撞与周围地形完全一致，无浮片、无瓷砖网格、无平台厚度。
- 云层去框降透明抬高，漂移连续平滑（加速度上限、相机高度同步），天气切换不突跳。
- 红蘑菇密度大幅下调，草原零星、潮湿林下/沼泽为主；雪地与沙漠之间有苔原/草原过渡带，不再硬贴。

## 版本亮点（3.0）

- 统一方块注册表：100 种方块数字/字符串 id（`wilds:` 前缀），双语名/硬度档/材质槽/自发光，存档与联机走 id，旧存档兼容。
- 方块树：原木方块叠树干、树叶方块拼冠（半透明随风摆动），六树种形态区分；新增 9 种原木/树叶方块。
- 自然方块与地形同一图层同 z 齐平；噪声区域构建（domain warp+峰谷值）绑定地理特性。
- 学习 Elytra 博客地形/体素/物理/渲染/设计知识后重构数据层，完全保留既有全部内容。

## 版本亮点（2.6）

- 去摩尔纹：地面与地图取消格子黑纹，画面干净平滑
- 无限世界：大陆海洋交错分布，可无限探索；出生点随机地形，安全区不再只是草原
- 噪声多取样（fBm / ridged / domain warp / Voronoi）组合，地形更陡峭复杂、过渡更平滑
- 自然装饰细节遍布各群系：野花野草、枯枝落叶、贝壳、冰晶、蘑菇……
- 主世界太阳月亮提供昼夜光影；天界太阳（靠近灼烧）与冥界月亮（靠近中毒）
- 炽天使改在炽天使神殿刷新（击杀两位护法之后）
- 地下城岩浆与更多机关；深渊之主与神之内魇专属场地与生态
- 独特地点可交互：地标不再只是看，可采集、开启、献祭、机关与增益
- 补齐大量自然方块并在对应群系/地下城自然生成

## 本地运行

直接用浏览器打开 `index.html` 即可（自包含单文件）。源码在开发仓库的分类文件包中构建打包。

---

# Endless Wilds

An open-world survival game that runs entirely in your browser: isometric 3D, infinite continents and oceans, day/night and weather, dozens of biomes, building and crafting, classes and spells, four great bosses, Heaven and the Nether, a five-floor dungeon, and co-op multiplayer. No install — just open the page.

**▶ Play online: https://anolimohe6767.github.io/open-source-game/**

Current version: **3.7.7 · Layer Merge Edition** (2026-12-29)

3.7.7 layer merge (patch-merge stage 8: the last two update middleware layers — realm spawn sanitising and the swim oxygen sentinel — merged into the core update sandwich, behaviour-identical refactor, update chain now empty). 3.7.6 probe complete (full-system probe batch 4: UI/map/perf/audio/multiplayer/pets/boats; auto-ultra full-canvas upload oscillation, portrait backpack truncation, empty quick bar, landscape title pushed off-screen, pet KO permanent loss, donkey/mule riding+breeding implemented, ambrosia sailing, realm ambient-audio gating fixed; multiplayer protocol logic verified, two-device play not yet verified). 3.7.5 structure fixes (roof fade scoped to the entered structure, neighbours keep their roofs; mansion/desert temple/hall8 exits walkable; old-save structure overlap cleanup; witch hut generation widened). 3.7.4 realm probe (full-system probe batch 3: structures/collapse/drops, worldgen geography audit, realm spawn isolation and portal safe zones, weather/clouds, dungeon; rivers through the village and diagonal river breaks, realm spawns landing in fluids and dual spawn paths, roof-layer material loss, stale realm weather from old saves, non-hidden dungeon secret rooms, dead palm/cactus/coral generation fixed). 3.7.3 deep probe (full-system probe batch 2: combat/boss/spells/enchants/crafting/NPC/death; skeleton kiting, trial remote-clear, enchant overwrite, zero-durability new gear, backpack spoilers fixed). 3.7.2 true fixes (full-system probe batch 1: boat beaching rescue, tree gathering with all weapons, boss arena wall removed, save backup rotation, pet rendering, realm protection snap bypass, durability/recipe/arbitrage fixes). 3.7.1 refined (antigravity improvements merged into source): CSS descendant-selector fixes (boss intro/skill cooldown/class cards), glowSprite name-collision rename, version polling removed, multiplayer log escaping, glow sort without hypot, canvas try/finally restore. 3.6.14: deep-water tiles no longer block movement (swim pose/oxygen ran but the player could not move); shallow/deep/ambrosia/netherblood all swimmable. Structure break drops fixed — the collapse pass no longer deletes whole Heaven/Nether/main-world templates as 'unsupported' and refunds hundreds of materials; village/realm mainline buildings stay protected, main-world structures drop layer by layer, furniture/station refunds completed. Portal safe zones: no spawns and no mob aggro within 10 tiles of the Heaven/Nether portals and realm landings (density outside and boss mainline unchanged). 3.6.13 roof fade + perf, 3.6.12 palace entry + flight merge, 3.6.11 oxygen HUD.

3.6 rebuilds every structure: legacy structures (villages, ruins, landmarks, five dungeon floors, Heaven/Nether mainline buildings such as the Sacred Throne, Seraph Temple, Quartz Stairs, Ten Halls and Wangchuan Bridge) and the 17 new structures are numbered into four packs (Main M / Dungeon D / Heaven H / Nether N, 59 entries), all built block by block with real blocks — no effects or glyphs. Ten new block types (Rainbow, Rebirth Stone, Quartz Brick, Soul Brick, Bone Brick, Cloud Brick, Railing, Carved Stone, Holy Gold, Bloodsoul Brick) are registered with append-only IDs. A unified layered block model: ground blocks replace the terrain tile itself (same z, same layer, never stacked on top), while everything above ground stacks layer by layer in the village isometric style (walls, pillars, stepped roofs — roofs are real blocks too); entering a structure smoothly fades roof and occluding walls to near-transparent (8%) and restores them on exit, so indoor exploration and combat are unobstructed. Every structure has an explorable mechanism (lever cache with traps and loot), its own mini-boss (unique look, skills and drops, respawns after a cooldown) and themed minions. New Heaven/Nether structures sit on void floating isles connected by Rainbow / Rebirth bridges (real block decks with railings, walkable, same void-fall rules), with bridges registered in the occupancy system.

3.5 rebuilds all 17 structures from 3.4 block by block: every floor, wall, pillar, stepped roof, window, door, mechanism and chest is a real block from the block-ID registry with collision and break drops — no effects, glyphs or sprites standing in for structure parts. Virtual origin and placeholder blocks mark each structure's origin and full footprint in code only (invisible in play; wireframe debug toggle in test mode), and a unified occupancy registry reserves footprints by priority so bounding boxes plus safety margin never overlap villages, ruins, landmarks, boss territories, realm buildings or player builds — conflicts shift deterministically or skip. Siting strictly matches biome/realm (desert temples in deserts, the ocean monument sunk in deep water, igloos on snowfields), footprints clear trees and decor, and underwater structures are no longer lifted onto grass platforms. Dungeon-floor features are real blocks too, and old-save structures migrate and rebuild without duplicating opened loot or overwriting player builds.

Previously 3.4 · Biome Transitions & All Structures (2026-12-22): 3.4 makes the world flow and rewards exploring it: smooth biome transitions (dual-frequency climate blending, darker wedge tinting at borders, gradual vegetation change — no more hard seams); 17 new structures (witch hut, pillager outpost, igloo, ocean monument, desert temple, jungle temple, woodland mansion, abandoned camp, buried treasure, ocean ruins, shipwreck, ruined portal, bastion remnant, Nether fortress, Nether fossil, Heaven city, Heaven ship) plus a signature feature on each dungeon floor (abandoned mineshaft, trail ruins, stronghold, trial chamber, ancient city), all placed through a spacing/separation/salt registry with tiered loot; village trading (15 professions + wandering trader, guardians and snow golems on watch, emeralds as currency, trade levels, limited stock and demand pricing, NPC day-night schedules); living oceans (seagrass, kelp, coral, fish schools, drowned and guardians, diving oxygen, boat wakes); 23 new monsters and 23 new passive creatures; clouds themselves visible again; more realistic character animation with critically-damped height smoothing and slower motion; and unified `wilds:<snake_case>` ID registries for items (306) and structures (29), with a test-mode ID spawn panel.

## Overview

- **Infinite world** — seed-driven generation: interlaced continents and oceans, island arcs, straits, rivers flowing from mountains to the sea, lakes and waterfalls. Beaches only on coasts, snow on high latitudes and peaks, swamps in low wet lands — terrain follows real geography, and you can explore forever. Every run spawns somewhere different.
- **Survival** — gather wood, stone, ore and berries; hunt, fish and farm; light campfires against the night. Weather (sun, rain, storms, snow, sand, fog) affects combat and movement; sun and moon drive the day/night lighting.
- **Building** — smart-snap placing/breaking with drag-building and undo; houses, doors, roofs, fences, chests and lamps; villages and ruins scattered across the world. Dozens of blocks (red sandstone, terracotta, basalt, amethyst and more) generate naturally in their biomes.
- **Crafting & gear** — six tiers of tools and armor, bows, spears, guns and staves, enchanting, potions and totems; a full crafting ladder from workbench to blast furnace. Locked recipes stay unspoiled.
- **Classes** — Warrior / Archer / Mage, each with skills and a signature weapon line; mages learn dozens of spells. A hidden path awaits discovery.
- **Bosses** — four great bosses guard their terrains (Molten Broodmother, Titan Barbarian King, Eternal Frost Lich, Plague Sovereign). Stronger beings wait in the dungeon depths and at the world's edge.
- **Heaven & the Nether** — two separate planes. Heaven is eternal day, its sun above the Seraph Temple, with nectar pools that heal and hasten. The Nether is eternal night, its moon over the Bridge of Forgetfulness, with toxic blood pools. Each realm has its own architecture, guards and boss ladder.
- **Dungeon** — five floors of mines, dark rivers, lava, ruins and an arena, full of lava flows and traps (pressure plates, arrow towers, falling rocks, poison fog, moving walls, lever gates), ending at the Abyss Lord's own arena.
- **Companions & mounts** — tame pets, ride horses, sail wooden and steel boats. Monsters, bosses and NPCs all pathfind.
- **Multiplayer** — WebRTC manual pairing via invite/response codes.
- **Bilingual** — full Chinese/English, switchable in settings.

## Controls

WASD move · Left-click attack/gather · Bottom-menu Place/Break modes then right-click · Space jump (hold to fly) · E inventory · C crafting · F interact · K mount · G boat. Touch controls with a floating joystick on mobile. The HUD stays minimal, there is no tutorial, and undiscovered items are never spoiled — exploration is yours.

## What's new in 3.5
- Real-block structures: all 17 structures plus five dungeon features built tile by tile from real blocks (layered templates: floors/walls/pillars/stepped roofs/glass windows/doors/mechanisms/chests), breakable for drops.
- Virtual origin/placeholder blocks: code-only markers for structure origin (id/position/rotation/variant/seed/realm) and full footprint; invisible in play, wireframe debug in test mode.
- Mutual exclusion: unified occupancy registry; bounding boxes plus margin never intersect; conflicts shift deterministically or skip.
- Siting and clearing: strict biome/realm matching, underwater structures stay sunk, footprint-plus-margin clears trees/decor/natural blocks, guards spawn on reachable open ground.

## What's new in 3.4
- Biome transitions: dual-frequency climate blending, wedge-tinted borders and gradual vegetation — biomes meet naturally.
- All structures: 17 new structures plus five dungeon-floor features (abandoned mineshaft, trail ruins, stronghold, trial chamber, ancient city); spacing/separation/salt registry, tiered loot.
- Village trading: 15 professions + wandering trader + guardians/snow golems; emeralds, trade levels, stock, demand pricing, NPC schedules.
- Oceans: seagrass/kelp/coral, fish schools, drowned/guardians, diving oxygen, boat wakes.
- Creatures & motion: 23 new monsters, 23 new passive creatures; clouds visible again; realistic animation, critically-damped height smoothing, slower motion.
- ID registries: 306 items / 29 structures under `wilds:<snake_case>` (e.g. `wilds:emerald` #284), test-mode ID spawn panel.

## What's new in 3.1
- Worldgen rebuild: new blocks are no longer layered over terrain — during terrain generation some terrain tiles simply become the new block material, same height/layer/lighting/collision as neighbouring terrain. No floating slabs, tile grids or platform thickness.
- Softer, higher, frameless clouds with continuous drift (acceleration cap, camera-height sync); no jumps on weather change.
- Far fewer red mushrooms; snow and desert now meet through tundra/steppe transition bands.

## What's new in 3.0

- Unified block registry: 100 blocks with numeric + `wilds:` string ids, bilingual names, hardness tiers, material slots, emissive flags; saves/multiplayer use ids, legacy saves migrate.
- Block-built trees: log blocks stacked as trunks, translucent swaying leaf blocks as canopies, six species; 9 new log/leaf blocks.
- Natural blocks flush with terrain on the same z layer; noise-region placement (domain warp + peaks/valleys) tied to geography.

## What's new in 2.6

No more moiré grid lines; an infinite interlaced-continent world with random spawn terrain; multi-sampling noise (fBm / ridged / domain warp / Voronoi) for steeper terrain with smooth transitions; natural decoration in every biome; sun/moon lighting in the overworld, a burning sun in Heaven and a poisonous moon in the Nether; the Seraph now spawns at the Seraph Temple after both guardians fall; dungeon lava and traps; bespoke arenas and ecologies for the Abyss Lord and the Nightmare; interactive landmarks; and a full set of natural blocks generating in their biomes.

## Run locally

Open `index.html` in any modern browser — it is a single self-contained file.
