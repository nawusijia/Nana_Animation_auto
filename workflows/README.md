# T8 老师工作流来源与本地适配

本仓库收录的以下五套 H3 工作流，原始工作流与技术方案均来源于 **T8 老师（T8mars）**。感谢 T8 老师的分享与持续维护。

- 原项目：https://github.com/T8mars/comfyui-minimax-h3-audio-T8
- 原作者主页：https://github.com/T8mars
- 上游许可：https://github.com/T8mars/comfyui-minimax-h3-audio-T8/blob/main/LICENSE
- 随附上游许可声明：[LICENSE-T8](LICENSE-T8)。T8 派生资源不因本应用根目录的 MIT 许可证而被重新许可；使用者还需遵守各模型、LoRA 和第三方节点的各自条款。未打包模型权重或上游插件源码。

Nana 的工作是导演台集成、本地兼容适配、档位配置及测试，不是这些工作流的原创作者。本页和来源声明应随模板一起保留。

| 文件 | 来源 / 用途 | 验证范围 |
| --- | --- | --- |
| rapid-hd-v3.api.json | T8 老师 · 极速高清 V3 | 原有 15 秒系列 |
| balanced-v2.api.json | T8 老师 · 文武双修均衡 V2 | 原有 15 秒系列 |
| combat-v2.api.json | T8 老师 · Combat V2 | 原有 15 秒系列 |
| experimental-20s/long20-low.api.json | T8 老师 · 文武双修低档，本地适配 | 20秒，Ref2VA，672×384，4+3步 |
| experimental-20s/long20-hybrid.api.json | T8 老师 · Hybrid + Motion Repair V2 + VBVR，本地适配 | 20秒，Ref2VA，1120×640 |

## 新增20秒模板怎么用

两份文件是 **ComfyUI API 格式实验模板**，不是可直接拖入画布的 UI 格式。先安装兼容节点和对应模型，替换 `YOUR_REFERENCE_IMAGE.png`、`YOUR_PROMPT` 等占位内容，再通过 ComfyUI API 或兼容的 API 工作流工具使用。模板中的模型名称以 Loader 配置为准；不包含任何素材或模型下载凭据。

**它们尚未接入本开源应用的自动 Sequence 规划、时长门禁和自动执行。公开应用仍按原来的 H3 5～15秒合同运行。** 不要只改时长下拉框便宣称已完成20秒全链路集成。旧四档及其历史别名保持不变。

仅验证20秒、16:9、带参考图的 Ref2VA 路线。没有验证25～30秒、原生1080P、纯文生视频或首帧图生视频；软件缩放的展示尺寸不是原生分辨率。历史单次 RTX 5090 测试：低档约83秒，Hybrid约285秒，不是速度承诺，不同版本及素材耗时会变化。

## 本地适配与依赖

- 测试适配版旁路了需要额外编译扩展的 SolAttnMiniMax；不能视作原版 SolAttn 加速验证。
- 移除云平台专用出口，改成本地 VHS_VideoCombine；未验证云端增强功能。
- Hybrid 使用 `H3_VBVR_Pro_attn_only.safetensors`，与原图中的 `_r` 文件名不同，不宣称二者权重相同。
- 除基础 H3/T8、KJ/Sage Attention、VHS 等节点外，新模板还依赖 `MiniMaxH3SemanticBridgeConfigT8`、`MiniMaxH3SemanticBridgeApplyT8`、`MiniMaxH3ChunkFeedForwardT8Advanced` 等。安装兼容的 T8 节点版本并检查 `/object_info`；不要靠跳过缺失节点改变工作流语义。
- Semantic Bridge 模型需自行按上游说明安装。已验证版本不等于上游最新版本；请在隔离环境检查节点接口及模型名称兼容性，勿覆盖既有可用安装。

发布前检查包括：JSON与连线完整性、素材占位化、私人路径扫描；新20秒生成器的时长与Ref2VA绑定测试在集成端通过。此公开模板发布没有额外提交视频生成，不代表所有环境均可直接运行。
