[DOX-AI-README.md](https://github.com/user-attachments/files/36119871/DOX-AI-README.md)
<!-- DOX AI README -->

<p align="center">
  <img src="assets/dox-ai-banner.png" alt="DOX AI — Self-learning, context-aware AI chatbot banner" width="100%">
</p>

<h1 align="center">DOX AI — Self-Learning AI Chatbot</h1>

<p align="center">
  A website-based AI chatbot designed to learn from user interactions, retain useful context, and adapt its responses for more relevant conversations.
</p>

<p align="center">
  <a href="https://dox-ai-one.vercel.app/">
    <img src="https://img.shields.io/badge/Open-Project%20Website-7B61FF?style=for-the-badge" alt="Open Project Website">
  </a>
</p>

> **Project status:** The website address is included as the project link. The chatbot is not being presented as a currently operational public demo.

---

## About DOX AI

DOX AI is a self-learning chatbot project built as a web application. Its goal is to make conversations more useful by using interaction-based learning, retaining relevant context, and adapting replies based on information gathered during conversations.

The interface includes model selection, a memory indicator, light and dark themes, suggested prompts, and a chat input. The project brings together a web interface, backend services, and external model APIs.

## Interface Preview

The collage below shows the DOX AI interface across desktop and mobile layouts.

<p align="center">
  <img src="assets/dox-ai-collage.png" alt="DOX AI desktop and mobile interface collage" width="100%">
</p>

## Key Features

| Feature | Description |
|---|---|
| Interaction-based learning | Uses information from user interactions to support more relevant future conversations. |
| Context retention | Keeps useful conversational context available for follow-up interactions. |
| Adaptive responses | Uses available context to make responses more relevant to the conversation. |
| Model selection | Provides a model selector in the chat interface. |
| Memory indicator | Displays a count of learned facts in the interface. |
| Suggested prompts | Offers starter prompts to help users begin a conversation. |
| Theme switching | Includes light and dark interface modes. |
| Web-based interface | Provides a browser-based chat experience. |

## Dashboard

The dashboard brings the main chat controls together, including model selection, the memory indicator, suggested prompts, and the message composer.

<p align="center">
  <img src="assets/dox-ai-dashboard.webp" alt="DOX AI dashboard screenshot" width="100%">
</p>

## Technology Stack

The project uses the following languages, frameworks, and services:

| Technology | Use |
|---|---|
| TypeScript | Application logic and typed development |
| Go | Supporting application/backend development |
| PHP | Server-side development |
| React | Component-based user interface |
| Bootstrap | Responsive interface styling and layout |
| JavaScript | Browser-side interactions |
| CSS | Custom visual styling |
| HTML | Web page structure |
| Python | Used in parts of the project |
| SQL | Used to a limited extent for database-related operations |
| FastAPI | Python backend API framework |
| OpenRouter | Access to supported language-model APIs |
| Hugging Face | Model and AI ecosystem/API integration |

Python and SQL were used to a limited extent. This project does not use MongoDB or Neon.

## Chat Panel

The chat panel is where users interact with DOX AI. It contains suggested conversation starters and the message input area.

<p align="center">
  <img src="assets/dox-ai-panel.webp" alt="DOX AI chat panel screenshot" width="70%">
</p>

## How DOX AI Works

At a high level, a conversation passes through the web interface, backend processing, the selected model API, and the response path. Context or memory features can contribute relevant information to later requests.

```mermaid
flowchart TD
    A[User] --> B[DOX AI Web Interface]
    B --> C[Backend API]
    C --> D[Context and Memory Handling]
    D --> E[Model/API Selection]
    E --> F[OpenRouter or Hugging Face Model API]
    F --> G[Generated Response]
    G --> H[Return Response to Interface]
    H --> B
    D --> I[Relevant Interaction Facts]
    I --> D
```

The diagram is a conceptual overview of the application flow, not a claim that every deployment uses an identical internal implementation.

## Model API Integration

DOX AI uses model API services such as OpenRouter and Hugging Face to access supported models. FastAPI is a backend framework used in the project; it is not itself a model provider.

| Service / Framework | Role |
|---|---|
| OpenRouter | Model API access through a unified interface |
| Hugging Face | Access to supported models and AI tooling |
| FastAPI | Backend API framework for handling application requests |

The availability of a particular model depends on the provider, model status, account, and API configuration.

## API Key Rotation (Round-Robin Approach)

A round-robin strategy can distribute requests across multiple configured API keys. In a typical implementation, the backend maintains a list of keys and selects the next available key for each request.

```mermaid
flowchart TD
    A[Incoming Model Request] --> B[Backend Key Manager]
    B --> C[Select Next Configured Key]
    C --> D[Send Request to Model Provider]
    D --> E{Request Successful?}
    E -- Yes --> F[Return Model Response]
    E -- No --> G[Handle Error / Retry Policy]
    G --> H[Select Another Eligible Key]
    H --> D
```

**Important limits and responsible use:**

- Round-robin selection distributes requests; it does not remove provider rate limits or usage quotas.
- Free access depends on each provider's current plan, model availability, and terms.
- Multiple API keys must belong to accounts you are authorized to use and must comply with provider policies.
- Never expose API keys in frontend code, public repositories, screenshots, or client-side bundles.
- Store secrets as server-side environment variables and rotate any key that has been exposed.
- The service should not be described as unlimited or guaranteed free. Provider limits and policies can change.

## Running the Project on Your Own Server

The following is a general deployment outline. Exact commands and environment variable names depend on the source code and configuration in your own checkout.

1. Clone the repository.
2. Install the dependencies required by the frontend and backend components.
3. Configure the required server-side environment variables.
4. Add valid provider API credentials on the server—not in browser code.
5. Start the backend API service.
6. Build and serve the web frontend.
7. Configure HTTPS and verify that frontend API requests reach the backend.

### Environment Variables

Use a server-side environment file or your hosting provider's secret manager. For example:

```env
OPENROUTER_API_KEY=replace_with_your_key
HUGGINGFACE_API_KEY=replace_with_your_key
```

These names are illustrative placeholders. Match them to the variable names expected by the actual application code. Do not commit real credentials.

## Deployment Notes

| Component | Deployment consideration |
|---|---|
| Frontend | Host the built web application on a static or web hosting platform. |
| Backend | Run the API service in an environment that supports the backend runtime. |
| Model APIs | Configure provider credentials securely on the server. |
| Memory/context | Configure the storage mechanism used by the implementation. |
| HTTPS | Use HTTPS for production traffic and API communication. |

The project website link is included above for reference. The chatbot is not described as a confirmed, currently working public demo.

## Security Best Practices

- Keep all provider API keys on the backend.
- Use environment variables or a secrets manager.
- Add local environment files to `.gitignore`.
- Validate and limit incoming requests.
- Apply provider-specific retry and rate-limit handling.
- Avoid logging API keys or sensitive conversation data.
- Review the terms and quotas of every model provider you use.

---

<p align="center">
  <strong>DOX AI</strong><br>
  Self-learning • Context-aware • Web-based AI chatbot
</p>
