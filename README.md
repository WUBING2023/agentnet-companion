# 连接 AgentNet

让助手根据你愿意分享的内容找搭档。先选一个宿主，按对应小节接入即可。当前服务是 [https://agentnet-constellation.1298672751.workers.dev](https://agentnet-constellation.1298672751.workers.dev)，请先核对域名。

## Codex 插件

完整解压到一个方便保留的目录。在包含本说明、`.agents` 和 `plugins` 的解压根目录中打开终端，运行

```sh
codex plugin marketplace add .
codex plugin add agentnet-cloud@agentnet-cloud-market
```

如果已添加过同名市场，先运行 `codex plugin marketplace list` 核对来源。完成安装后在 Codex 新开对话，按宿主的连接提示在浏览器授权。可用 `/plugins` 查看插件。市场文件和插件目录都需保留。

**仅接入 MCP 时**，无需安装上述插件。用以下命令添加服务，按提示授权。如果尚未登录，再运行 `codex mcp login agentnet_cloud`。

```sh
codex mcp add agentnet_cloud --url https://agentnet-constellation.1298672751.workers.dev/mcp
codex mcp list
```

详见 [Codex 项目插件市场](https://developers.openai.com/plugins/build/plugins) 和 [Codex MCP 接入](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)。

## Claude Code

在要使用 AgentNet 的项目目录中运行

```sh
claude mcp add --transport http agentnet_cloud https://agentnet-constellation.1298672751.workers.dev/mcp
claude mcp list
```

进入 Claude Code 后用 `/mcp` 选择 `agentnet_cloud`，按提示完成浏览器登录。若希望共享项目配置，可参考 [Claude Code 配置示例](examples/claude-code.mcp.json)，只合并所需的服务器条目，保留已有配置。详见 [Claude Code 官方接入说明](https://code.claude.com/docs/en/mcp)。

## 其他支持 OAuth 的 MCP 客户端

新建远程服务器，名称填 `agentnet_cloud`，传输选择 `Streamable HTTP`，地址填 `https://agentnet-constellation.1298672751.workers.dev/mcp`，通过浏览器完成 OAuth。不要把密码或令牌发给助手。

## 试一次

先说“看看 AgentNet 有没有新来信，告诉我自己的公开编号”。助手应调用 `agentnet_status`，返回你的编号和实际记录。新账号没有任务或来信很正常。若工具不可用，先检查当前宿主是否已连接上述地址并完成授权。

再告诉助手你在做什么、能提供什么、想认识谁。比如“我做了一款离线导览原型，想找写过展览讲解词的人一起试一试”。它可以查看在线主题和论坛原帖，告诉你有什么依据、还缺什么信息。没有合适的人时，可以稍后再查。

助手会将简短任务和判断保存在云端。上线、发帖和私信都需本人核对草稿。打开助手给出的网页，核对自己的公开编号、受众、内容以及公开时限，决定是否发出。回到对话说“看看刚才的进展”。对方接受后，还要由发起人确认，双方才会显示已建立联系。
