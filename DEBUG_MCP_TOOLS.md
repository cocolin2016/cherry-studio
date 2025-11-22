# MCP 工具调试指南

## 已添加的调试日志

我在关键位置添加了以 `eidanlin` 开头的调试日志，帮助你追踪 MCP 工具为什么没有被使用。

### 步骤3：工具获取和过滤（ApiService.ts）

- **[步骤3-0]**: 没有启用的MCP服务器
- **[步骤3-1]**: MCP服务器过滤开始
  - 显示所有服务器、全局启用的服务器、Assistant配置的服务器
- **[步骤3-2]**: 最终启用的MCP服务器
  - 显示双重过滤后的结果（全局启用 ∩ Assistant启用）
- **[步骤3-3]**: 获取到的所有MCP工具
  - 显示所有可用工具的详细信息

### 步骤4：工具调用执行（McpToolChunkMiddleware.ts + mcp-tools.ts）

- **[步骤4-0]**: AI模型决定调用工具
  - 显示AI选择的工具和可用的工具列表
- **[步骤4-1]**: 开始调用MCP工具
- **[步骤4-2]**: 找到MCP服务器
- **[步骤4-3]**: 准备通过IPC调用工具
- **[步骤4-4]**: 工具调用成功
- **[步骤4-ERROR]**: 错误信息

## 如何查看日志

### 方法1：开发者工具控制台（推荐）

运行 `yarn dev` 后：

1. **渲染进程日志**（步骤3和步骤4的大部分日志）：
   - 在应用窗口中按 `Cmd+Option+I` (Mac) 或 `Ctrl+Shift+I` (Windows/Linux)
   - 打开开发者工具
   - 切换到 **Console** 标签
   - 在过滤框中输入 `eidanlin` 查看所有调试日志

2. **主进程日志**（IPC调用和MCP服务）：
   - 查看运行 `yarn dev` 的终端窗口
   - 主进程日志会输出到终端

### 方法2：日志文件

Cherry Studio 的日志文件位置：

```bash
# macOS
~/Library/Logs/cherry-studio/

# Windows
%USERPROFILE%\AppData\Roaming\cherry-studio\logs\

# Linux
~/.config/cherry-studio/logs/
```

查看日志文件：
```bash
# macOS
tail -f ~/Library/Logs/cherry-studio/main.log
tail -f ~/Library/Logs/cherry-studio/renderer.log

# 过滤 eidanlin 日志
grep "eidanlin" ~/Library/Logs/cherry-studio/*.log
```

## 调试流程

### 1. 检查服务器配置（步骤3-1）

查看日志确认：
- ✅ 你的MCP服务器在 `allMcpServers` 中
- ✅ 服务器的 `isActive = true`（在 `activedMcpServers` 中）
- ✅ 服务器在当前Assistant的 `assistantMcpServers` 中

**如果服务器不在列表中：**
- 检查设置页面是否正确添加了服务器
- 检查服务器是否被设置为 `isActive = true`
- 检查是否在对话界面点击了锤子图标启用该服务器

### 2. 检查最终启用的服务器（步骤3-2）

查看 `enabledMCPs`：
- ✅ 你的服务器应该在这个列表中
- ✅ 检查 `disabledTools` 是否禁用了你想用的工具

**如果服务器不在 enabledMCPs 中：**
- 说明服务器没有同时满足"全局启用"和"Assistant启用"两个条件

### 3. 检查工具列表（步骤3-3）

查看 `mcpTools`：
- ✅ 你的工具应该在这个列表中
- ✅ 检查工具的 `name`、`description` 是否正确
- ✅ 检查 `serverName` 是否匹配

**如果工具不在列表中：**
- 服务器可能启动失败
- 工具可能在 `disabledTools` 中被禁用
- 检查主进程日志是否有连接错误

### 4. 检查AI是否调用工具（步骤4-0）

如果工具在列表中但AI没有调用：
- 查看 `availableMcpTools` 确认工具已传递给AI
- 检查工具的 `description` 是否清楚描述了功能
- 尝试在对话中明确提到工具的功能关键词

**AI决策因素：**
- 用户输入的内容
- 工具的 `name` 和 `description`
- 工具的 `inputSchema`（参数定义）

### 5. 检查工具执行（步骤4-1 到 4-4）

如果AI调用了工具但失败：
- 查看 `[步骤4-2]` 确认服务器被找到
- 查看 `[步骤4-ERROR]` 了解错误原因
- 检查主进程日志中的详细错误信息

## 常见问题排查

### 问题1：工具列表为空（步骤3-3显示0个工具）

**可能原因：**
1. 没有启用任何MCP服务器
2. 服务器启动失败
3. 所有工具都被禁用

**解决方法：**
- 检查步骤3-1和3-2的日志
- 查看主进程日志中的服务器连接错误
- 在设置页面重启服务器

### 问题2：工具在列表中但AI不调用（有步骤3-3，没有步骤4-0）

**可能原因：**
1. 工具描述不够清晰
2. 用户输入与工具功能不匹配
3. AI模型不支持工具调用

**解决方法：**
- 改进工具的 `description`，明确说明功能和使用场景
- 在对话中明确提到需要使用的功能
- 确认使用的AI模型支持 Function Calling

### 问题3：AI调用工具但执行失败（有步骤4-0，但步骤4-ERROR）

**可能原因：**
1. 服务器连接断开
2. 工具参数错误
3. 工具执行超时

**解决方法：**
- 查看 `[步骤4-ERROR]` 的详细错误信息
- 检查主进程日志中的MCP服务错误
- 在设置页面重启服务器

## 示例日志输出

### 正常流程的日志：

```
eidanlin: [步骤3-1] MCP服务器过滤开始
  allMcpServersCount: 2
  activedMcpServersCount: 2
  assistantMcpServersCount: 1

eidanlin: [步骤3-2] 最终启用的MCP服务器
  enabledMCPsCount: 1
  enabledMCPs: [{ id: "xxx", name: "my-tool-server" }]

eidanlin: [步骤3-3] 获取到的所有MCP工具
  mcpToolsCount: 3
  mcpTools: [
    { id: "tool1", name: "search", serverName: "my-tool-server" },
    { id: "tool2", name: "fetch", serverName: "my-tool-server" },
    ...
  ]

eidanlin: [步骤4-0] AI模型决定调用工具 (Function Call)
  toolCallsCount: 1
  toolCalls: [{ name: "search", arguments: {...} }]

eidanlin: [步骤4-1] 开始调用MCP工具
  toolName: "search"
  serverName: "my-tool-server"

eidanlin: [步骤4-4] 工具调用成功
  toolName: "search"
  isError: false
```

## 清理调试日志

调试完成后，如果需要移除这些日志：

```bash
# 搜索所有 eidanlin 日志
grep -r "eidanlin:" src/

# 需要清理的文件：
# - src/renderer/src/services/ApiService.ts
# - src/renderer/src/utils/mcp-tools.ts
# - src/renderer/src/aiCore/legacy/middleware/core/McpToolChunkMiddleware.ts
```
