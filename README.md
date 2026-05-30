# AI Travel Planning Assistant Using LangChain

## Overview

AI Travel Planning Assistant is an agentic AI application that helps users plan trips intelligently. It uses LangChain, OpenAI GPT-4o-mini, Streamlit, and custom tools to provide travel recommendations, weather information, hotel suggestions, flight details, tourist attractions, and budget estimation.

## Features

* Flight search between cities
* Hotel recommendations
* Tourist place suggestions
* Real-time weather information
* Trip budget calculation
* AI-generated travel itineraries
* Interactive Streamlit web interface

## Technologies Used

* Python
* LangChain
* OpenAI GPT-4o-mini
* Streamlit
* JSON Datasets
* Open-Meteo API

## Project Workflow

1. Load travel datasets from JSON files.
2. Create custom LangChain tools.
3. Initialize the LLM.
4. Build a Tool Calling Agent.
5. Process user travel requests.
6. Generate personalized travel plans.
7. Display results through Streamlit UI.

## Installation

```bash
pip install -r requirements.txt
```

## Run the Application

```bash
streamlit run app.py
```

## Sample Query

Plan a 3-day trip from Delhi to Goa. Include flights, hotels, places to visit, weather information, and total budget.

## Author

Gauri Shukla
B.Tech CSE Project
