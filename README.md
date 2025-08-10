# LangGraph-Autonomous-Agent
An autonomous LangGraph-based AI chatbot with memory, human-in-the-loop review, and Google Search integration. The agent can independently decide when to call tools, remember past conversations, and interact in an ongoing dialogue. I also intergrated LangSmith for obsevability and Monitoring the Tokens cost and tracing.
An autonomous LangGraph-based AI chatbot with memory, human-in-the-loop review, and Google Search integration.  
This agent can independently decide when to use tools, return to the LLM for processing, and keep a persistent conversation history.

🚀 Features

- **Autonomous Decision Making**  
  The agent dynamically decides when to call tools (e.g., Google Search) and when to directly respond.

- **Tool Integration**  
  Built-in Google Search Tool to fetch real-time information.

- **Memory Persistence**  
  Remembers the entire conversation context to provide coherent, context-aware answers.

- **Human-in-the-Loop**  
  Can request human approval before sending outputs.

- **Continuous Conversation**  
  Keeps answering questions without losing context until you end the session.

---

 🛠 Tech Stack

- **[LangGraph]
- **LangChain**
- **Chatgroq API** (or other LLMs compatible with LangChain)
- **Python 3.9+**
- **Google Search Python Library**


