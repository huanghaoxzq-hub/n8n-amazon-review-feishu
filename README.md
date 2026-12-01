n8n 亚马逊评论监控 + AI 分析同步飞书

基于 n8n 的自动化工作流，用于定时抓取亚马逊商品评论，通过 DeepSeek 大模型进行情感与痛点分析，并自动将结果同步至飞书多维表格，同时发送飞书消息通知。

## 🎯 功能概述
- **定时监控**：按设定的时间周期自动运行。
- **数据抓取**：调用 RapidAPI 获取指定 ASIN 的最新评论。
- **智能分流**：自动判断评论星级（≤3星为差评，≥4星为好评）。
- **AI 分析**：
  - **差评**：提取情感倾向、核心痛点、问题分类，并给出运营建议动作。
  - **好评**：提取好评亮点、用户情感、产品分类及核心摘要。
- **自动化同步**：将分析后的结构化数据写入飞书多维表格。
- **即时通知**：将差评分析结果推送到飞书指定用户。

## 🖼️ 工作流预览
<img width="1270" height="627" alt="image" src="https://github.com/user-attachments/assets/6d46ff94-af65-4ede-8e94-f7be0acce8ef" /># 

⚙️ 快速开始
1. 前置要求
一个运行中的 n8n 实例（建议版本 1.0+）。

--网络环境：由于需要请求 RapidAPI 和飞书 API，请确保你的 n8n 服务器网络畅通，没有被墙。

--账号注册：

RapidAPI（订阅 Real-Time Amazon Data 接口）。

DeepSeek（获取 API Key）。

飞书企业自建应用（需开通多维表格、发送消息相关权限）。

2. 部署步骤
导入工作流：下载本仓库的 .json 文件，在 n8n 中点击 Workflows -> Import from File 导入。

--配置 AI 凭证：双击 DeepSeek Chat Model 节点，绑定你的 DeepSeek API 凭证。

--配置 Amazon API：

--双击 获取ASIN评论的API网页请求 节点，在 Credential 中绑定你的 Header Auth 凭证（Name 填 X-RapidAPI-Key，Value 填你的 RapidAPI Key）。

--在 Query Parameters 中，将 YOUR_TARGET_ASIN 替换为你想要监控的商品 ASIN。

--配置飞书表格：

  双击 输出记录飞书表格（差评） 和 （好评） 节点，绑定飞书 Suite 凭证。

  替换节点 URL 中的 YOUR_FEISHU_APP_TOKEN、YOUR_BAD_REVIEWS_TABLE_ID、YOUR_GOOD_REVIEWS_TABLE_ID。

  注意：请务必确保你的飞书表格字段名与节点中 JSON 的键名完全一致。

--配置飞书通知（可选）：
  
  如果不需要飞书消息通知，可以直接删除 获取Token 和 发送消息节点。

  如果需要，请在 获取Token 节点填入你的飞书应用 app_id 和 app_secret。

  在 发送消息节点 中，将 YOUR_FEISHU_USER_ID 替换为你自己的 user_id。

  激活工作流：点击右上角开关，保存并激活。

❓ 常见问题排查 (FAQ)
🔴 一、飞书多维表格相关报错
1. 报错 FieldNameNotFound 或 字段不存在

原因：工作流中配置的 JSON 键名，与你在飞书表格中设置的列名不匹配。

解决：检查 输出记录飞书表格 节点的 JSON 请求体。例如代码里写的是 "ASIN"，你的飞书表格列名也必须是 ASIN，注意大小写和不要多打空格。

2. 报错 Forbidden 或 无权限

原因：飞书应用没有该多维表格的编辑权限。

解决：打开你的飞书多维表格，点击右上角的 ... -> 添加文档应用，搜索你的飞书机器人名称并添加，赋予“可编辑”权限。

3. 报错 Invalid app_token 或 Invalid table_id

原因：填错了多维表格的标识符。

解决：打开飞书多维表格，查看浏览器 URL：https://xxx.feishu.cn/base/【APP_TOKEN】?table=【TABLE_ID】，仔细核对是否复制完整。

🟡 二、RapidAPI 接口相关报错
1. 报错 401 Unauthorized 或 403 Forbidden

原因：Header Auth 凭据未正确配置，或者 RapidAPI Key 失效。

解决：检查 Credential 中是否填写了正确的 X-RapidAPI-Key。去 RapidAPI 后台确认是否已经订阅了该 API（免费版有调用次数限制）。

2. 报错 429 Too Many Requests

原因：超出了 RapidAPI 免费套餐的请求频率限制。

解决：修改 Schedule Trigger 节点的触发频率，降低请求次数。

🔵 三、AI 大模型 (DeepSeek) 相关报错
1. 报错 JSON.parse 解析错误 / Unexpected token

原因：大模型没有按照要求返回纯 JSON，而是返回了包含 ```json 等 Markdown 符号的文本，或者返回了中文字符说明。

解决：工作流代码中已经写了正则表达式清洗 (replace('```json',''))，如果仍然报错，可能是 Prompt 被意外修改。请恢复原始的 Prompt，并确保里面强调了“只输出纯 JSON，不要包含 markdown 代码块”。

2. 报错 Invalid API Key 或 额度不足

原因：DeepSeek 账号余额不足或 Key 填错。

解决：登录 DeepSeek 开放平台充值并重新生成 Key。

🟢 四、n8n 节点通用报错
1. 节点报错 Cannot read properties of undefined (reading 'xxx')

原因：上游节点没有传递过来对应的数据。例如上一节点没有输出 json.text，但下一节点试图去解析它。

解决：点击 n8n 节点的“执行历史（Executions）”，查看报错节点的上一级节点输出了什么。你可以尝试在数据流中间插入一个 Set 节点，或者临时将请求体固定写死进行测试。

2. 飞书消息发送报错 receive_id invalid

原因：receive_id 的类型（user_id, open_id, union_id, email）与查询参数 receive_id_type 不匹配，或者该 ID 不存在。

解决：工作流中默认使用 user_id。请去飞书开放平台后台获取你自己的真实 user_id 替换。

🤝 贡献与反馈
如果你在运行过程中遇到了其他未收录的问题，欢迎在 Issue 中提出，或者提交 Pull Request 完善这份文档！

📄 许可证
本项目采用 MIT License 许可。
