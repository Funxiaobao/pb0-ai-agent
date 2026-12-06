# 把 GTA6 城市移植进 Minecraft —— 需要的文件清单

对象：`GTA6.Xbox.v1.0.2.1-CYBERLEEK`（223.88 GB / 108 文件），目标：只取"城市"部分做 MC 地图。

**关键前提**：整个种子里没有可直接使用的模型/贴图文件，全部封在 `.rpf` / `.ttpf` 里。所以"需要哪些文件"= 需要下载哪几个容器 + 一套解包转换工具链。

## 一、必须下载（P0，约 81.63 GB）

| 文件 | 大小 | 在移植里干什么 |
|---|---:|---|
| `levels.rpf` | 76.16 GB | 世界几何主体：地图 drawable（.ydr/.yft）、类型定义 .ytyp、碰撞 .ybn、地图摆放 .ymap、LOD |
| `textures.rpf` | 184 MB | 全局共享贴图字典（.ytd），建筑/道路/招牌的公共材质都在这 |
| `data.rpf` | 459 MB | 资源元数据 .meta/.dat：决定资源类型、材质绑定、路由规则，解包时靠它还原结构 |
| `common.rpf` | 6 MB | 共享基础资源（通用材质、粒子、基础模型） |
| `packs.rpf` | 4.80 GB | pack 清单/索引：告诉你城市各片区在哪个包里，避免盲拆 20 GB 的 story000 |

## 二、强烈建议（P1，城市细节/室内/外围）

| 文件 | 大小 | 用途 |
|---|---:|---|
| `pack/story000/story000.rpf` | 20.02 GB | 剧情关卡/室内资产：Vice City 主城区部分建筑、可进入室内 |
| `pack/core_restofworld/core_restofworld.rpf` | 1.30 GB | 城市外围与共享区域资产（含大量复用模型） |
| `pack/core_restofworld/data/ttdb/textures_loose.ttpf` | 20 MB | 散装贴图索引（微缩贴图、贴花、招牌） |
| `pack/core_restofworld/data/ttdb/props/ttdb_props.ttpf` | 34 MB | 外围 props 索引 |
| `pack/core_restofworld/data/ttdb/peds/ttdb_peds.ttpf` | 23 MB | 外围 peds 索引（NPC 外观，可选） |
| `pack/story000_restofworld/story000_restofworld.rpf` | 189 MB | 剧情区外围资产 |
| `pack/shared_minigame000/shared_minigame000.rpf` | 773 MB | 小游戏场景资产（可选） |

P1 小计 22.41 GB。

## 三、按需（P2，地形与摆放数据）

| 文件 | 大小 | 用途 |
|---|---:|---|
| `data/ttdb/maps/*.ttpf`（8 个） | 14.25 GB | 地图页：建筑/道路的坐标、旋转、LOD 引用。**没有它，模型会散落而无从拼装** |
| `data/ttdb/terrain/*.ttpf`（10 个） | 25.78 GB | 地形高程 + 地表贴图；MC 有 384 高度限制，需要缩放或改用 MC 地形生成替代 |

如果你只想先跑通"一栋楼/一条街"，P0 + maps 就够；整城必须带地形和 maps。

## 四、明确不要下（省 57.21 GB）

| 文件 | 大小 | 为什么不要 |
|---|---:|---|
| `audio.rpf` | 28.54 GB | 音频，MC 里没意义 |
| `movies.rpf` | 8.83 GB | Bink 过场视频 |
| `anim.rpf` | 4.41 GB | 动画剪辑 .ycd |
| `pack/core_bvh4/core_bvh4.rpf` | 8.30 GB | 骨骼 BVH，静态建筑用不上 |
| `navmeshes.rpf` | 6.71 GB | 寻路网格，MC 用自己寻路 |
| `script.rpf` | 4 MB | 脚本 .ysc |
| `shaders.rpf` | 393 MB | GTA 着色器，MC 用自己的 shader（只用材质参数时可参考） |

另外 24 个 `.dll` / `.xvd` / `appxmanifest.xml` / `resources.pri`（共约 0.35 GB）是 Xbox GDK 运行文件，移植完全用不到，而且不要执行。

## 五、工具链：比文件更容易卡住的地方

| 步骤 | 输入 | 输出 | 工具 | 状态 |
|---|---|---|---|---|
| 1 解包 RPF | `.rpf` | `.ydr/.yft/.ybn/.ytd/.ytyp/.ymap` | CodeWalker RPF Explorer / RPF 解析脚本 | ⚠ GTA6 格式无公开支持 |
| 2 模型转中间格式 | `.ydr/.yft` | `.obj` / `.gltf` / Blender 场景 | Sollumz（Blender 插件，支持 GTA V 版 RSC7） | ⚠ 版本未知 |
| 3 贴图解包 | `.ytd` | `.dds` → `.png` | CodeWalker / ytd 提取脚本 + BC7 解码 | ⚠ Xbox 纹理可能 tiled/swizzled，需 detile |
| 4 组装 | `.obj` + 摆放表 | 体素 `.schem` 或渲染网格 | Blender + 自写脚本 / Amulet / WorldEdit | 可做 |
| 5 进游戏 | `.schem` / 资源包 | MC 世界 | Amulet、WorldEdit/FAWE、Distant Horizons（远景 LOD） | 可做 |

**三个硬门槛**（我在本地实测过的）：

1. `levels.rpf` 前 4 KB 全 0，之后即高熵数据，前 64 MB 与末尾 4 MB 都找不到明文 `RPF` 魔数 —— 头部/TOC 已加密或是新版本容器，现有工具大概率直接报 unknown version。
2. Xbox GDK 构建的纹理常见 tiled/swizzled 布局，`.ytd` 里抠出来的 DDS 直接看会是花屏，得先 detile。
3. 贴图是 PBR（basecolor/normal/roughness/metallic 分离），MC 只有 diffuse + 少量 shader 通道，必须烘焙；法线只能靠资源包 shader 近似。

## 六、体量换算（决定你能不能真做出来）

| 项 | 数量级 | 说明 |
|---|---|---|
| 原始几何 | 千万～上亿三角面 | `levels.rpf` 76 GB，按 GTA V 同类资产密度估算 |
| 1:1 体素化（1 格 = 1 m） | 10^8～10^9 方块 | 一栋 30 层楼约 3～5 万方块；一个街区百万级 |
| 建议缩放 | 整城 1:8，街区 1:2，地标 1:1 | 高楼按 1:8 后仍有 30～40 格高，视觉可接受 |
| 区块压力 | 单区块 16×16；城市 10 km 跨度 | 必须分区 + Distant Horizons LOD，否则加载即卡死 |

结论：整城 1:1 不现实；"选一个片区（几平方公里）+ 1:4～1:8 + 远景 LOD"才是能落地的方案。

## 七、怎么只下这些文件

迅雷只能整包下，选文件要用 qBittorrent / 比特彗星：

1. 磁力链添加后**先暂停**（勾选"添加后不自动下载"）。
2. 内容页只勾 P0 五个 + 需要的 P1/P2，保存路径建议 `E:\GTA6_city`（现在 E: 空出 235.73 GB，完整包也放得下）。
3. 单文件优先：`levels.rpf` 是整块 76 GB，**不能只下前几 MB**（目录在文件尾部）。
4. P0+P1+maps 合计约 118.29 GB，比整包省约 105.59 GB。

## 八、现实评估与替代路线

| 路线 | 可行性 | 工作量 |
|---|---|---|
| GTA6 城市 → MC（本方案） | 低：RPF 格式未公开、无解包器、纹理 swizzle、PBR→MC | 需先逆向容器格式，前置工期不可估 |
| GTA5 Los Santos → MC | 高：CodeWalker + Sollumz + 社区已有成功案例 | 选片区 + 体素化，周级 |
| GTA6 只做地标模型展示 | 中：拿到少量 drawable 后当作静态 mesh 展示 | 需自研渲染 mod 或实体模型承载 |

务实建议：先用 **GTA5 的 Los Santos** 跑通"解包 → OBJ → 体素化 → Amulet 导入 → LOD"整条管线，再把同一套脚本套到 GTA6 上；等 GTA6 RPF 工具出现后，P0/P1 文件可直接复用。

---
注：素材版权归原厂，自用/私服研究可以，公开发布资源包或地图大概率侵权。Xbox 构建里的可执行文件不要运行。