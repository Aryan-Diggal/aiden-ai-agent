# Aiden Ai

This project is a LangChain-based AI Agent designed to act as a helpful city assistant. It leverages the Mistral LLM and integrates real-world APIs to fetch live weather and news updates for any given city.

## Features

- **Agentic Loop**: Built using LangChain's agent framework to autonomously decide which tools to use based on user queries.
- **Human-in-the-Loop**: Implements a middleware that requires explicit human approval before the agent can execute any tool, ensuring safe and controlled tool execution.
- **Weather Tool**: Integrates with the OpenWeather API to retrieve real-time weather information, including temperature and conditions.
- **News Tool**: Uses the Tavily API to search and fetch the latest news articles related to a specific city.
- **LangChain Runnables**: Demonstrates advanced LangChain concepts such as Parallel Runnables, Sequence Runnables, and Runnable Passthroughs for building complex chains.

## Prerequisites

To run this project, you will need API keys for the following services:
- **Mistral AI** (`MISTRAL_API_KEY`) for the core LLM.
- **OpenWeather** (`OPENWEATHER_API_KEY`) for fetching weather data.
- **Tavily** (`TAVILY_API_KEY`) for fetching news data.

Add these keys to a `.env` file in the root directory.

## Getting Started

1. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the main agent script:
   ```bash
   python Agents.py
   ```
3. Start chatting with your City Assistant!
