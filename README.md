🧠 Spring Boot + Ollama (Local AI Chatbot)
A simple Spring Boot app that connects to Ollama to run local AI models like gemma:2b, mistral, or phi, with no internet, no API keys, and no cloud dependencies.

📦 Requirements
Java 17+

Maven

Spring Boot

Ollama installed locally (v1.6+ recommended)

8 GB+ RAM (recommended)

🚀 Quick Start
1. 🧰 Install Ollama
Windows:
Download from https://ollama.com/download

2. 📥 Pull a Model (e.g. gemma:2b or mistral)
Choose one depending on your system's memory:

ollama pull mistral      # Better responses (needs ~6GB RAM)
4. ▶️ Run the Model in a Terminal

ollama run mistral
Leave this terminal open — it’s running the model server.
