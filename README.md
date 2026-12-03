# n8n Amazon Review Monitoring + AI Analysis to Feishu

An automated n8n workflow designed to periodically scrape Amazon product reviews, perform sentiment and pain-point analysis using the DeepSeek LLM, automatically sync the results to Feishu (Lark) Bitable, and send Feishu message notifications.

## 🎯 Features
- **Scheduled Monitoring**: Automatically runs at your configured intervals.
- **Data Scraping**: Calls RapidAPI to fetch the latest reviews for a specified ASIN.
- **Smart Routing**: Automatically categorizes reviews by star rating (≤3 stars as negative, ≥4 stars as positive).
- **AI Analysis**:
  - **Negative Reviews**: Extracts sentiment, core pain points, issue categories, and provides suggested action items for the operations team.
  - **Positive Reviews**: Extracts highlights, user sentiment, product categories, and a core summary.
- **Automated Sync**: Writes the analyzed structured data into Feishu Bitable.
- **Instant Notifications**: Pushes the analysis results of negative reviews to specified Feishu users.

## 🖼️ Workflow Preview
<img width="1270" height="627" alt="image" src="https://github.com/user-attachments/assets/6d46ff94-af65-4ede-8e94-f7be0acce8ef" /># 

## ⚙️ Quick Start

### Prerequisites
- A running n8n instance (Version 1.0+ recommended).
- **Network**: Ensure your n8n server has a stable internet connection to reach RapidAPI and Feishu API without being blocked by firewalls.
- **Accounts**:
  - [RapidAPI](https://rapidapi.com/) (Subscribe to the Real-Time Amazon Data API).
  - [DeepSeek](https://platform.deepseek.com/) (Obtain an API Key).
  - Feishu Custom App (Permissions for Bitable and sending messages are required).

### Deployment Steps
1. **Import Workflow**: Download the `.json` file from this repository and import it into n8n via `Workflows -> Import from File`.
2. **Configure AI Credentials**: Double-click the `DeepSeek Chat Model` node and bind your DeepSeek API credentials.
3. **Configure Amazon API**:
   - Double-click the `获取ASIN评论的API网页请求` node and bind your Header Auth credential in the Credential section (Name: `X-RapidAPI-Key`, Value: your RapidAPI Key).
   - In the Query Parameters, replace `YOUR_TARGET_ASIN` with the product ASIN you want to monitor.
4. **Configure Feishu Bitable**:
   - Double-click the `输出记录飞书表格（差评）` and `（好评）` nodes, and bind your Feishu Suite credentials.
   - Replace `YOUR_FEISHU_APP_TOKEN`, `YOUR_BAD_REVIEWS_TABLE_ID`, and `YOUR_GOOD_REVIEWS_TABLE_ID` in the node configurations.
   - **Note: Please ensure your Feishu Bitable field names match the JSON keys in the nodes exactly (case-sensitive, no extra spaces).**
5. **Configure Feishu Notification (Optional)**:
   - If you don't need Feishu message notifications, you can delete the `获取Token` and `发送消息节点` nodes.
   - If needed, fill in your Feishu App's `app_id` and `app_secret` in the `获取Token` node.
   - In the `发送消息节点` node, replace `YOUR_FEISHU_USER_ID` with your actual `user_id`.
6. **Activate Workflow**: Toggle the switch in the top right corner to save and activate.

---

## ❓ Troubleshooting (FAQ)

### 🔴 1. Feishu Bitable Errors

**1. Error: `FieldNameNotFound` or `Field does not exist`**
*   **Cause**: The JSON keys configured in the workflow do not match the column names in your Feishu Bitable.
*   **Solution**: Check the JSON body in the `输出记录飞书表格` node. For example, if the code says `"ASIN"`, your Feishu Bitable column must also be exactly `ASIN`. Pay attention to case sensitivity and avoid extra spaces.

**2. Error: `Forbidden` or `Permission Denied`**
*   **Cause**: The Feishu App does not have editing permissions for that specific Bitable.
*   **Solution**: Open your Feishu Bitable, click on `...` in the top right corner -> `Add Document App`, search for your Feishu Bot's name, add it, and grant "Can Edit" permissions.

**3. Error: `Invalid app_token` or `Invalid table_id`**
*   **Cause**: Incorrect identifiers for the Bitable were provided.
*   **Solution**: Open your Feishu Bitable and check the browser URL: `https://xxx.feishu.cn/base/[APP_TOKEN]?table=[TABLE_ID]`. Double-check that you copied everything completely.

### 🟡 2. RapidAPI Errors

**1. Error: `401 Unauthorized` or `403 Forbidden`**
*   **Cause**: The Header Auth credential is configured incorrectly, or the RapidAPI Key is invalid.
*   **Solution**: Check if the correct `X-RapidAPI-Key` is filled in the Credential. Go to the RapidAPI dashboard to confirm you have subscribed to the API (note that the free tier has usage limits).

**2. Error: `429 Too Many Requests`**
*   **Cause**: You have exceeded the request rate limit of the RapidAPI free tier.
*   **Solution**: Modify the trigger frequency in the `Schedule Trigger` node to reduce the number of requests.

### 🔵 3. AI Model (DeepSeek) Errors

**1. Error: `JSON.parse` parsing error / `Unexpected token`**
*   **Cause**: The LLM did not return pure JSON. It might have included Markdown symbols like ` ```json ` or explanatory text.
*   **Solution**: The workflow code already includes a regex cleanup (`replace('```json','')`). If it still fails, the Prompt might have been accidentally modified. Please restore the original Prompt and ensure it explicitly states: "**Output pure JSON only, do not include markdown code blocks.**"

**2. Error: `Invalid API Key` or `Insufficient Balance`**
*   **Cause**: DeepSeek account balance is low, or the Key is incorrect.
*   **Solution**: Log in to the DeepSeek platform, top up your account, and generate a new Key.

### 🟢 4. General n8n Node Errors

**1. Error: `Cannot read properties of undefined (reading 'xxx')`**
*   **Cause**: The upstream node did not pass the corresponding data. For example, the previous node didn't output `json.text`, but the next node is trying to parse it.
*   **Solution**: Go to the "Executions" history in n8n and check the output of the node immediately preceding the error. Try inserting a `Set` node in between, or temporarily hardcode the request body for testing.

**2. Feishu Message Error: `receive_id invalid`**
*   **Cause**: The type of `receive_id` (user_id, open_id, union_id, email) doesn't match the query parameter `receive_id_type`, or the ID doesn't exist.
*   **Solution**: The workflow defaults to `user_id`. Go to the Feishu Open Platform developer console to get your actual `user_id` and replace it.

---

## 🤝 Contributing & Feedback
If you encounter any other issues not covered here while running the workflow, feel free to open an Issue or submit a Pull Request to help improve this documentation!

## 📄 License
This project is licensed under the [MIT License](LICENSE).

🤝 Contributions and Feedback
If you encounter any issues not already covered here, please feel free to open an Issue or submit a Pull Request to help improve this documentation!

📄 License
This project is licensed under the MIT License.
