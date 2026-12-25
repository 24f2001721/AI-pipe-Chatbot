# 🤖 AIPipe Chat

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A modern, responsive, single-page AI chatbot built using HTML, CSS
and Vanilla JavaScript. The application integrates with the AI Pipe
API to provide conversational AI capabilities through multiple
Large Language Models (LLMs).

The chatbot supports contextual conversations, multiple AI models,
file attachments, conversation management and a responsive user
interface with light and dark modes.

The entire application runs directly in the browser without
requiring a separate backend or additional dependencies.

---

## 🌐 Live Demo

### 🚀 [Launch AI Chatbot](https://24f2001721.github.io/Simple-Chatbot/)

Experience the chatbot directly in your browser without installing
any dependencies.

> **Note:** An AI Pipe API key is required to generate AI responses.

🔑 [Get your AI Pipe API Key](https://aipipe.org/login)

---

<!--
## 📸 Application Preview

![Chatbot Interface](./screenshot.png)
-->

## ✨ Features

- Modern and responsive user interface
- Light and dark mode support
- Multiple AI model selection
- Free AI model selection
- Custom OpenRouter model support
- Context-aware conversations
- Collapsible sidebar
- Multiple chat management
- Search and delete conversations
- Text and code file attachments
- Suggested prompt categories
- Copy AI-generated responses
- Stop pending requests
- Automatic draft recovery
- API error handling
- Mobile-friendly design
- No external frontend dependencies

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| JavaScript (ES6+) | Application logic |
| Fetch API | API communication |
| Async/Await | Asynchronous operations |
| JSON | Data exchange |
| Canvas API | Custom visual illustration |
| AI Pipe API | AI model integration |
| OpenRouter | Access to multiple LLMs |
| Git | Version control |
| GitHub Pages | Application deployment |

---

## 🧠 Supported AI Models

| Model | Model ID |
|-------|----------|
| GPT-4.1 Nano | `openai/gpt-4.1-nano` |
| GPT-4.1 Mini | `openai/gpt-4.1-mini` |
| GPT-4.1 | `openai/gpt-4.1` |
| Gemini 2.5 Flash | `google/gemini-2.5-flash` |
| Claude Sonnet 4 | `anthropic/claude-sonnet-4` |
| Free Auto | `openrouter/free` |
| Custom Model | User-defined OpenRouter model ID |

Users can switch between different AI models directly from
the chatbot interface.

Model availability depends on API access, provider limits
and available credits.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[Chatbot Interface]
    B --> C[JavaScript Application Logic]
    C --> D[Conversation History]
    D --> E[Fetch API]
    E --> F[AI Pipe API]
    F --> G[OpenRouter]
    G --> H[Selected LLM]
    H --> I[Generated Response]
    I --> B
```

---

## 📂 Project Structure

```text
Simple-Chatbot/
│
├── index.html      # HTML, CSS and JavaScript
├── README.md       # Project documentation
└── LICENSE         # MIT License
```

---

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/24f2001721/Simple-Chatbot.git
```

### 2. Navigate to the project directory

```bash
cd Simple-Chatbot
```

### 3. Open the project in VS Code

```bash
code .
```

### 4. Run the application

Open `index.html` directly in your browser or use the
Live Server extension in VS Code.

No additional packages, build tools or backend server
are required.

---

## 🔑 API Configuration

1. Visit [AI Pipe](https://aipipe.org/).
2. Log in and obtain your API token.
3. Open the chatbot application.
4. Click **Add API key**.
5. Enter your API token.
6. Select your preferred AI model.
7. Click **Save settings**.
8. Start chatting.

### API Endpoint

```text
https://aipipe.org/openrouter/v1/chat/completions
```

### Example API Request

```javascript
const response = await fetch(
    "https://aipipe.org/openrouter/v1/chat/completions",
    {
        method: "POST",

        headers: {
            "Content-Type": "application/json",
            "Authorization": `Bearer ${apiKey}`
        },

        body: JSON.stringify({
            model: "openrouter/free",
            messages: [
                {
                    role: "user",
                    content: "What is Machine Learning?"
                }
            ]
        })
    }
);

const data = await response.json();

if (!response.ok || data.error) {
    throw new Error(
        data.error?.message || "API request failed"
    );
}

console.log(data.choices[0].message.content);
```

The `apiKey` variable contains the token entered by the user.

---

## 💡 Quick Prompt Categories

| Category | Functionality |
|----------|---------------|
| ✍️ Write | Generate emails and written content |
| 💻 Code | Programming assistance and debugging |
| 💡 Brainstorm | Generate creative ideas |
| 📚 Learn | Explain concepts with examples |
| 📝 Summarize | Summarize text and documents |

---

## 📎 File Attachment Support

The chatbot supports text-based file attachments for
code analysis, summarization and content understanding.

| File Type | Extension |
|-----------|-----------|
| Text | `.txt` |
| Markdown | `.md` |
| CSV | `.csv` |
| JSON | `.json` |
| Python | `.py` |
| JavaScript | `.js` |
| TypeScript | `.ts` |
| HTML | `.html` |
| CSS | `.css` |
| Log Files | `.log` |

**Maximum file size:** 50 KB (50,000 bytes)

**Maximum attachments:** One file per message.

---

## 🔄 How It Works

1. The user enters a message or attaches a supported file.
2. JavaScript captures and validates the input.
3. The message is added to the conversation history.
4. The Fetch API sends a POST request to AI Pipe.
5. AI Pipe forwards the request through OpenRouter.
6. The selected Large Language Model processes the request.
7. The generated response is returned in JSON format.
8. JavaScript extracts and displays the response.
9. Conversation history is maintained for follow-up questions.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Enter | Send a message |
| Shift + Enter | Insert a new line |
| Escape | Close settings or mobile sidebar |

---

## 🚀 Deployment

This application is deployed using GitHub Pages.

**Live Application:**

https://24f2001721.github.io/Simple-Chatbot/

### Deploy your own version

1. Fork or clone this repository.
2. Push your project files to GitHub.
3. Navigate to repository **Settings**.
4. Select **Pages**.
5. Choose **Deploy from a branch**.
6. Select the `main` branch.
7. Select the `/ (root)` directory.
8. Click **Save**.

Your application will be available through GitHub Pages
after successful deployment.

---

## 🔒 Privacy and Security

- API keys are not hardcoded in the source code.
- API keys are temporarily stored in browser memory.
- Chat history is maintained during the current session.
- Refreshing or closing the page clears local session data.
- No separate application database is required.
- Conversations and attached text are transmitted to AI Pipe
  for processing through OpenRouter.

Users should avoid sharing confidential information,
passwords or sensitive documents.

Never commit API keys to a public GitHub repository.

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Insufficient credits | Check API balance or try Free Auto |
| Invalid API key | Verify your AI Pipe token |
| Rate limit exceeded | Wait and retry |
| Network error | Check your internet connection |
| Unsupported file | Upload a supported file format |
| File size exceeded | Upload a file up to 50 KB |
| Model unavailable | Select another available model |
| No response | Test the API using AI Pipe Playground |

Useful links:

- [AI Pipe](https://aipipe.org/)
- [AI Pipe Playground](https://aipipe.org/playground)
- [OpenRouter Models](https://openrouter.ai/models)
- [Free AI Models](https://openrouter.ai/openrouter/free)

---

## 🎯 Key Concepts Demonstrated

This project demonstrates practical implementation of:

- Generative AI integration
- Large Language Model APIs
- REST API integration
- Asynchronous JavaScript
- Fetch API
- DOM manipulation
- Event handling
- JSON data processing
- Conversation context management
- Client-side state management
- File handling
- Error handling
- Responsive web design
- Git and GitHub
- Static website deployment

---

## 🚧 Future Improvements

- [ ] Real-time response streaming
- [ ] Persistent conversation history
- [ ] Voice input and text-to-speech
- [ ] PDF document support
- [ ] Image understanding
- [ ] Advanced Markdown rendering
- [ ] Code syntax highlighting
- [ ] Export conversations as PDF or Markdown
- [ ] User authentication
- [ ] Backend integration
- [ ] Vector database integration
- [ ] Retrieval-Augmented Generation (RAG)
- [ ] Token usage tracking
- [ ] Multilingual support

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a pull request.

---

## 👨‍💻 Author

**Divyanshu Yadav**

- GitHub: [24f2001721](https://github.com/24f2001721)
- Project: [Simple Chatbot](https://github.com/24f2001721/Simple-Chatbot)
- Live Demo: [AI Chatbot](https://24f2001721.github.io/Simple-Chatbot/)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

Copyright © 2026 Divyanshu Yadav.

---

⭐ If you find this project useful, consider giving it a star!