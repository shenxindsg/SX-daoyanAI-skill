# Cherry Studio MCP 安装与使用简易教程

本说明只在用户明确选择 Blender 预演或其他外接 MCP 能力时读取。它不改变核心导演 Skill 的纯文字流程。

## 什么时候需要 MCP

MCP 用于让 Cherry Studio 的 Agent 调用外部工具。对本技能包而言，只有需要在 Blender 内读取场景、搭建灰模、设置相机/关键帧、截图或导出 playblast 时，才需要 Blender MCP。普通导演、六宫格、提示词和文本审核不需要 MCP。

## 安装前检查

1. 确认已安装 Blender，以及所选 Blender MCP 的**官方** Blender 插件与 MCP Server；不同项目的命令、参数和工具名并不相同，禁止凭名称猜测配置。
2. 在 Cherry Studio 打开〖设置 → 环境依赖〗，按 MCP Server 的官方说明确认所需运行时（常见为 `uv` 或 `Bun`）已可用。
3. 准备 MCP Server 官方提供的配置：本地命令/参数/环境变量，或远程 URL。不要把 API Key、Token 或密码写进 Skill、导演稿、截图或公开仓库。

## 在 Cherry Studio 添加并开启 MCP

1. 打开〖设置 → MCP → MCP 服务器 → 添加〗。
2. 按官方配置选择连接方式：本地服务通常为 STDIO，远程服务通常为 SSE 或流式 HTTP；填写名称、命令/URL、参数和必要环境变量后保存。
3. 打开该服务器的启用开关，等待状态正常；进入详情页核对它实际提供的工具、参数和权限。连接失败先查看服务器日志，勿反复猜测参数。
4. 打开〖工作 → 智能体 → 编辑 → MCP〗，只为当前导演 Agent 启用这个服务器。修改绑定后，新发一条消息让运行时加载工具。
5. 打开 Blender，按该 Blender MCP 插件的官方说明启用插件并建立连接；再由 Agent 执行只读连接检查。未连接时停止预演，不影响纯文字导演任务。

## 自动安装选项

Cherry Studio 的 MCP 自动安装功能要求版本不低于官方规定的 `v1.1.18`，且仍属测试功能。它可帮助发现和添加部分 MCP Server，但 Blender MCP 往往还需要插件、Blender 版本和本地路径等人工配置；因此优先使用上面的“官方配置手动添加”流程。自动安装后仍必须核对服务状态、实际工具、权限和 Agent 绑定。

## Blender MCP 最小验收

仅在实际工具列表中同时存在等价能力时，才可开始预演：

- 获取连接状态；
- 读取当前场景；
- 执行 Blender Python 或等价的受控场景修改；
- 截图/查看当前画面；
- 导出 playblast 或通过受控脚本导出预演。

工具名称可能不同。先建立“能力名称 → 当前实际工具名”的映射；缺少任一项时，只输出缺项和人工处理建议，不假装已完成预演。

## 使用与安全

- 每次改动前先读取场景；每次可见改动只做一个逻辑步骤，改后截图确认。
- 用户手动指定的 `.blend` 默认只读；修改写入独立候选文件。
- 涉及安装、注册 MCP、创建/修改 `.blend`、渲染、导出或外部写入时，先取得用户明确授权。
- 预演只输出中性灰代理、机位、走位和动作节拍；不得把最终美术、颜色、五官、网格、文字、UI 或水印带入交接预览。

## 官方资料

- [Cherry Studio：MCP 与外部工具](https://www.cherryai.com.cn/docs/zh-cn/advanced-basic/extensions/mcp/)
- [Cherry Studio：自动安装 MCP](https://docs.cherry-studio-ai.com/advanced-basic/mcp/auto-install)
- [Cherry Studio：环境依赖](https://cherryai.com/docs/zh-cn/pre-basic/settings/env-dependencies/)
