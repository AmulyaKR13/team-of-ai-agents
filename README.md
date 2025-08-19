# Team of AI Agents (with XAgent Integration)

This is a fork of the [L3AGI framework](https://github.com/l3vels/team-of-ai-agents) with modifications to replace the **LangChain ReAct Agent** with [OpenBMB’s XAgent](https://github.com/OpenBMB/XAgent).

---

## 🚀 Integration Note

✅ This fork integrates **XAgent** into the L3AGI framework.  
- The original `agent.run(...)` calls from LangChain’s ReAct agent are now replaced with a wrapper around XAgent.  
- A helper script runs XAgent as a subprocess and returns results into L3AGI.  

👉 For full details, including setup, usage, screenshots, and testing:  
[INTEGRATION_REPORT.md](./INTEGRATION_REPORT.md)

---

## 📂 Project Structure (important additions)

apps/
└── server/
└── xagent_integration.py # new helper for XAgent
apps/dialogue_agent_with_tools.py # modified to call XAgent
test_xagent_integration.py # standalone integration test
docs/screenshots/ # proof screenshots
INTEGRATION_REPORT.md # detailed report

yaml
Copy
Edit

---

## 🛠️ Setup

### 1. Clone this repo
```bash
git clone https://github.com/<your-username>/team-of-ai-agents.git
cd team-of-ai-agents
git checkout feature/replace-react-agent-with-xagent
2. Clone and configure XAgent
bash
Copy
Edit
cd ..
git clone https://github.com/OpenBMB/XAgent.git
cd XAgent

python -m venv .venv
.venv\Scripts\activate    # Windows
pip install -r requirements.txt
Add your OpenAI key to assets/config.yml:

yaml
Copy
Edit
openai:
  api_key: "sk-xxxx"
▶️ How to Run
🔹 Standalone test (quick check)
bash
Copy
Edit
cd C:\Users\vinu\projects\team-of-ai-agents
python test_xagent_integration.py
Expected:

yaml
Copy
Edit
SUCCESS: True
MESSAGE:
[INFO] Result: Hello!
RECORD DIR: C:\Users\vinu\projects\XAgent\running_records\...
🔹 Full framework
bash
Copy
Edit
cd C:\Users\vinu\projects\team-of-ai-agents
docker compose up --build
Open the UI or send a test prompt.
Now all agent responses are powered by XAgent.

🖼️ Screenshots
Screenshots proving integration can be found here:

docs/screenshots/xagent_demo.png → terminal test output

docs/screenshots/docker_logs.png → L3AGI run logs

docs/screenshots/github_branch.png → GitHub repo view

📌 Credits
L3AGI Framework

OpenBMB XAgent

Maintainer of this fork: <your-name>

yaml
Copy
Edit

---

## ✅ Next Steps for You
1. Open your repo’s README in VS Code or Notepad:  
   ```powershell
   notepad "C:\Users\vinu\projects\team-of-ai-agents\README.md"
Replace the entire file with the above content.

Save → Commit → Push:

powershell
Copy
Edit
git add README.md
git commit -m "Final README with XAgent integration details"
git push origin feature/replace-react-agent-with-xagent


