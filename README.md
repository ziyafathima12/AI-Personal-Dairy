# 🤖 AI Personal Diary – Telegram Bot

An AI-powered personal diary chatbot built using **n8n, Google Gemini AI, and Telegram**. This project allows users to interact with an AI agent through Telegram and receive intelligent, AI-generated responses.

## ✨ Features

- 💬 Telegram-based chatbot interface.
- 🤖 AI-powered conversations using Google Gemini.
- ⚡ Automated workflow using n8n.
- 🧠 AI Agent to process user messages.
- 📩 Automatically sends AI-generated responses through Telegram.
- 🔄 Real-time message processing.

## 🛠️ Technologies Used

- **n8n** – Workflow automation.
- **Google Gemini AI** – AI language model.
- **Telegram Bot API** – Chatbot communication.
- **AI Agent** – Processes user messages and generates responses.

## 🔄 Workflow

1. User sends a message through Telegram.
2. Telegram Trigger receives the message.
3. The AI Agent processes the message.
4. Google Gemini generates an intelligent response.
5. The response is automatically sent back to the user through Telegram.

## 🏗️ Project Architecture

```text
Telegram User
      |
      v
Telegram Trigger
      |
      v
    AI Agent
      |
      v
Google Gemini AI
      |
      v
Generate Response
      |
      v
Telegram Bot
      |
      v
User Receives Reply
```

## ⚙️ Setup Instructions

### Prerequisites

- An n8n account or self-hosted n8n instance.
- A Telegram account.
- A Telegram Bot Token from BotFather.
- A Google Gemini API key.

### Installation

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Open your n8n instance.

3. Import the `personal diary.json` workflow.

4. Configure your Telegram Bot credentials.

5. Configure your Google Gemini API credentials.

6. Activate the workflow.

7. Open your Telegram bot and send a message to test it.

## 📂 Project Structure

```text
AI-Personal-Diary/
│
├── personal diary.json
└── README.md
```

## 🎯 Project Objective

The main objective of this project is to build an AI-powered conversational diary experience using workflow automation and generative AI. It demonstrates how AI agents can be integrated with messaging platforms to create interactive and automated applications.

## 🚀 Future Improvements

- Save diary entries automatically.
- Retrieve previous diary entries.
- Add daily summaries.
- Add mood tracking.
- Store conversations in a database.
- Provide personalized diary insights.

## 👩‍💻 Author

**Your Name**

---

⭐ If you find this project interesting, consider giving the repository a star!
