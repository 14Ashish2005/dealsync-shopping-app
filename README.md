# DealSync: Agentic AI Shopping Assistant

> An AI shopping assistant that helps you search, compare and choose products, by text, voice or photo.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-Groq-1C3C3C)

DealSync combines a FastAPI backend, a React frontend and a LangChain shopping agent running on Groq. It is a demo project: no payments are collected and nothing is bought from real retailers.

**Live app:** https://dealsync-shopping-app.vercel.app/

![DealSync dashboard](docs/screenshots/dashboard.png)

## Features

- **Smart search:** describe what you want in plain language and get ranked offers
- **Image search:** upload a photo to find matching products
- **Product comparison:** compare products side by side
- **Chat assistant:** ask shopping questions by text or voice, and manage your cart
- **Cart and orders:** add items and place demo orders
- **Google sign-in:** session-based authentication

## How it works

```mermaid
flowchart LR
    U[User] --> F[React frontend]
    F --> B[FastAPI backend]
    B --> A[LangChain agent on Groq]
    B --> D[(SQLite)]
    A --> D
    B --> G[Google OAuth]
```

## Screenshots

| Home | AI Assistant |
|---|---|
| ![Home page](docs/screenshots/home.png) | ![AI assistant](docs/screenshots/ai-assistant.png) |
| **Shop by Image** | **Compare** |
| ![Shop by image](docs/screenshots/shop-by-image.png) | ![Compare products](docs/screenshots/compare.png) |
| **Cart** | **Demo order** |
| ![Cart](docs/screenshots/cart.png) | ![Demo order confirmation](docs/screenshots/demo-order.png) |

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, Vite, React Router |
| Backend | Python, FastAPI, SQLAlchemy |
| AI | LangChain, Groq |
| Database | SQLite (PostgreSQL driver included) |
| Auth | Google OAuth (Authlib) |

## Project structure

```
backend/          FastAPI app, search, comparison, cart, visual search, tests
frontend/         React + Vite client
shopping_agent.py LangChain shopping agent
reviews_api.py    Product rating helpers
setup_db.py       Database schema
```

## Getting started

### Prerequisites

- Python 3.11 or later
- A recent Node.js LTS release and npm
- A [Groq API key](https://console.groq.com/keys)
- Google OAuth client credentials, with `http://localhost:8000/auth/google/callback` as an authorised redirect URI

### 1. Clone and install

```bash
git clone https://github.com/14Ashish2005/dealsync-shopping-app.git
cd dealsync-shopping-app
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt
```

### 2. Add your keys

Create `.env` in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Create `.streamlit/secrets.toml` (the backend reads Google sign-in settings from here in development):

```toml
[auth]
client_id = "your_google_client_id"
client_secret = "your_google_client_secret"
cookie_secret = "a_long_random_string"
server_metadata_url = "https://accounts.google.com/.well-known/openid-configuration"
```

Both files are ignored by Git. Never commit real keys.

### 3. Create the databases (first run only)

```bash
python -m backend.initialize_sqlite --business-database store.db --authentication-database backend/auth_sessions.db
```

### 4. Run the backend

```bash
uvicorn backend.main:app --reload --port 8000
```

### 5. Run the frontend

By default, `frontend/vite.config.js` proxies requests to the **deployed** backend. To use your local one, change the three proxy targets (`/api`, `/auth`, `/health`) to `http://localhost:8000`.

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5174.

## Tests

From the project root:

```bash
python -m unittest discover -s backend/tests
```

## Team

- Ashish Kumar
- Kumar Priyanshu
- Deepika Kumari
- Swastika Jana

Built as an internship project at Narula Institute of Technology (CSE-AIML), under the guidance of Rohit Prasad.
