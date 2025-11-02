# HarshGPT — Frontend Chat UI (OpenRouter + Models)

A small, vanilla JavaScript chat UI that demonstrates streaming chat completions using the OpenRouter API (or other compatible chat completion endpoints). It includes markdown rendering, code highlighting, file upload previews, local chat history, and a typing/streaming effect.
I have provided the complete code below, all you need to do is create your API key from OpenRouter, and paste in the code:

const API_KEY =
          "Add your API KEY";
        const MODEL = "ADD_YOUR_MODEL";


Now let's go through with the functionalities I have added in this chatbot.

1. Chat Messaging and API Integration
User Message Handling
When a user types and sends a message, it’s immediately added to the conversation. The code appends the message to the chat history and displays it on the screen.
API Call to OpenRouter
The chatbot uses the OpenRouter API with the free model to get chat completions. A POST request is made with the conversation history, and the response is streamed back.

2. Streaming Responses and Typing Effects
Incremental Response Display
The API response is streamed, meaning the assistant’s reply is received and displayed letter-by-letter. This simulates a real-time typing effect, making the conversation feel interactive.
Stop Generation Option
A stop button allows users to halt the ongoing streaming process if they wish to interrupt the assistant’s reply.

3. Markdown Processing and Code Highlighting
Markdown Rendering
Incoming text is processed using the Marked.js library. This converts markdown (including headers, lists, and links) into HTML for proper display.
Code Block Detection and Syntax Highlighting
The chatbot detects code blocks (demarcated by triple backticks) and renders them separately. It uses Highlight.js to apply syntax highlighting and even adds a copy-to-clipboard button.

4. File Upload and Processing
File Upload
Users can upload files (images, text files, JSON, etc.). The file is read using the FileReader API and a preview is shown before it is sent as part of the conversation.
File Content Handling
Once a file is selected, its content is read (as a data URL for images or text for documents) and then integrated into the chat as a user message.

5. Chat History and Session Management
Local Storage of Chats
Each chat session is stored in the browser’s localStorage, allowing the conversation history to persist between sessions. New chats can be created, and old chats can be reloaded or cleared.
Multiple Sessions
The chat history sidebar lets users switch between multiple conversations, delete or rename sessions, ensuring smooth session management.

6. Chat Export, Regeneration, and Options
Exporting Conversations
Users can export the current chat conversation as a Markdown file. The conversation (with messages from both the user and the assistant) is compiled into a text blob and downloaded.
Regenerate Response
If the assistant’s last response isn’t satisfactory, the “regenerate response” functionality removes it and makes a new API call to get an updated reply.
Chat Options
Each chat history item comes with options (delete or rename) managed via a drop-down menu.

7. Additional Functionalities
Theme Toggling
Users can switch between light and dark modes. The selected theme is stored in localStorage, and the page’s class list is updated accordingly.

Auto-resizing Input
The textarea for user input automatically adjusts its height based on the amount of text, improving usability.

8. Third Party Libraries and Services

OpenRouter API: Used for generating chat completions via the model.

Marked.js: A Markdown parser that converts Markdown text into HTML.

Highlight.js: Provides syntax highlighting for code blocks within the conversation.

Font Awesome: Supplies icons used throughout the interface (e.g., for buttons and options).

CDN Services: Libraries such as Marked.js, Highlight.js, and Font Awesome are loaded via CDN (e.g., from cdnjs).

What would you like to add more in this chatbot? I have provided you the code, try enhancing and adding more functionalities.



# HarshGPT — Frontend Chat UI (OpenRouter + Models)

A small, vanilla JavaScript chat UI that demonstrates streaming chat completions using the OpenRouter API (or other compatible chat completion endpoints). It includes markdown rendering, code highlighting, file upload previews, local chat history, and a typing/streaming effect.

This repo is a frontend-only demo meant for local development and testing. For production you should move API keys to a backend proxy.

Features
- Streamed responses with a letter-by-letter typing effect
- Markdown rendering (Marked.js) and syntax-highlighted code blocks (Highlight.js)
- File upload preview (images and text) before sending
- Local chat history saved in localStorage with multiple sessions
- Export conversations to Markdown
- Theme toggle (light/dark) and auto-resizing input
 
Getting started (local)

This repo includes a minimal proxy server so API keys stay on the server and are not exposed to the browser. Two server options are included in the repo (pick one):

- Python/Flask (recommended if you have Python set up) — use the `app.py` handler in the project root.
- Node/Express (alternative) — use `server.js` if you prefer Node.

Flask (Python) quick start

1. Create a `.env` from `.env.example` and add your OpenRouter key (do not commit `.env`):

```powershell
copy .env.example .env
# edit .env and set OPENROUTER_API_KEY
```

2. Install Python dependencies and run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

3. Open http://127.0.0.1:5000 and test sending a message.

Node/Express quick start (alternative)

1. Create `.env` as above.
2. Install and run the Node server:

```powershell
npm install
npm start
```

3. Open http://localhost:3000 and test.

Deployment options
- Render / Railway / Heroku: this repository can be deployed as a single Node service. Set the environment variable `OPENROUTER_API_KEY` in the hosting dashboard and deploy. The server serves static files and the API proxy.
- Vercel: If you prefer serverless functions, move the `server.js` logic into a Vercel `api/chat.js` serverless function (or use the existing `api/chat.js`) and deploy the static frontend separately.

Model not responding / troubleshooting
- If the model doesn't respond (empty or 429 errors), check server logs. The proxy forwards the upstream status and body.
- 429 Too Many Requests: provider is rate-limiting. Options:
  - Reduce request frequency or add client-side queuing.
  - Upgrade provider plan or request higher limits.
  - Implement server-side retries with exponential backoff (the current simple proxy returns upstream errors directly).
- 400 / 403: verify your model name and API key permissions.

Security note
- Never commit `.env` or API keys. Use `.env.example` to show the required variables and keep secrets in the host environment.


