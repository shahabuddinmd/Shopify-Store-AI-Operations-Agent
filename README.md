# 🛍️ Shopify Store AI Operations Agent (n8n + Gemini + Shopify API + Telegram)

An autonomous, conversational AI e-commerce operations and store admin agent built with **n8n**, **Google Gemini**, **Shopify Admin API**, **ImgBB**, and **Telegram**.

Store owners and support teams can manage their entire Shopify catalog, upload product images directly from chat, update/delete listings, check inventory, and handle customer orders conversationally via Telegram—backed by a **50-message context memory** and strict human-in-the-loop order confirmation guardrails.

---

## 🚀 Key Features

* **Two-Step Visual Product Creation:** Send a product photo directly in Telegram—the workflow automatically uploads it to **ImgBB**, stores the hosted URL in conversational memory, asks for product details (Title, Description, Type), and publishes the complete listing to Shopify.
* **Full CRUD Catalog Management:** Equipped with dedicated Shopify AI tools to **Create**, **Read (`Get All Products`)**, **Update**, and **Delete** products seamlessly through natural language commands.
* **Intelligent Order & Inventory Tracking:** Queries live product availability, pricing, and existing Shopify orders on demand.
* **Human-in-the-Loop Order Guardrails:** Enforces a strict verification protocol—summarizing product items, quantity, and customer shipping info, and requiring explicit user confirmation (`YES / Confirm`) before executing any order action.
* **Extended Conversational Memory:** Uses a 50-turn Window Buffer Memory keyed per Telegram chat ID so multi-step product uploads and customer inquiries stay in context.

---

## 🛠️ Tech Stack & Integrations

* **Workflow Orchestration:** n8n (LangChain AI Agent, Tool Calling, Filter, HTTP Request)
* **LLM Engine:** Google Gemini Chat Model
* **E-Commerce Platform:** Shopify Admin API (`shopifyTool` for Products & Orders)
* **Image Hosting:** ImgBB REST API (Multipart binary upload)
* **Interface & Notifications:** Telegram Bot API (`Telegram Trigger` with binary download & `sendMessage`)

---

## ⚙️ How It Works

1. **Multimodal Input Capture:** The **Telegram Trigger** receives text messages or binary photo uploads from the store admin or customer.
2. **Automated Image Hosting:** If an image is attached, the **HTTP Request** node uploads the binary file to **ImgBB** and extracts the public image URL.
3. **Smart Intent Routing:** The **Filter** ensures empty triggers are ignored and passes the message + image status to the **Gemini AI Agent**.
4. **Autonomous Tool Execution:** Depending on the request, the AI Agent selects from 5 connected Shopify tools (`Get All Products`, `Create Product`, `Update Product`, `Delete Product`, `Get Orders`) while respecting confirmation safety rules.
5. **Real-Time Response:** The agent sends a clear confirmation or catalog summary back to the user on Telegram.

---

## 📦 Setup & Installation

1. **Import Workflow:** Download `workflow.json` from this repository and import it into your n8n workspace.
2. **Configure Credentials:**
   * **Telegram Bot API:** Connect your bot token from `@BotFather` to the Trigger and Send nodes.
   * **Google Gemini API:** Add your Google AI Studio credentials to the `Google Gemini Chat Model` node.
   * **Shopify Access Token API:** Connect your Shopify Custom App Admin API access token to all 5 Shopify tool nodes.
   * **ImgBB API Key:** Replace `YOUR_IMGBB_API_KEY` in the `Upload Image to ImgBB` HTTP node with your free API key from [://imgbb.com](https://://imgbb.com/).
3. **Activate:** Turn on the workflow and start managing your Shopify store directly from Telegram!

---

### 👨‍💻 Built By
**MD SHAHABUDDIN**  
*AI Automation & Custom AI Agent Specialist*  
[GitHub](https://github.com/shahabuddinmd) | [LinkedIn](https://www.linkedin.com/in/shahabuddin-md)
