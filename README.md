🧭 AI Travel Planner — Powered by CrewAI, Ollama & Streamlit
🧠 Intelligent multi-agent travel planning using local LLMs

Plan trips, discover destinations, and get personalized travel guides — all powered by CrewAI agents running offline via Ollama.

🚀 Features

🏙️ Smart travel planning — generates complete travel itineraries.

🎯 Personalized suggestions — adapts to user interests (food, art, nature, etc.).

🌐 Live web search — fetches the latest information via DuckDuckGo or Serper.dev.

🧩 Multi-agent system — separate experts collaborate:

🗺️ location_expert → suggests destinations

🧑‍✈️ planner_expert → plans itinerary

🧑‍🎤 guide_expert → lists fun activities

💬 Streamlit interface — chat-style travel assistant.

💻 Runs locally using Ollama (no API keys or cloud costs).

🧰 Tech Stack
Component	Description
🧠 CrewAI	Agent framework for multi-LLM coordination
🤖 Ollama	Local LLM runtime (e.g., Llama 3, Mistral)
🧩 LiteLLM	Unified LLM client used by CrewAI
🔍 DuckDuckGo / Serper.dev	Web search tools for live data
🧑‍💻 Streamlit	Frontend UI for user interaction
🐍 Python 3.10+	Core programming language
🏗️ Project Structure
AgenticAI_proj/
│
├── myapp.py                     # Streamlit app entry point
├── TravelAgents.py              # Defines all CrewAI agents
├── TravelTasks.py               # Defines tasks each agent performs
├── requirements.txt             # Python dependencies
└── README.md                    # Project documentation

🤖 Agents Overview
🗺️ location_expert

Role: Suggests top travel destinations.

Goal: Recommend travel locations based on season, region, and budget.

Tools: Web search API.

🧑‍✈️ planner_expert

Role: Builds itineraries.

Goal: Create multi-day travel plans with activities and time slots.

Tools: None (relies on reasoning).

🧑‍🎤 guide_expert

Role: City Local Guide.

Goal: Recommend things to do based on user interests.

Tools: Web search (DuckDuckGo/Serper).