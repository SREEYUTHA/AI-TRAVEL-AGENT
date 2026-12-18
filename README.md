# AI Travel Agent

An AI-powered travel planning application built with Python and Google Agent Development Kit (ADK). It helps users plan trips by gathering travel information, exploring destinations, comparing accommodation options, and generating personalized itineraries.

## Features

- **Flight Search:** Retrieve flight information between destinations.
- **Hotel Search:** Find hotels with pricing, ratings, and booking links.
- **Places Discovery:** Explore tourist attractions and sightseeing locations.
- **Weather Information:** Retrieve current weather conditions.
- **Route Information:** Calculate driving distance and estimated travel time.
- **Budget Calculator:** Estimate travel expenses and remaining budget.
- **Itinerary Generation:** Generate day-wise travel plans.
- **Booking Redirection:** Access external travel booking options.

## Tech Stack

- **Language:** Python
- **AI Framework:** Google ADK
- **LLM:** Gemini
- **Frontend:** Streamlit
- **APIs:** Aviationstack, SerpApi, Geoapify, Open-Meteo
- **Environment Management:** Python dotenv
- **Containerization:** Docker
- **Tool Integration:** Model Context Protocol (MCP) – planned integration

## Project Architecture

```text
AI Travel Agent
│
├── Streamlit Frontend
│
├── Google ADK Travel Agent
│
├── Travel Tools
│   ├── Flight Search
│   ├── Hotel Search
│   ├── Places Discovery
│   ├── Weather Information
│   ├── Route Calculation
│   ├── Budget Calculator
│   └── Itinerary Generator
│
└── External APIs
```

## Installation

**1. Clone the repository**

```bash
git clone <your-repository-url>
cd <project-folder>
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

**3. Activate the environment**

macOS / Linux:
```bash
source venv/bin/activate
```

Windows:
```bash
venv\Scripts\activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Configure environment variables**

Create a `.env` file and add the required API keys:

```env
GOOGLE_API_KEY=your_google_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
GEOAPIFY_API_KEY=your_geoapify_api_key
SERPAPI_KEY=your_serpapi_key
```

**6. Run the application**

```bash
streamlit run app.py
```

## Future Enhancements

- MCP-based integration for standardized tool communication.
- Improved flight pricing and availability integration.
- Enhanced budget optimization.
- Docker-based deployment.
- Additional travel services and integrations.

## Note

This project is under active development. Travel prices and availability retrieved from external APIs may change.

