# crucible-anim

为 Foundry VTT v14 的 **Crucible** 系统补齐原生 VFX 未覆盖的动画。自用模组，需要下文列出的素材包。

- 设计文档：[`docs/DESIGN.md`](docs/DESIGN.md)
- 素材侦察记录：[`docs/ASSET-NOTES.md`](docs/ASSET-NOTES.md)

## 它做什么

Crucible 0.10.2 自带完整的 VFX 框架，但**内容**只覆盖一小部分：

| | 原生已实现 | 本模组补齐 |
| --- | --- | --- |
| 法术姿态 | 6 / 17（arrow, blast, fan, influence, ray, touch，且各自只认部分符文） | **11**：aspect, aura, cone, conjure, create, pulse, sense, step, strike, surge, ward |
| 符文 | 4 / 12（flame, frost, life, death） | **8**：control, earth, illumination, illusion, kinesis, oblivion, soul, storm |
| 武器攻击 | 仅弓弩（`projectile1/2`） | **全部近战** 12 类 |
| 默认动作 | 仅 `fall`（`canvas/vfx/landing.mjs`） | 12 个 |
| 天赋动作 | 0 | ≈ 218 个 |
| 状态效果 | 0 | 45 / 46（`dead` 刻意静默，由 `death` 槽出一次性血溅） |
| 音效 | 4 符文 + 弓弩（`assets/sfx`，**许可仅限系统内使用**） | 429 / 434 个动作 |

**暂不支持变格（inflection）。** `snapshot.mjs` 会记录该字段，但当前规则不使用它。v0.9 的覆盖说明有误。

v1.0.0 的实测规模：434 个动作 / 1977 条 cue / **画面素材 173 个、音效素材 126 个** /
兜底 cue 100 条（v0.9 是 307）。

粒子图集 `CrucibleVFX0.json` 里只有 death / life / frost / flame 四个符文的美术资源，
其余 8 个符文需要外部素材。

**不替换原生已实现的部分。** 判据是单一条件：原生链最终返回 `null` ⟺ 系统对该动作无动画。
不维护白名单，系统升级新增覆盖时本模组会自动让位。`test/native-boundary.test.mjs` 会检查这一条件是否仍与 Crucible 的实现一致。

## 架构

```
CrucibleAction#configureVFXEffect  ← 原型包装，运行在整条原生链之后
        ↓ 原生返回 null 才接管
    快照 → 兵库规则匹配 → FXPlan
        ↓ 写进 flags.crucible.metadata.cav
      聊天卡广播 → 每个客户端本地播放（不用 Sequencer socket）

ActiveEffect 创建/删除 → persist 槽（持续光环）/ death 槽（击杀爆发）
```

六个槽位：`cast` / `travel` / `impact` / `aftermath` / `persist` / `death`。
随机选材在出手端摇定并写成具体数值，播放层不做任何随机 —— 保证多客户端画面一致。

## 依赖

- **必需**：`sequencer` ≥ 4.2
- **素材**：`jb2a_patreon`、`eskie-effects`、`blfx-assets-pack01`、`psfx-patreon`、
  **`ggg`**（v1.0.0 新增，36% 的音效 cue 来自它）、**`soundfxlibrary`**

  缺少素材包时，对应动画或音效会被跳过，且不会显示警告。上述依赖已写入
  `module.json` 的 `relationships.requires`；`test/manifest.test.mjs` 检查素材引用与依赖声明是否一致。

- **MGS 音效**（`canim` 命名空间，120 条 cue）是 Data 下的**裸目录**不是模块，
  `module.json` 结构上挂不住它——素材得随世界一起走。这是既有的分发限制。

## 开发

```bash
npm test           # headless 测试
npm run index      # 重新生成 data/asset-index.json
npm run fixtures   # 重新生成 test/fixtures/
```

素材包升级后请运行 `npm run index` 和测试，检查是否存在失效的素材路径。

自动化测试检查接口调用和规则输出。渲染效果仍需在 Foundry 中检查，请在游戏内使用预览命令检查画面、位置和音效。

## 游戏内预览

选中一个 token、目标另一个 token，然后用聊天命令：

```
/canim-preview                    全部规则
/canim-preview slot:impact        只看某个槽位
/canim-preview filter:melee       只看匹配的规则
```

或在控制台：

```js
game.modules.get("crucible-anim").api.preview()
game.modules.get("crucible-anim").api.preview({slot: "persist"})
```

可通过预览命令或实际动作检查渲染效果。

另：任何一张由本模组接管的聊天卡，**右键 → 重放动画** 可以重播。

## 设置

模组设置里可关闭「启用动画」；Crucible 自己的 `enableVFX` 关闭时本模组同样不出手。
Crucible API 或 Sequencer 不可用时，模组会停用并提示 GM。
