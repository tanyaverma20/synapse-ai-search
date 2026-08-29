<div align="center">

# Synapse AI — Knowledge Search & Active Recall Engine

**An AI-powered knowledge engine that synthesizes structured answers and automatically generates active-recall quizzes.**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=google-gemini&logoColor=white)](https://ai.google.dev)

</div>

---

## Overview

**Synapse AI** is a full-stack AI knowledge and active-recall learning platform. Users input natural-language questions to receive clear, structured Markdown answers synthesized by **Google Gemini**. To bridge the gap between reading information and retaining it, Synapse AI includes an **Active Recall Quiz Mode** that dynamically converts generated responses into interactive multiple-choice quizzes.

The system features a decoupled architecture: a **Flutter Web** client for responsive user interactions and a **FastAPI** REST backend for prompt orchestration, LLM interfacing, and JSON response sanitization. Search query pairs, quiz scores, and active recall streaks are saved locally on the client to enable continuous self-evaluation.

---

## Key Features

- **AI-Powered Answer Synthesis**: Processes natural-language queries through Google Gemini (`gemini-3.6-flash`) to generate structured responses.
- **Rich Markdown Rendering**: Renders headers, bullet points, numbered lists, blockquotes, inline code, and code blocks using `flutter_markdown`.
- **Interactive MCQ Quiz Generation**: Generates 3-question multiple-choice quizzes directly from generated answers for active recall testing.
- **Structured LLM Output Parsing**: Formats and sanitizes LLM JSON output to construct validated client-side quiz models.
- **Score & Streak Tracking**: Evaluates user answers in real-time, increments current active recall streaks, and persists high scores across sessions.
- **Local Search History**: Saves the 20 most recent query-answer pairs locally for immediate retrieval.
- **Responsive Navigation UI**: Features a collapsible sidebar navigation drawer optimized for desktop and mobile web viewports.
- **Resilient REST Client**: Implements 25-second HTTP request timeouts, input validation, and user-friendly error fallbacks.

---

## How It Works

1. **User Query**: The user enters a question into the Flutter Web search interface.
2. **Answer Endpoint (`/chat`)**: The client sends an HTTP POST request containing `{"query": "..."}` to the FastAPI `/chat` endpoint.
3. **LLM Synthesis**: FastAPI constructs an engineered prompt and calls `gemini-3.6-flash`. Gemini returns a Markdown-formatted response string, which FastAPI wraps in a `ChatResponse` model and returns to the client.
4. **Markdown Display & History**: The Flutter client renders the Markdown content on the screen and appends the query-answer pair to `shared_preferences` storage (capped at 20 items).
5. **Quiz Generation Endpoint (`/generate-quiz`)**: When the user clicks **Generate Quiz**, the client sends the answer text `{"text": "..."}` to the `/generate-quiz` endpoint.
6. **JSON Sanitization**: FastAPI prompts Gemini for a strict 3-question MCQ JSON format, strips markdown code fences if present, parses the JSON payload, and returns the structured question set.
7. **Active Recall Execution**: The Flutter `QuizPage` renders the interactive quiz. Selecting an option validates correctness, updates the user's score, increments the active streak, and saves any new peak streak value (`best_streak`) to local storage.

---

## System Architecture

```mermaid
flowchart LR
    A[Flutter Web Client] -->|HTTP POST /chat| B[FastAPI Backend]
    A -->|HTTP POST /generate-quiz| B
    B -->|Generative AI SDK| C[Google Gemini API]
    C -->|Markdown / JSON Output| B
    B -->|JSON Response| A
    A -->|Persist History & Streaks| D[Local History & Streak Storage]
```

---

## Technical Implementation

### Frontend (Flutter / Dart)
- **State Management & UI**: Built with Flutter Material 3 design primitives (`StatefulWidget`, `Scaffold`, `Drawer`, `ThemeData`).
- **Markdown Rendering**: Integrates `flutter_markdown` for rendering structured text responses.
- **Local Persistence**: Uses `shared_preferences` to persist search history JSON strings (`chat_history`) and highest active recall streaks (`best_streak`).
- **Network Resilience**: Encapsulates REST API calls inside `ApiService` with a 25-second `Duration` timeout, handling `TimeoutException`, `ClientException`, and unexpected server errors.

### Backend (Python / FastAPI)
- **RESTful Endpoints**: Exposes `/` (health check), `/chat` (answer generation), and `/generate-quiz` (MCQ generation).
- **Request & Response Validation**: Utilizes Pydantic models (`ChatRequest`, `ChatResponse`, `QuizRequest`) for strict payload schema enforcement.
- **CORS Middleware**: Configures `CORSMiddleware` (`allow_origins=["*"]`) to allow communication between web clients and the server.
- **LLM Prompt Engineering**: Directs Google Gemini (`gemini-3.6-flash`) via system prompts to emit structured Markdown for answers and strict JSON arrays for quizzes.
- **Response Parsing**: Cleans raw LLM strings (e.g., stripping Markdown code block markers like ` ```json `) prior to `json.loads` parsing.

---

## Tech Stack

| Component | Technology | Version |
|---|---|---|
| **Frontend Framework** | Flutter Web (Dart) | SDK ^3.13.2 |
| **Backend Framework** | FastAPI | 0.115.6 |
| **ASGI Server** | Uvicorn | 0.32.1 |
| **AI Engine** | Google Gemini (`google-generativeai`) | 0.8.3 |
| **Data Validation** | Pydantic | 2.10.3 |
| **HTTP Client** | `http` | ^1.6.0 |
| **Backend HTTP Client** | `httpx` | 0.28.1 |
| **Environment Management**| `python-dotenv` | 1.0.1 |
| **Local Persistence** | `shared_preferences` | ^2.5.5 |
| **Markdown Display** | `flutter_markdown` | ^0.7.7+1 |

---

## Project Structure

```
synapse-ai-search/
├── backend/
│   ├── main.py            # FastAPI server with /chat and /generate-quiz endpoints
│   ├── requirements.txt   # Python backend dependency manifest
│   └── runtime.txt        # Deployment Python runtime specification
├── lib/
│   ├── main.dart           # App entry point & MaterialApp theme configuration
│   ├── config.dart         # API base URL configuration
│   ├── models/
│   │   └── quiz_models.dart # QuizQuestion data model & JSON deserialization
│   ├── pages/
│   │   ├── home_page.dart   # Search UI, markdown rendering, & discovery chips
│   │   ├── history_page.dart# Persistent search history view
│   │   └── quiz_page.dart   # Interactive active recall quiz & streak tracker
│   ├── services/
│   │   ├── api_service.dart # REST API service client with timeout logic
│   │   └── history_service.dart # SharedPreferences local storage controller
│   ├── theme/
│   │   └── colors.dart      # Centralized UI color tokens
│   └── widgets/
│       └── side_bar.dart    # Responsive collapsible sidebar navigation drawer
├── screenshots/
│   ├── Greeting.png        # Screenshot: Initial application state
│   ├── Hero.png            # Screenshot: Search input interface
│   ├── History.png         # Screenshot: Saved search history drawer
│   ├── Search.png          # Screenshot: Synthesized Markdown response
│   └── Search2.png         # Screenshot: Extended search answer view
├── web/                     # Web entry assets, index.html, & manifest.json
├── pubspec.yaml             # Flutter project manifest & dependencies
└── README.md
```

---

## Getting Started

### Prerequisites
- **Flutter SDK**: `^3.13.2` or later
- **Python**: `3.10+`
- **Google Gemini API Key**: Obtained from [Google AI Studio](https://aistudio.google.com/)

---

## Environment Variables

Create a `.env` file in the `backend/` directory:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

> **Security Note**: Never commit the `.env` file or hardcode API keys into source control.

---

## Running Locally

### 1. Clone the Repository
```bash
git clone https://github.com/[MY-GITHUB-USERNAME]/synapse-ai-search.git
cd synapse-ai-search
```

### 2. Launch the FastAPI Backend
```bash
cd backend
python -m venv venv

# On Linux/macOS:
source venv/bin/activate

# On Windows (PowerShell):
venv\Scripts\Activate.ps1

pip install -r requirements.txt
uvicorn main:app --reload
```
The backend server will start on `http://127.0.0.1:8000`.

### 3. Launch the Flutter Web Frontend
Open a new terminal window in the project root directory:

```bash
flutter pub get
flutter run -d chrome
```

---

## Deployment Options

- **Frontend Hosting Options**: The compiled Flutter Web application can be hosted on static hosting platforms such as **Vercel**, **Netlify**, or **GitHub Pages**.
- **Backend Hosting Options**: The FastAPI server can be deployed to containerized or serverless platforms such as **Render**, **AWS App Runner**, or **Google Cloud Run**.
- **CORS Configuration**: Ensure `CORSMiddleware` in `backend/main.py` is configured to authorize requests from your designated client deployment domain.

---

## Screenshots / Demo

| Initial View | Search Interface |
|---|---|
| ![Greeting](screenshots/Greeting.png) | ![Hero](screenshots/Hero.png) |

| Search Results | Search History |
|---|---|
| ![Search](screenshots/Search.png) | ![History](screenshots/History.png) |

| Extended Response View |
|---|
| ![Search2](screenshots/Search2.png) |

---

## Engineering Highlights

- **Full-Stack Architecture**: Clean separation between Flutter Web client presentation and FastAPI backend orchestration.
- **Strict Data Contracts**: Enforces type safety and request/response validation using Pydantic models (`ChatRequest`, `ChatResponse`, `QuizRequest`).
- **Structured LLM Output Handling**: Combines prompt constraints with robust JSON sanitization (code fence stripping, parsing fallbacks) to ensure reliable MCQ generation.
- **Client Resilience**: Features proactive request timeouts (25s) and user-facing exception handling (`TimeoutException`, `ClientException`) to preserve UI stability under network constraints.
- **Offline Persistence**: Leverages browser local storage via `shared_preferences` to maintain query history and active recall streak records without relying on a remote database.

---

## Future Improvements

*The following features are planned for future iterations and are NOT currently implemented:*

- **User Authentication**: Add OAuth 2.0 / JWT-based authentication for multi-user support.
- **Cloud Database Integration**: Replace client-side local storage with a cloud database (e.g., PostgreSQL or MongoDB) for cross-device history synchronization.
- **Response Streaming**: Implement Server-Sent Events (SSE) or WebSockets to stream Gemini response tokens in real-time.
- **Source Attribution & Grounding**: Integrate web search APIs or citation extraction to provide reference sources alongside answers.
- **Customizable Assessment Engine**: Allow users to select quiz difficulty, question counts, and question types (e.g., short-answer or true/false).

---

## License

This project is licensed under the [MIT License](LICENSE).