# Config 配置

Forge/NeoForge 会自动生成 `beyond_craftlines-client.toml` 和 `beyond_craftlines-server.toml`：

- client 配置通常位于实例的 `config/`。
- server 配置通常位于存档的 `serverconfig/`；专用服务器以该世界目录中的文件为准。

服务端配置修改后，应按加载器的配置生命周期重新载入；不确定时重启世界或服务器。以下键在三个支持版本中一致。

## Client `[binding]`

| 键 | 默认值 | 范围 | 作用 |
| --- | ---: | ---: | --- |
| `showBoundMachineFrames` | `true` | boolean | 显示直接绑定机器的黑蓝边框 |
| `showProvisionerBoundFaceFrames` | `true` | boolean | 显示供给器无线绑定面的持久边框；不影响编辑态高亮 |
| `boundMachineFrameRenderDistance` | `96` | 16–512 | 绑定边框最大渲染距离（格） |
| `showProvisionerTargetMaterial` | `true` | boolean | 显示供给器四侧的 8×8 目标物品材质 |

## Client `[planning]`

| 键 | 默认值 | 范围 | 作用 |
| --- | ---: | ---: | --- |
| `amountPreviewDelayTicks` | `5` | 1–1200 | 修改目标数量后等待多少 tick 再刷新预览 |
| `recipePreviewDelayTicks` | `5` | 1–1200 | 修改配方或原料选择后等待多少 tick 再刷新预览 |
| `enableOptimalRecipeSearch` | `true` | boolean | 搜索配方和原料替代方案；关闭后优先使用首选候选，减少规划工作 |
| `preloadAllRecipeTypes` | `true` | boolean | 首次预热全部受支持类型并持久化；`false` 按有效网络类型预热，切换后目录范围随之变化 |
| `collapseDuplicateTreeResources` | `true` | boolean | 重复资源仅保留最靠近根的完整节点，其他位置显示跳转引用 |

## Client `[jei]`

| 键 | 默认值 | 范围 | 作用 |
| --- | ---: | ---: | --- |
| `showOrderButtonEverywhere` | `true` | boolean | 在所有界面的 JEI 配方页显示入口；关闭后仅在 BD 网络菜单显示 |

## Client `[orders]`

| 键 | 默认值 | 范围 | 作用 |
| --- | ---: | ---: | --- |
| `orderStatusRefreshIntervalTicks` | `20` | 1–72000 | 订单状态界面打开时的刷新间隔 |

## Server `[provisioner]`

| 键 | 默认值 | 范围 | 作用 |
| --- | ---: | ---: | --- |
| `maxWirelessConnections` | `16` | 1–1024 | 单个供给器可绑定的不同远程设备数 |

## Server `[crafting]`

| 键 | 默认值 | 范围 | 作用 |
| --- | ---: | ---: | --- |
| `virtualCraftingNodeIntervalTicks` | `20` | 1–72000 | 普通模拟合成成功批次之间的最小间隔 |
| `debugRecipeTypeMappings` | `false` | boolean | 显示 JEI 分类、实际配方 ID 与服务端 RecipeType 的诊断信息 |
| `maxPlanningDepth` | `48` | 1–256 | 单次递归配方树最大深度 |
| `maxPlanningNodes` | `4096` | 64–1000000 | 自动候选搜索的节点预算 |
| `maxPlanningTimeMillis` | `50` | 1–10000 | 服务端自动候选搜索的主线程时间预算（毫秒） |
| `orderSubmitCooldownTicks` | `10` | 0–1200 | 同一玩家提交订单的最小间隔；0 关闭 |
| `maxActiveOrders` | `1024` | 1–100000 | 全服活动订单上限 |
| `maxActiveOrdersPerPlayer` | `64` | 1–10000 | 单玩家活动订单上限 |
| `maxConcurrentOrdersPerNetwork` | `4` | 1–1024 | 单网络可并发推进的订单数；设为 1 使用严格 FIFO |
| `terminalOrderHistoryLimit` | `200` | 0–100000 | 保存的完成、取消和失败订单数；0 不保留 |

## 调优建议

- 0.6.0 已移除旧 `recipeIndexMaxPerTick` 配置；索引按帧预算推进。大型目录可设 `planning.preloadAllRecipeTypes=false` 按网络类型准备，并通过 [[配方缓存与重载]] 的日志确认阶段。修改已有 ID 的配方／profile 后执行客户端 `/craftlines reload`；不要把服务端 `/reload` 当作本地缓存刷新。
- 频繁修改数量造成预览抖动：提高两个 preview delay。
- 服务器希望严格串行：将 `maxConcurrentOrdersPerNetwork` 设为 `1`。
- 自动规划过早停止：在确认服务器负载允许后逐步提高深度、节点或时间预算。
- 不建议仅靠提高预算解决无法识别输入输出的问题；此类问题应使用 [[配方 IO Profile 数据包]]。

返回：[[整合包作者指南]]
