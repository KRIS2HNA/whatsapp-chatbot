# 🤖 AI WhatsApp Chatbot using n8n

An AI-powered WhatsApp chatbot built using **n8n workflows**, integrated with **LLMs (OpenAI / Hugging Face)** to enable natural language conversations, task automation, and intelligent responses on WhatsApp.

This project demonstrates how to design a **production-style automation architecture** using webhooks, AI agents, and external tools — ideal for portfolios, internships, and real-world use cases.

---

## 🚀 Features

- 💬 AI-powered WhatsApp chat using Large Language Models
- 🔗 Webhook-based WhatsApp integration (Twilio / Meta Cloud API)
- 🧠 Context-aware responses with optional chat memory
- ⚙️ Tool calling for automation (APIs, databases, apps)
- 📁 Modular n8n workflow structure
- 🧩 Easy to extend (RAG, voice, documents, scheduling)

---

## 🏗️ System Architecture

```
WhatsApp User
     |
     v
WhatsApp API (Twilio / Meta)
     |
     v
n8n Webhook Trigger
     |
     v
Message Parser
     |
     v
AI Agent (LLM)
     |
     v
Tools / APIs / Database
     |
     v
Response Formatter
     |
     v
WhatsApp Message Reply
```

---

## 📂 n8n Workflow Structure

```
📁 WhatsApp AI Bot
│
├── whatsapp-ai-main            # Main chatbot workflow
├── whatsapp-intent-router      # Intent classification & routing
├── whatsapp-tools              # Tool automation workflows
├── whatsapp-media-handler      # Image / audio handling
├── whatsapp-memory-handler     # Chat history storage
└── whatsapp-error-handler      # Error handling & logging
```

---

## 🔧 Core Workflow (Main Bot)

**Workflow Name:** `whatsapp-ai-main`

### Nodes Used
1. **Webhook** – Receives WhatsApp messages
2. **IF Node** – Checks message type (text/media)
3. **Set Node** – Extracts user message & phone number
4. **AI Node** – Generates response using LLM
5. **IF Node** – Determines if tool/action is required
6. **Tool Nodes** – API calls, DB operations (optional)
7. **Set Node** – Formats reply
8. **HTTP Request** – Sends reply back to WhatsApp

---

## 🧠 AI Configuration

- **LLM Options:**
  - OpenAI (GPT models)
  - Hugging Face Inference API

**Sample Prompt:**
```
You are a helpful WhatsApp AI assistant.
Reply concisely and clearly.
User message: {{message}}
```

---

## 🗄️ Memory & Storage (Optional)

- PostgreSQL / MySQL – Persistent chat history
- Google Sheets – Lightweight logging
- Redis – Short-term memory
- Vector DB (FAISS / Chroma) – Knowledge-based responses (RAG)

---

## 🔐 Environment Variables

Configure these in **n8n → Credentials / Environment**:

```
OPENAI_API_KEY=your_openai_key
WHATSAPP_TOKEN=your_whatsapp_token
PHONE_NUMBER_ID=your_phone_number_id
VERIFY_TOKEN=your_verify_token
```

---

## ▶️ How to Run

1. Install and start **n8n**
2. Create workflows as per structure
3. Configure WhatsApp Webhook URL in Twilio / Meta
4. Add API credentials in n8n
5. Activate workflows
6. Start chatting on WhatsApp 🎉

---

## 🧪 Example Use Cases

- Personal AI assistant on WhatsApp
- Customer support chatbot
- Appointment booking bot
- Data lookup and reporting
- Task automation via chat

---

## 📌 Resume Description

> Built an AI-powered WhatsApp chatbot using n8n workflows, integrating LLMs, webhooks, and automation tools to enable natural language interaction and task execution.

---

## 🔮 Future Enhancements

- 🎙️ Voice message support (Speech-to-Text)
- 📄 PDF / document understanding
- 🌍 Multi-language support
- 🤝 Multi-agent AI workflows
- 🔐 Role-based access control

---

## 📜 License

This project is for educational and portfolio purposes.

---

### 👤 Author
**Krishna Vamsi**  
Data Science & Machine