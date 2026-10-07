# 配方 IO Profile 数据包

第三方机器配方兼容由数据包中的 JSON profile 声明。文件位置：

```text
data/<你的命名空间>/recipe_io_profiles/<名称>.json
```

由有权限的玩家／管理员运行服务端 `/reload` 后，服务端重新读取 profile 并把规范化配置同步给客户端。客户端持久化目录仍会复用，因此修改内容但配方 ID 未变时，各受影响玩家还需在自己的聊天框执行 `/craftlines reload`，刷新当前存档／服务器的 JEI 描述和规划缓存；该客户端命令无需 OP。详见 [[配方缓存与重载]]。旧的 `recipe_field_whitelists` 格式不再支持。

## 最小示例

```json
{
  "recipe_type": "example:machine_processing",
  "input_fields": ["input", "catalyst"],
  "output_fields": ["result"]
}
```

成员名会先作为 public 无参 accessor 查找，再作为 public 字段查找。不要填写私有字段，也不要写方法括号。

## 选择作用范围

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `recipe_type` | string | 单个服务端配方类型 ID |
| `recipe_types` | string[] | 多个服务端配方类型 ID |
| `recipe_classes` | string[] | 完整运行时类名；也匹配父类 |
| `recipe_class_prefixes` | string[] | 运行时类名前缀；也匹配父类 |
| `include_defaults` | boolean | 默认 `true`；设为 `false` 时，不合入无选择器的全局 profile |

没有任何选择器的 profile 会成为全局默认结构词表。通常应保留 Craftlines 自带 defaults，再用有作用域的 profile 追加兼容成员。

## 输入、输出与包装结构

| 字段 | 作用 |
| --- | --- |
| `input_fields` | 配方对象上提供输入值的成员 |
| `output_fields` | 配方对象上提供输出值的成员 |
| `representation_fields` | Ingredient 或包装对象上提供候选 representation 的成员 |
| `structural_wrapper_fields` | 通用结构包装器的解包成员 |
| `output_wrapper_fields` | 仅用于输出值的解包成员 |
| `counted_wrappers` | 声明“语义值 + 数量”包装结构 |

计数包装器示例：

```json
{
  "counted_wrappers": [
    {
      "value_fields": ["ingredient", "getIngredient"],
      "count_fields": ["count", "getCount", "amount", "getAmount"]
    }
  ]
}
```

## 输入数量语义

默认 `required` 表示成员中的 count/amount 是生产一次所需数量。某些机器字段代表一次最多处理的批量上限，应改为 `batch_limit`：

```json
{
  "recipe_type": "example:batch_machine",
  "input_count_semantics": {
    "input": "batch_limit"
  }
}
```

`batch_limit` 会把规划中的单份输入量归一为 1，而不是把机器并行容量当作每次消耗。

## 双向配方

`directions` 根据配方类、实际输出资源类型或可用输出成员选择当前方向的输入字段：

```json
{
  "directions": [
    {
      "recipe_classes": ["example.api.ConvertRecipe"],
      "output_stack_types": ["stack_type/fluid"],
      "input_fields": ["getChemicalInput"]
    },
    {
      "recipe_classes": ["example.api.ConvertRecipe"],
      "output_stack_type_prefixes": ["stack_type/chemicals/"],
      "input_fields": ["getFluidInput"]
    }
  ]
}
```

每条 direction 支持：`recipe_classes`、`recipe_class_prefixes`、`output_stack_types`、`output_stack_type_prefixes`、`output_fields` 和必须存在的 `input_fields`。

## 输入倍率

```json
{
  "input_multipliers": [
    {
      "recipe_class_prefixes": ["example."],
      "input_fields": ["getChemicalInput"],
      "when_boolean_field": "perTickUsage",
      "factor": 200
    }
  ]
}
```

`factor` 至少为 1；多个匹配规则会相乘并使用饱和 long。`when_boolean_field` 可省略；填写时必须是返回 true 才应用倍率的 public 布尔字段或无参 accessor。

## 数字输出映射

当配方只公开数字数量、资源 ID 由机器语义固定时，可映射成明确输出：

```json
{
  "recipe_type": "example:oven",
  "output_mappings": [
    {
      "type": "fluid",
      "id": "example:byproduct",
      "amount_field": "byproductAmount"
    }
  ]
}
```

`type` 当前只支持 `item` 和 `fluid`；`id` 必须是完整资源 ID；`amount_field` 必须是公开数字字段或无参 accessor。

## 完整组合示例

```json
{
  "recipe_type": "example:machine_processing",
  "include_defaults": true,
  "input_fields": ["inputs", "activationItem"],
  "output_fields": ["result"],
  "representation_fields": ["getRepresentations"],
  "input_count_semantics": {
    "inputs": "batch_limit"
  },
  "counted_wrappers": [
    {
      "value_fields": ["ingredient", "getIngredient"],
      "count_fields": ["count", "getCount"]
    }
  ],
  "structural_wrapper_fields": ["content", "getContent"],
  "output_wrapper_fields": ["getChemicalStack"],
  "output_mappings": [
    {
      "type": "fluid",
      "id": "example:byproduct",
      "amount_field": "byproductAmount"
    }
  ]
}
```

## 加载限制与排错

- 最多加载 128 个 profile；每个规范化 JSON 最多 10,000 字符。
- 非法资源 ID、类名或成员名会被忽略；无法读取的文件会记录服务端错误日志。
- 成员只能是 public 字段或 public 无参方法。
- profile 只描述结构，不会为机器补充能量、温度、转速或隐藏工艺条件。
- 数据包能正确解析但机器不接收时，应检查对应方块面是否公开了正确能力，以及机器是否还需要外部条件。

返回：[[整合包作者指南]]
