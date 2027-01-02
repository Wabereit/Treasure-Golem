# 宝箱怪 · Treasure Golem

一只会眨眼、会打盹，还会张嘴等你投喂的巨型储物伙伴。

![宝箱怪模型展示，闭嘴待机、等待投喂和打开仓储](showcase.png)

## Minecraft 26.4.1 · Java 25

**预发布版，建议先用新世界测试。** 本体可以单独使用，物资袋需要同一行的本体。多人游戏请在客户端和服务端安装相同的模组。

| 加载器 | 宝箱怪本体 | 物资袋附属（可选） |
| --- | --- | --- |
| Fabric Loader 0.20.1 + Fabric API 0.170.1+26.4.1 | [Fabric 2.4.1](https://github.com/Wabereit/Treasure-Golem/releases/download/mc26.4.1-v2.4.1/treasuregolem-fabric-26.4.1-2.4.1.jar) | [Fabric 1.1.0](https://github.com/Wabereit/Treasure-Golem/releases/download/mc26.4.1-v2.4.1/treasuregolem-packing-fabric-26.4.1-1.1.0.jar) |
| NeoForge 26.4.1.7-beta | [NeoForge 2.4.1](https://github.com/Wabereit/Treasure-Golem/releases/download/mc26.4.1-v2.4.1/treasuregolem-neoforge-26.4.1-2.4.1.jar) | [NeoForge 1.1.0](https://github.com/Wabereit/Treasure-Golem/releases/download/mc26.4.1-v2.4.1/treasuregolem-packing-neoforge-26.4.1-1.1.0.jar) |

## Minecraft 1.21.1 · Java 21

**按加载器选择一行下载。** 本体可以单独使用，物资袋需要同一行的本体。多人游戏请在客户端和服务端安装相同的模组。

| 加载器 | 宝箱怪本体 | 物资袋附属（可选） |
| --- | --- | --- |
| Fabric Loader 0.16.14 + Fabric API 0.116.6+1.21.1 | [Fabric 2.4.1](https://github.com/Wabereit/Treasure-Golem/releases/download/v2.4.1/treasuregolem-fabric-2.4.1.jar) | [Fabric 1.1.0](https://github.com/Wabereit/Treasure-Golem/releases/download/v2.4.1/treasuregolem-packing-fabric-1.1.0.jar) |
| NeoForge 21.1.248 | [NeoForge 2.4.1](https://github.com/Wabereit/Treasure-Golem/releases/download/v2.4.1/treasuregolem-neoforge-2.4.1.jar) | [NeoForge 1.1.0](https://github.com/Wabereit/Treasure-Golem/releases/download/v2.4.1/treasuregolem-packing-neoforge-1.1.0.jar) |

## Minecraft 1.20.1 · Java 17

**按加载器选择一行下载。** 本体可以单独使用，物资袋需要同一行的本体。多人游戏请在客户端和服务端安装相同的模组。

| 加载器 | 宝箱怪本体 | 物资袋附属（可选） |
| --- | --- | --- |
| Fabric Loader 0.16.14 + Fabric API 0.92.6+1.20.1 | [Fabric 2.4.2](https://github.com/Wabereit/Treasure-Golem/releases/download/mc1.20.1-v2.4.2/treasuregolem-fabric-1.20.1-2.4.2.jar) | [Fabric 1.1.0](https://github.com/Wabereit/Treasure-Golem/releases/download/mc1.20.1-v2.4.2/treasuregolem-packing-fabric-1.20.1-1.1.0.jar) |
| NeoForge 47.1.106 | [NeoForge 2.4.2](https://github.com/Wabereit/Treasure-Golem/releases/download/mc1.20.1-v2.4.2/treasuregolem-neoforge-1.20.1-2.4.2.jar) | [NeoForge 1.1.0](https://github.com/Wabereit/Treasure-Golem/releases/download/mc1.20.1-v2.4.2/treasuregolem-packing-neoforge-1.20.1-1.1.0.jar) |

请勿混装两个加载器的文件。Fabric 版支持原版潜影盒寄放，依赖 NeoForge 专用接口的第三方背包兼容不包含在 Fabric 版中。更新前请备份整个世界，不建议直接切换已有存档的加载器。

## Minecraft 1.20 · Java 17

仅适用于 Minecraft 1.20。物资袋需要同时安装本体。多人游戏请在客户端和服务端安装相同的模组。

| 加载器 | 宝箱怪本体 | 物资袋附属（可选） |
| --- | --- | --- |
| Fabric Loader 0.16.14 + Fabric API 0.83.0+1.20 | [Fabric 2.4.2](https://github.com/Wabereit/Treasure-Golem/releases/download/mc1.20-v2.4.2/treasuregolem-fabric-1.20-2.4.2.jar) | [Fabric 1.1.0](https://github.com/Wabereit/Treasure-Golem/releases/download/mc1.20-v2.4.2/treasuregolem-packing-fabric-1.20-1.1.0.jar) |

## 唤醒宝箱怪

用 25 个木桶围成 3×3×3 的结构，正中心留空，外侧任意一面的正中间再留一格。最后在这一格放入普通箱子，宝箱怪就会成型。它的脸朝向箱子的正面。

## 储物与投喂

- 成型后有 **702 格**储物空间，支持搜索、整理、快速堆叠和容器寄放。
- 右键打开仓储。手持符合喂食规则的容器，蹲下右键投喂。不同容器的扩容效果不同。
- 玩家靠近时，它会睁眼、看向玩家并吐出舌头。附近没人时，它偶尔会闭眼打盹。核心光照随状态变化，靠近时为 5 级，无人清醒时为 3 级，打盹时熄灭。
- 挖掉成型结构的外壳后，其余部分会还原。只装本体时，库存会以掉落物形式散出。

## 可选附属 · 宝箱怪物资袋

拆解装有物品的宝箱怪时，附属会把普通库存和寄放物品封装进一个物资袋，减少大量掉落物造成的卡顿。

手持物资袋，蹲下右键另一只宝箱怪即可导入。目标会先合并物品并利用空槽，再按整行补足所需容量。若配置上限不足，整袋保留。成功导入后物资袋消耗。

**物资袋仅限同一世界存档使用，可跨维度。** 库存保存在世界数据中，备份时请保存完整世界。卸载附属前请先导入未领取的物资袋。

### 管理员找回物资袋

需要 OP 2 级权限。编号只填数字，旧版物资袋可能缺少来源记录。

| 指令 | 用途 |
| --- | --- |
| `/tgpack help` | 查看帮助，可加 `zh_cn` 或 `en_us` |
| `/tgpack list [页码]` | 列出未领取的物资袋 |
| `/tgpack search <玩家名或UUID> [页码]` | 按拆解者搜索 |
| `/tgpack info <编号>` | 查看来源、时间和库存数量 |
| `/tgpack preview <编号> [页码]` | 只读预览物资 |
| `/tgpack recover <编号> <在线玩家>` | 补发物资袋，成功后旧袋失效 |

## 安装

1. 选择对应的 Minecraft 版本和上表中的一种加载器。Fabric 用户还需安装对应版本的 Fabric API。
2. 从 [Releases](https://github.com/Wabereit/Treasure-Golem/releases) 下载本体 JAR。需要物资袋时，再下载附属 JAR。
3. 将选好的 JAR 放入游戏实例的 `mods` 目录。多人游戏请在客户端和服务端安装相同版本。
4. 更新前备份世界并移除旧版同名模组，避免重复加载。

