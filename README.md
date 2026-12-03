# AI & Automation Portfolio

Selected projects by **Karrim Ashraf**, junior full-stack and AI automation developer based in Mansoura, Egypt. Available for full-time remote work.

**Stack:** n8n, GoHighLevel, OpenAI API, Pinecone, MCP, Flutter, Supabase, PostgreSQL, REST APIs, SQL

This is a selection of builds, not the full list. Workflow exports are in the [`workflows`](workflows) folder with credentials, personal data and IDs removed. Replace the placeholders (for example `YOUR_SHEET_ID`) and connect your own credentials in n8n before importing.

## Experience

**Freelance AI & Automation Developer**, Self-employed, June 2025 to present (remote)

Freelance developer building AI automation systems end to end with n8n: multi-agent assistants inside WhatsApp, Telegram and Facebook Messenger (text, voice and images in; replies in the same form), with an orchestrator and specialist sub-agents for email, calendar, web search and posting. Tools are exposed as MCP servers. The two projects listed first are the sales intelligence system and KAVYRO. Other builds include a RAG assistant with a synced vector index, and WhatsApp ordering and FAQ bots with Google Sheets and lead capture. Also worked hands-on with GoHighLevel for software and marketing companies.

## Projects

### 1. AI-Powered Sales Intelligence & Automation System
Independently designed and built from scratch in approximately two days for a software company. It discovers businesses by requested criteria and analyzes their websites for performance, UI/UX, feature gaps and potential needs. Multiple AI agents then prepare personalized outreach that is reviewed before sending. A separate workflow analyzes incoming replies, links them to business records through unique identifiers, identifies lead interest, continues conversations when appropriate, coordinates meeting times and schedules agreed meetings in Google Calendar. Business, outreach and meeting information is stored in a database.

### 2. KAVYRO: Multi-Tenant Gym Management System
Independently designed and developed with Flutter, Dart, Supabase and PostgreSQL, with role-specific workflows and access controls for gym operations. Currently in the deployment stage, not launched publicly.

### 3. Owner-Only WhatsApp AI Assistant
A personal assistant inside WhatsApp, built with n8n and the official WhatsApp Business Cloud API. Text, voice notes and images are handled: voice is transcribed, images are analyzed, and everything is normalized into one prompt for an orchestrator agent. The orchestrator routes to sub-agents for Gmail, Google Calendar, web search and social posting. Replies come back in the same form as received, including voice notes. A sender gate restricts it to its owner, and each chat has its own memory.

Workflows: [`46`](workflows/46-Voice_Text_Image_WhatsAppAgent.json), [`49`](workflows/49-WhatsApp_Multi-Agent_Voice_Text_Image.json), [`50`](workflows/50_WAgentEnhancement_Secured.json)


### 4. WhatsApp Order-Taking System for Restaurants
Built with n8n and Meta's official WhatsApp Business API. Customers order in chat and get replies there, each order is sent to the kitchen, and every order is stored in Google Sheets.

Workflow: [`41`](workflows/41-BOwner_GPT5.json)


### 5. MCP-Based Multi-Agent Personal Secretary on Telegram
Built with n8n. Text, voice notes and photos are normalized into one request, and an orchestrator routes it to email, calendar or web-research sub-agents. Replies come as text or voice. Tools are exposed as MCP servers and consumed by the sub-agents as MCP clients. A stronger model orchestrates while cheaper models execute, and each agent has its own memory.

Workflow: [`62`](workflows/62-_TelegramMultiAgent_MCP_Text_Voice_Image.json)


### 6. Natural-Language Outlook Assistant over MCP
A Telegram assistant that manages a Microsoft Outlook mailbox and calendar: send, reply, draft, delete, search email, folders and moves, plus create, update, delete and list events. An n8n orchestrator works with email and calendar agents, each with its own memory, over MCP servers. The calendar agent resolves the event ID before an update or delete, and multi-step requests run in sequence.

Workflow: [`Outlook MCP`](workflows/Outlook_Email_Calendar-Multi-Agents_MCP.json)


### 7. Self-Syncing RAG Assistant over PDF Reports
Built with n8n. A scheduled workflow keeps a Pinecone index in sync with Google Drive: it detects new files, splits and embeds them, and skips already processed ones using a Google Sheets ledger. Each document gets its own Pinecone namespace. The agent picks the namespace from the question, answers only from retrieved content, and says so when the answer is not in the documents.

Workflows: [`29`](workflows/29-RAG_Chatbot.json), [`30`](workflows/Couse30-_RAG_Chatbot.json), [`31`](workflows/31-_RAG_Chatbot.json), [`32`](workflows/Course32-_RAG_AI_Agent_FullySync.json)


### 8. Human-in-the-Loop Meeting Scheduler Bot
A Telegram bot that books one-to-one meetings from plain language. It asks one compact question for any missing details, looks up the employee's email in Google Sheets, shows a summary and waits for confirm, edit or cancel. It then creates the Google Calendar event (with a video link if remote), emails the employee, confirms in Telegram and resets memory. Stack: n8n, GPT-5-mini agent, Google Sheets, Google Calendar, Gmail.

### 9. Channel-Agnostic Agent Gateway: WhatsApp and Messenger
The same multi-agent assistant running on a self-hosted WhatsApp gateway (Evolution API) and Facebook Messenger (Graph API). The channel layer is abstracted so the orchestrator, sub-agents and memory stay identical. It handles text, voice and images with voice replies, and the self-hosted WhatsApp version restricts access to an allowed sender.

Workflows: [`53`](workflows/53_WAgentEnhancement_Evolution_API.json), [`55`](workflows/55_-_MessengerMultiAgent_Text_Voice_Image.json)


### 10. Customer FAQ Chatbot with Lead Capture
n8n chatbots for two companies that answer product questions from a Google Sheets knowledge base. A lead is captured only when the customer wants to buy: the bot asks for name and phone and emails the owner. Two builds on different models (OpenAI and Grok) were made to compare behavior.

Workflows: [`25`](workflows/25_Smart_Chatbot_For_Companies.json), [`26`](workflows/26_Comp_Company_Chatbot_Grok4.json), [`39`](workflows/39-GPT-Oss.json)

## Skills

Telegram, Evolution API, Facebook Messenger, OpenAI API, Pinecone, RAG, Model Context Protocol (MCP), WhatsApp, Speech Recognition, Google Sheets, AI Workflow Automation, AI Agents, Multi-agent Systems, Database Integration, Multi-Tenant SaaS, RBAC, REST APIs, SQL, Dart, Flutter, Supabase, PostgreSQL, n8n.

## Contact

LinkedIn: https://www.linkedin.com/in/karrim-ashraf-86043a43a
