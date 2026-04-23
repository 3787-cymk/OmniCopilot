# 🚀 OmniCopilot – Agentic AI Assistant for Multi-Service Automation

OmniCopilot is an **AI-powered agent** that connects with multiple external services (like Google Workspace and Slack) to perform real-world tasks using natural language commands.
It goes beyond traditional chatbots by **executing actions** such as reading emails, scheduling meetings, and retrieving data across platforms.

---

## ✨ Features

* 🔗 Multi-service integration (Google Workspace, Slack)
* 🤖 Agentic AI workflows (task execution, not just responses)
* 📩 Email summarisation (Gmail integration)
* 📅 Meeting scheduling (Calendar integration)
* 💬 Slack interaction and automation
* 🔄 Read & write operations across services
* 🧠 Natural language command handling

---

## 🧠 How It Works

1. User gives a natural language command
   *(e.g., “Summarize my latest emails” or “Schedule a meeting tomorrow”)*

2. The AI agent:

   * Understands the intent
   * Decides which service/tool to use
   * Executes the required action via APIs

3. Returns the result to the user

---

## 🏗️ Tech Stack

* **Backend:** Python (FastAPI / Flask)
* **AI Layer:** LLM-based agent workflows
* **Authentication:** Google OAuth
* **Integrations:** Gmail API, Google Calendar API, Slack API
* **APIs:** RESTful services for task execution

---

## 🔐 Authentication

* Secure login using Google OAuth
* Access tokens used to interact with user-specific services
* Enables personalized and authorized actions

---

## 📦 Installation & Setup

```bash
# Clone the repository
git clone https://github.com/3787-cymk/OmniCopilot.git

# Navigate to project folder
cd OmniCopilot

# Create virtual environment
python3 -m venv venv
source venv/bin/activate   # Mac/Linux

# Install dependencies
pip install -r requirements.txt

# Run the server
uvicorn main:app --reload
```

---

## ⚙️ Usage

* Authenticate using Google account
* Connect services (Gmail, Calendar, Slack)
* Start giving natural language commands like:

  * “Summarize my unread emails”
  * “Schedule a meeting at 5 PM tomorrow”
  * “Fetch my latest Slack messages”

---

## 📌 Use Cases

* Personal productivity assistant
* Automated email management
* Cross-platform task execution
* Workflow automation using AI

---

## 🚀 Future Improvements

* Add more integrations (Notion, Discord, etc.)
* Voice command support
* Enhanced task planning and multi-step reasoning
* Better UI/UX for user interaction

---

## 👩‍💻 Author

**Archi Jain**
B.E. AI Student 

---

## ⭐ Project Highlights

* Demonstrates **Agentic AI concepts**
* Real-world **multi-service automation**
* Combines **AI + APIs + authentication**
* Focused on practical, scalable use cases

