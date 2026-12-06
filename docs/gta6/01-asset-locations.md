# GTA6 Xbox 构建：模型与贴图位置定位报告

**种子**：`magnet:?xt=urn:btih:465d6a0eac381e68ca77115f44f19f0c968b9590`  
**名称**：GTA6.Xbox.v1.0.2.1-CYBERLEEK  
**InfoHash**：`465d6a0eac381e68ca77115f44f19f0c968b9590`（本地重算校验一致）  
**体积/文件数**：223.88 GB / 108 个文件  
**本地副本**：`E:\迅雷下载\GTA6.Xbox.v1.0.2.1-CYBERLEEK` — 已存在 141.85 GB（5 个文件，仍在 .bt.xltd 状态）

| 类别 | 文件数 | 体积 | 占比 |
|---|---:|---:|---:|
| RPF 归档 | 22 | 161.31 GB | 72.1% |
| TTPF 流式页 | 57 | 62.22 GB | 27.8% |
| Xbox GDK 运行文件 | 24 | 0.35 GB | 0.2% |
| 散装 PNG | 5 | 0.00 GB | 0.0% |

## 核心结论

这个种子里**没有任何独立的模型或贴图文件**——没有 `.ydr` / `.yft` / `.ydd` / `.ytd` / `.dds` / `.fbx` / `.obj`。
全部资产封装在 RAGE 引擎的 `.rpf` 归档（22 个，161.31 GB）和 `.ttpf` 流式页（57 个，62.22 GB）里，
种子层面只能看到容器，看不到容器内部的资源路径。唯一散装图片是 5 个 Xbox GDK 启动/商店图（合计约 2.5 MB），不是游戏贴图。

因此"模型/贴图文件位置"的准确答案是**容器层级**，模型与贴图的真实路径必须解包 `.rpf` 后才存在。

## 容器 → 内容对应表（模型 / 贴图）

| 容器 | 大小 | 内容 |
|---|---:|---|
| `levels.rpf` | 76.16 GB | 世界/地图几何、建筑、道路、大部分道具模型 |
| `audio.rpf` | 28.54 GB | 音频（.awc） |
| `pack/story000/story000.rpf` | 20.02 GB | 剧情关卡专用资产（模型/贴图/脚本） |
| `movies.rpf` | 8.83 GB | Bink 过场视频（.bik） |
| `pack/core_bvh4/core_bvh4.rpf` | 8.30 GB | 骨骼/动画 BVH 数据 |
| `navmeshes.rpf` | 6.71 GB | 寻路网格 |
| `packs.rpf` | 4.80 GB | pack 清单/索引（指向 pack/ 下各包） |
| `anim.rpf` | 4.41 GB | 动画剪辑（.ycd） |
| `pack/core_restofworld/core_restofworld.rpf` | 1.30 GB | 世界其余区域资产 |
| `pack/shared_minigame000/shared_minigame000.rpf` | 0.81 GB | 小游戏资产 |
| `data.rpf` | 0.48 GB | 核心数据（.meta/.dat 定义、tune 表） |
| `shaders.rpf` | 0.41 GB | 着色器二进制（非贴图） |
| `pack/story000_restofworld/story000_restofworld.rpf` | 0.20 GB | pack 资产包（模型/贴图/数据） |
| `textures.rpf` | 0.19 GB | 全局贴图字典（共享 .ytd） |
| `pack/story000/story000_script.rpf` | 0.08 GB | pack 资产包（模型/贴图/数据） |
| `pack/shared_minigame000_bvh4/shared_minigame000_bvh4.rpf` | 0.06 GB | 小游戏骨骼 BVH |
| `common.rpf` | 0.01 GB | 共享基础资源 |
| `script.rpf` | 0.00 GB | 脚本（.ysc） |
| `pack/core_restofworld001/core_restofworld001.rpf` | 0.00 GB | 世界区域附加资产 |
| `pack/core_licenses/core_licenses_data.rpf` | 0.00 GB | 许可文本 |
| `appdata0.rpf` | 0.00 GB | 应用数据 |
| `pack/story000_bvh4/story000_bvh4.rpf` | 0.00 GB | 剧情骨骼 BVH |

要点：

- **模型（世界/建筑/道具）** → `levels.rpf`（76.16 GB，全包最大），次为 `pack/story000/story000.rpf`。
- **模型（角色/载具/武器/室内）** → 各自 `pack/*/<name>.rpf`；`data/ttdb/peds|vehicles|weapons|interiors` 下的 `.ttpf` 只是这些资产的流式索引表，不是模型本体。
- **贴图** → `textures.rpf`（全局共享贴图字典）+ 与模型同包的 `.ytd`；`shaders.rpf` 是着色器，不含贴图。
- **地形贴图/网格** → `data/ttdb/terrain/*.ttpf`（8 个 tile + 2 个 image_based，合计约 26.01 GB），是最接近"可单独点名的贴图数据"的条目。
- `.rpf` 的目录（TOC）在文件**尾部**，所以不能只下前几 MB 就解包，必须整块下完。

### 最大 10 个 .ttpf

| 文件 | 大小 |
|---|---:|
| `data/ttdb/terrain/ttdb_terrain_7_7.ttpf` | 2.83 GB |
| `data/ttdb/terrain/ttdb_terrain_2_7.ttpf` | 2.78 GB |
| `data/ttdb/terrain/ttdb_terrain_0_7.ttpf` | 2.78 GB |
| `data/ttdb/terrain/ttdb_terrain_4_7.ttpf` | 2.74 GB |
| `data/ttdb/terrain/ttdb_terrain_1_7.ttpf` | 2.74 GB |
| `data/ttdb/terrain/ttdb_terrain_3_7.ttpf` | 2.72 GB |
| `data/ttdb/terrain/ttdb_terrain_6_7.ttpf` | 2.69 GB |
| `data/ttdb/terrain/ttdb_terrain_5_7.ttpf` | 2.67 GB |
| `data/ttdb/terrain/ttdb_terrain_image_based_0_1.ttpf` | 1.95 GB |
| `data/ttdb/terrain/ttdb_terrain_image_based_1_1.ttpf` | 1.89 GB |

## 为什么现在拿不到内部路径

1. 本地 5 个文件仍是 `*.bt.xltd` 临时名 —— 迅雷任务未完成/未校验，此时不是可用的 `.rpf`。
2. 实测 `levels.rpf.bt.xltd`：前 4 KB 全为 0x00，4 KB 之后即为高熵数据；在前 64 MB 和末尾 4 MB 内都**找不到明文 `RPF` 魔数**（GTA V/RDR2 的 RPF7/RPF8 在偏移 0 就有魔数）。
   说明头部/TOC 已加密或非明文，属于 GTA6 的新容器版本 + Xbox 构建。
3. 公开工具（CodeWalker RPF Explorer 支持 RPF7/RPF8、OpenIV 支持到 RPF7）大概率直接报 unknown version；目前没有公开的 GTA6 RPF 解析器。

## 可执行的下一步

| 目标 | 做法 | 代价 |
|---|---|---|
| 完整可解包副本 | 让迅雷下完并校验，`*.bt.xltd` 重命名为正式 `.rpf` | 还差 82.03 GB（E: 剩余 93.88 GB，够） |
| 只要地图模型 + 全局贴图 | 改用 qBittorrent 打开本种子，文件优先级只勾 `levels.rpf`、`textures.rpf` | 约 76.35 GB |
| 真正列出 `.ydr/.ytd` 路径 | 写完 RPF 目录解析（需完整文件 + 容器格式/密钥），或等 GTA6 专用解包工具 | 需要完整文件 |

## 全量文件清单

| # | 大小 | 路径 |
|---:|---:|---|
| 1 | 76.16 GB | `levels.rpf` |
| 2 | 28.54 GB | `audio.rpf` |
| 3 | 20.02 GB | `pack/story000/story000.rpf` |
| 4 | 8.83 GB | `movies.rpf` |
| 5 | 8.30 GB | `pack/core_bvh4/core_bvh4.rpf` |
| 6 | 6.71 GB | `navmeshes.rpf` |
| 7 | 4.80 GB | `packs.rpf` |
| 8 | 4.41 GB | `anim.rpf` |
| 9 | 2.83 GB | `data/ttdb/terrain/ttdb_terrain_7_7.ttpf` |
| 10 | 2.78 GB | `data/ttdb/terrain/ttdb_terrain_2_7.ttpf` |
| 11 | 2.78 GB | `data/ttdb/terrain/ttdb_terrain_0_7.ttpf` |
| 12 | 2.74 GB | `data/ttdb/terrain/ttdb_terrain_4_7.ttpf` |
| 13 | 2.74 GB | `data/ttdb/terrain/ttdb_terrain_1_7.ttpf` |
| 14 | 2.72 GB | `data/ttdb/terrain/ttdb_terrain_3_7.ttpf` |
| 15 | 2.69 GB | `data/ttdb/terrain/ttdb_terrain_6_7.ttpf` |
| 16 | 2.67 GB | `data/ttdb/terrain/ttdb_terrain_5_7.ttpf` |
| 17 | 1.95 GB | `data/ttdb/terrain/ttdb_terrain_image_based_0_1.ttpf` |
| 18 | 1.89 GB | `data/ttdb/terrain/ttdb_terrain_image_based_1_1.ttpf` |
| 19 | 1.84 GB | `data/ttdb/maps/ttdb_maps_5_7.ttpf` |
| 20 | 1.82 GB | `data/ttdb/maps/ttdb_maps_2_7.ttpf` |
| 21 | 1.79 GB | `data/ttdb/maps/ttdb_maps_4_7.ttpf` |
| 22 | 1.79 GB | `data/ttdb/maps/ttdb_maps_3_7.ttpf` |
| 23 | 1.77 GB | `data/ttdb/maps/ttdb_maps_0_7.ttpf` |
| 24 | 1.76 GB | `data/ttdb/maps/ttdb_maps_7_7.ttpf` |
| 25 | 1.75 GB | `data/ttdb/maps/ttdb_maps_1_7.ttpf` |
| 26 | 1.75 GB | `data/ttdb/maps/ttdb_maps_6_7.ttpf` |
| 27 | 1.42 GB | `data/ttdb/weapons/ttdb_weapons.ttpf` |
| 28 | 1.33 GB | `data/ttdb/props/ttdb_props_3_3.ttpf` |
| 29 | 1.30 GB | `data/ttdb/props/ttdb_props_0_3.ttpf` |
| 30 | 1.30 GB | `pack/core_restofworld/core_restofworld.rpf` |
| 31 | 1.26 GB | `data/ttdb/props/ttdb_props_1_3.ttpf` |
| 32 | 1.24 GB | `data/ttdb/props/ttdb_props_2_3.ttpf` |
| 33 | 0.98 GB | `data/ttdb/props/octa_imposters.ttpf` |
| 34 | 0.97 GB | `data/ttdb/peds/ttdb_peds_1_3.ttpf` |
| 35 | 0.96 GB | `data/ttdb/peds/ttdb_peds_3_3.ttpf` |
| 36 | 0.95 GB | `data/ttdb/peds/ttdb_peds_0_3.ttpf` |
| 37 | 0.94 GB | `data/ttdb/peds/ttdb_peds_2_3.ttpf` |
| 38 | 0.90 GB | `data/ttdb/interiors/ttdb_interiors_3_3.ttpf` |
| 39 | 0.90 GB | `data/ttdb/interiors/ttdb_interiors_1_3.ttpf` |
| 40 | 0.89 GB | `data/ttdb/vehicles/ttdb_vehicles_loose_1_1.ttpf` |
| 41 | 0.88 GB | `data/ttdb/interiors/ttdb_interiors_0_3.ttpf` |
| 42 | 0.88 GB | `data/ttdb/interiors/ttdb_interiors_2_3.ttpf` |
| 43 | 0.85 GB | `data/ttdb/ui/ttdb_ui.ttpf` |
| 44 | 0.84 GB | `data/ttdb/vehicles/ttdb_vehicles_loose_0_1.ttpf` |
| 45 | 0.81 GB | `pack/shared_minigame000/shared_minigame000.rpf` |
| 46 | 0.74 GB | `data/ttdb/weapons/weapon_liveries.ttpf` |
| 47 | 0.70 GB | `pack/story000/data/ttdb/maps/ttdb_maps.ttpf` |
| 48 | 0.51 GB | `data/ttdb/peds/decorations_1_3.ttpf` |
| 49 | 0.50 GB | `data/ttdb/peds/decorations_3_3.ttpf` |
| 50 | 0.49 GB | `data/ttdb/peds/decorations_0_3.ttpf` |
| 51 | 0.49 GB | `data/ttdb/peds/decorations_2_3.ttpf` |
| 52 | 0.48 GB | `data.rpf` |
| 53 | 0.41 GB | `shaders.rpf` |
| 54 | 0.35 GB | `gameos.xvd` |
| 55 | 0.24 GB | `data/ttdb/vfx/ttdb_vfx.ttpf` |
| 56 | 0.22 GB | `pack/story000/data/ttdb/terrain/ttdb_terrain_image_based.ttpf` |
| 57 | 0.20 GB | `pack/story000_restofworld/story000_restofworld.rpf` |
| 58 | 0.20 GB | `data/ttdb/vehicles/ttdb_vehicles.ttpf` |
| 59 | 0.19 GB | `pack/shared_minigame000/data/ttdb/maps/ttdb_maps.ttpf` |
| 60 | 0.19 GB | `textures.rpf` |
| 61 | 0.15 GB | `data/ttdb/lighting/lighting.ttpf` |
| 62 | 0.14 GB | `data/ttdb/peds/peds_loose.ttpf` |
| 63 | 0.08 GB | `pack/story000/story000_script.rpf` |
| 64 | 0.06 GB | `pack/shared_minigame000_bvh4/shared_minigame000_bvh4.rpf` |
| 65 | 0.04 GB | `pack/core_restofworld/data/ttdb/props/ttdb_props.ttpf` |
| 66 | 0.03 GB | `data/ttdb/graphics/ttdb_graphics.ttpf` |
| 67 | 0.02 GB | `pack/core_restofworld/data/ttdb/peds/ttdb_peds.ttpf` |
| 68 | 0.02 GB | `pack/core_restofworld/data/ttdb/textures_loose.ttpf` |
| 69 | 0.01 GB | `common.rpf` |
| 70 | 0.00 GB | `pack/core_restofworld/data/ttdb/ui/ttdb_ui.ttpf` |
| 71 | 0.00 GB | `script.rpf` |
| 72 | 0.00 GB | `pack/story000/data/ttdb/vfx/ttdb_vfx.ttpf` |
| 73 | 0.00 GB | `pack/core_restofworld/data/ttdb/vfx/ttdb_vfx.ttpf` |
| 74 | 0.00 GB | `xbs_splash.png` |
| 75 | 0.00 GB | `pack/shared_minigame000/data/ttdb/terrain/ttdb_terrain_image_based.ttpf` |
| 76 | 0.00 GB | `libHttpClient.GDK.dll` |
| 77 | 0.00 GB | `XboxBvhBuilder.dll` |
| 78 | 0.00 GB | `Catalog000.bin` |
| 79 | 0.00 GB | `pack/core_restofworld001/core_restofworld001.rpf` |
| 80 | 0.00 GB | `amd_fidelityfx_upscaler_xbox.dll` |
| 81 | 0.00 GB | `msvcp140.dll` |
| 82 | 0.00 GB | `xbs_logo_480.png` |
| 83 | 0.00 GB | `vccorlib140.dll` |
| 84 | 0.00 GB | `concrt140.dll` |
| 85 | 0.00 GB | `Bink2Scarlett.dll` |
| 86 | 0.00 GB | `data/ttdb/ui/platform.ttpf` |
| 87 | 0.00 GB | `XCurl.dll` |
| 88 | 0.00 GB | `msvcp140_2.dll` |
| 89 | 0.00 GB | `vcruntime140.dll` |
| 90 | 0.00 GB | `vcomp140.dll` |
| 91 | 0.00 GB | `msvcp140_atomic_wait.dll` |
| 92 | 0.00 GB | `xbs_logo_150.png` |
| 93 | 0.00 GB | `pack/core_restofworld001/data/ttdb/ui/ttdb_ui.ttpf` |
| 94 | 0.00 GB | `vcruntime140_1.dll` |
| 95 | 0.00 GB | `xbs_logo_store.png` |
| 96 | 0.00 GB | `msvcp140_1.dll` |
| 97 | 0.00 GB | `msvcp140_codecvt_ids.dll` |
| 98 | 0.00 GB | `layout_3202719e-b4b4-421c-9f8f-70d1c4a7d60b_xs.xml` |
| 99 | 0.00 GB | `pack/core_licenses/core_licenses_data.rpf` |
| 100 | 0.00 GB | `amd_fidelityfx_loader_xbox.dll` |
| 101 | 0.00 GB | `appdata0.rpf` |
| 102 | 0.00 GB | `microsoft_gameconfig.bin` |
| 103 | 0.00 GB | `xbs_logo_44.png` |
| 104 | 0.00 GB | `pack/story000_bvh4/story000_bvh4.rpf` |
| 105 | 0.00 GB | `appxmanifest.xml` |
| 106 | 0.00 GB | `MicrosoftGame.Config` |
| 107 | 0.00 GB | `resources.pri` |
| 108 | 0.00 GB | `Update.alignmentchunk` |

---
注：这是未发售作品的非官方 Xbox 构建，`.dll`/安装器不要运行；素材版权归原厂商，仅限个人研究。