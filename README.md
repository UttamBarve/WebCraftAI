# WebCraft AI

An AI-powered, full-stack website builder that transforms natural language prompts into editable, previewable website code. Users can generate a website, refine it through follow-up instructions, and manage their projects from a single workspace.

**Live Demo:** [webcraftai-uttambarve.vercel.app](https://webcraftai-uttambarve.vercel.app/)

## Features

- **AI Website Generation** — Generate website code from plain-English prompts using DeepSeek through OpenRouter.
- **Conversational Editing** — Refine existing websites with follow-up prompts while retaining project context.
- **Live Preview** — Preview generated websites in an iframe.
- **Built-in Code Editor** — View and edit generated code using Monaco Editor.
- **Authentication** — Sign in with Google through Firebase Authentication, with JWT-based backend authorization.
- **Project Persistence** — Save generated code and conversation history in MongoDB so users can continue working on their projects.
- **AI Response Handling** — Extract structured JSON from model responses and retry when the response cannot be parsed.
- **Credit System** — Track user credits and subscription plan information.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Tailwind CSS, Monaco Editor |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Authentication | Firebase Authentication, JWT |
| AI Integration | OpenRouter, DeepSeek |
| Deployment | Vercel (frontend), Render (backend) |

## How It Works

1. The user signs in using their Google account.
2. The backend establishes an authenticated session using a JWT.
3. The user enters a prompt describing the website they want to build.
4. The backend sends the prompt to DeepSeek through OpenRouter.
5. The AI response is parsed into structured website code and saved in MongoDB.
6. The generated code is displayed in Monaco Editor and rendered in the preview iframe.
7. Follow-up prompts use the existing code and conversation history to refine the website.

## System Architecture

```mermaid
flowchart TD
    U[User] --> F[React Frontend]
    F <--> A[Express REST API]
    F --> FA[Firebase Authentication]
    A <--> DB[(MongoDB Atlas)]
    A <--> O[OpenRouter]
    O <--> AI[DeepSeek]
    F --> E[Monaco Editor]
    F --> P[Website Preview]
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB Atlas account or a local MongoDB instance
- Firebase project with Google Sign-In enabled
- OpenRouter API key

### Local Setup

1. Clone this repository.
2. Install the dependencies in the frontend and backend directories using `npm install`.
3. Configure the environment variables required by the application:
   - MongoDB connection URI
   - JWT secret
   - OpenRouter API key
   - Firebase configuration
   - Backend API URL for the frontend
4. Start the frontend and backend using their respective development scripts in `package.json`.

Keep API keys and secrets in local environment files and never commit them to GitHub.

## Key Engineering Highlights

- Context-aware AI generation using the current website code and conversation history.
- Custom JSON extraction and retry logic to handle malformed AI responses.
- REST APIs with authentication, request validation and rate limiting.
- Persistent project and user data managed through Mongoose schemas.
- Separation of frontend, backend, database and AI services.

## Future Improvements

- Add context retrieval and code chunking for larger websites.
- Improve AI provider fallback and error recovery.
- Strengthen isolation of generated website previews.
- Expand project management features.

## Author

**Uttam Barve** — Full-Stack Developer

[GitHub](https://github.com/UttamBarve)
