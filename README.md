# Research Assistant – Chrome Extension

An AI-powered Chrome Extension that helps users summarize selected web content and manage research notes directly in the browser. The system uses a Spring Boot backend integrated with the Google Gemini API to generate intelligent summaries through a clean, scalable architecture.

---

## Features

* Summarize selected text from any webpage
* AI-powered processing using Google Gemini API
* Chrome Extension with Side Panel UI (Manifest V3)
* Local note management using Chrome storage
* Light/Dark theme support
* Asynchronous, non-blocking request handling

---

## System Architecture

```
User (Browser)
   ↓
Chrome Extension (UI + JS)
   ↓  HTTP (JSON)
Spring Boot Backend
   ↓  HTTPS
Gemini API
   ↑
Processed AI Response
```

---

## Tech Stack

**Languages**

* Java
* JavaScript

**Frontend**

* Chrome Extension (Manifest V3)
* HTML, CSS
* Chrome APIs (scripting, storage, sidePanel)

**Backend**

* Spring Boot
* Spring Web (REST APIs)
* WebClient
* Jackson (JSON parsing)

**AI Integration**

* Google Gemini API
* Prompt Engineering

**Tools**

* Maven
* Git, GitHub

---

## Project Structure

```
Research_Assistant/
│
├── backend/
│   └── com.research.assistant
│       ├── ResearchAssistantApplication.java
│       ├── ResearchController.java
│       ├── ResearchService.java
│       ├── ResearchRequest.java
│       └── GeminiResponse.java
│
├── extension/
│   ├── manifest.json
│   ├── sidepanel.html
│   ├── sidepanel.js
│   ├── sidepanel.css
│   └── background.js
│
└── README.md
```

---

## How It Works

1. User selects text on a webpage
2. Chrome Extension extracts the selected content
3. Content is sent to the Spring Boot backend via REST API
4. Backend builds an AI prompt and calls the Gemini API
5. Gemini returns an AI-generated summary
6. Backend parses and returns the processed text
7. Extension displays the summary in the side panel

---

## Running the Project

### Backend (Spring Boot)

1. Clone the repository
2. Add the following to `application.properties`:

   ```properties
   gemini.api.url=YOUR_GEMINI_API_URL
   gemini.api.key=YOUR_GEMINI_API_KEY
   ```
3. Run the application:

   ```bash
   mvn spring-boot:run
   ```
4. Backend runs at `http://localhost:8080`

---

### Frontend (Chrome Extension)

1. Open Chrome and go to `chrome://extensions`
2. Enable **Developer Mode**
3. Click **Load unpacked**
4. Select the `extension/` folder
5. Click the extension icon to open the side panel

---

## Scalability & Future Enhancements

* Add authentication and user accounts
* Introduce caching to reduce AI API calls
* Support additional AI features (Q&A, key points, citations)
* Deploy backend using Docker and cloud services
* Persist notes using a database for cross-device sync

---

## Key Learnings

* Chrome Extension development with Manifest V3
* Designing REST APIs with Spring Boot
* Integrating AI APIs and handling unpredictable responses
* Importance of clean architecture and separation of concerns
* Building production-ready, scalable systems

---

## Repository

GitHub: [https://github.com/Janhavi-ydv/Research_Assistant](https://github.com/Janhavi-ydv/Research_Assistant)
