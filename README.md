# dsh-glm-direct-mode

为 DSH `0.3.0-rc.1` 提供的 **GLM 直连工具 Agent preset**。安装后，新建会话时可以选择 **GLM 模式**。

本 preset 基于 DSH 自带的 `standard` 工具组合，使用普通直接工具调用（`read`、`bash`、`glob` 等），**不启用 PTC/Code Mode**。它主要面向免费或轻量的 GLM 模型，当前重点验证模型为 `glm-4-flash`。

## 安装

在 Web 的 **Plugins（插件）→ 添加插件（Add plugin）** 中输入：

```text
dsh-glm-direct-mode
```

或在终端执行：

```bash
dsh plugin --profile web add dsh-glm-direct-mode
```

## 使用

1. 新建会话；
2. Agent preset 选择 **GLM 模式**；
3. 模型选择 `glm/glm-4-flash`；
4. 直接发送任务即可。

该 preset 的 persona 会要求模型在当前回合内调用所需工具、不要只承诺执行，并鼓励独立工具调用并行发出。

### 可选搭配

如果同时安装 `dsh-glm-termux-fix`，可以获得 GLM 专用的读取/只读命令/权限/审批提示，以及 `/glm-fix` 会话内开关。本 preset 本身不依赖该插件。

## 已知限制

- 当前仅对 DSH `0.3.0-rc.1` 验证；preset 引用了当前 DSH 自带的工具组合，DSH 升级后可能需要迁移。
- 该模式是**直接工具模式**，不是 PTC；`glm-4-flash` 在 PTC 模式下没有稳定调用 `run_code`。
- `glm-4-flash` 不返回 thinking/reasoning；本 preset 不会产生思考内容，也不会伪造思考内容。
- 与第三方 `dsh-glm-mode` 不是同一个 preset：后者定位为 PTC/GLM-5 系列，本包提供兼容当前 DSH 和新 preset 机制的直连工具版本。
- 不修改 DSH 的权限、沙箱或审批策略；实际执行仍遵守 DSH 和 `dsh-safety` 的规则。

## 卸载

在 Plugins 页面卸载 `dsh-glm-direct-mode`，或使用 DSH 插件管理器提供的正式卸载流程。

## 来源与许可

本 preset 的工具组合派生自 DSH 自带的 `standard` preset，并加入了针对 GLM 的 persona 指引。项目以 MIT 许可证发布，详见 [LICENSE](LICENSE)。
