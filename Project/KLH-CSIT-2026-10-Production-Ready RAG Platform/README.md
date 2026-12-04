# ULTIMATE MASTER PROMPT
## Build a Production-Ready RAG Platform Using FastAPI and React

Act as a world-class full-stack developer, senior UI/UX designer, 3D web designer, and AI engineer. Build a complete, production-ready **Retrieval-Augmented Generation (RAG) Platform** using **React + Vite for the frontend and Python FastAPI for the backend**.

The application should look and feel like a premium AI product built by a top technology company. Do not create a basic dashboard or an ordinary chatbot. Create an immersive, visually stunning, human-friendly AI document assistant with excellent usability, realistic interactions, and a professional design system.

# 1. Project Vision

Build an intelligent document assistant that allows users to upload their documents and ask questions about their content.

The system must:
- Accept PDF, DOCX, and TXT documents.
- Extract and process document content.
- Split content into meaningful chunks.
- Generate semantic embeddings.
- Store embeddings in a vector database.
- Understand questions using semantic search.
- Retrieve the most relevant document sections.
- Send retrieved context to an LLM.
- Generate accurate, context-based answers.
- Display source documents and relevant references.
- Avoid making up answers when information is unavailable.

The experience should feel like speaking with a knowledgeable, friendly research assistant.

# 2. Visual Design Direction

Create an exceptional visual identity with a combination of:

- Premium dark interface.
- Deep midnight navy and charcoal backgrounds.
- Electric blue, cyan, and violet accent colors.
- Subtle gradients and ambient lighting.
- Transparent glassmorphism cards.
- Soft shadows and elegant borders.
- Beautiful typography and generous spacing.
- Minimal but meaningful icons.
- Smooth transitions and micro-interactions.

Use a consistent design system across every page.

Avoid excessive neon, clutter, unnecessary animations, and generic AI-generated dashboard layouts.

# 3. Hero Landing Page

Design a spectacular landing page.

Main headline:

"Your Documents. Your Knowledge. One Intelligent AI."

Supporting text:

"Meet your personal AI research assistant. Upload your documents, ask anything, and discover answers backed by your own knowledge."

Add two prominent buttons:
- Explore the Platform
- Start Asking AI

Create a visually impressive 3D hero illustration containing:
- A glowing artificial intelligence brain.
- Floating PDF and document cards.
- Connected neural network nodes.
- Animated information particles.
- A holographic vector database.
- Light trails connecting documents to the AI brain.

Use mouse movement and scroll position to create subtle 3D parallax depth.

Add a small animated status indicator:

"AI Knowledge Engine Online"

The hero section should immediately communicate intelligence, trust, and innovation.

# 4. Navigation Bar

Create a premium floating navigation bar with:
- Logo: KNOWLEDGE AI
- Home
- Features
- How It Works
- Technology
- AI Workspace
- Sign In / Get Started

Requirements:
- Sticky navigation.
- Transparent glass background.
- Smooth scrolling.
- Active section indicator.
- Responsive mobile navigation.
- Elegant hover effects.

# 5. About the Platform

Create an engaging section explaining RAG in simple language.

Heading:

"AI That Understands Your Knowledge"

Description:

"Traditional AI answers from general knowledge. Our RAG platform first searches your own documents, retrieves relevant information, and then uses AI to generate answers based on that information."

Use a visually appealing comparison:

Traditional AI:
- Relies on general model knowledge.
- May produce unsupported answers.
- Does not automatically know your private documents.

Our RAG Platform:
- Searches uploaded documents.
- Retrieves relevant information.
- Generates context-based answers.
- Displays source references.

# 6. Interactive RAG Architecture

Create an animated, visually rich RAG pipeline.

Display these stages as connected 3D cards:

1. Document Upload
2. Text Extraction
3. Text Chunking
4. Embedding Generation
5. Vector Database
6. Semantic Retrieval
7. LLM Processing
8. Final Answer with Sources

When a user hovers over a stage:
- Highlight the selected stage.
- Show a short explanation.
- Animate the connecting lines.
- Display relevant technology information.

Use flowing particles to represent information moving between stages.

Make the architecture easy to understand for students and developers.

# 7. Main AI Workspace

This is the most important part of the application.

Build a complete, modern AI document assistant workspace.

Layout:

**Left Sidebar**
- New Chat
- Upload Documents
- My Documents
- Recent Conversations
- Search History
- Settings
- User Profile

**Main Chat Area**
- Friendly AI welcome message.
- Suggested questions.
- Chat input with attachment button.
- Send button.
- Typing animation.
- Streaming response support where possible.
- Markdown-formatted AI responses.
- Code block support.
- Copy answer button.
- Regenerate answer button.
- Clear conversation option.

Welcome message:

"Hello! I'm your AI knowledge assistant. Upload your documents and ask me anything. I'll search your files and provide answers with supporting sources."

Suggested prompts:
- Summarise my uploaded document.
- Explain this topic in simple words.
- Find important concepts.
- Generate questions from my document.
- Compare two uploaded documents.

**Right Information Panel**
- Uploaded document information.
- Number of indexed documents.
- Total document chunks.
- Retrieval status.
- Selected source references.
- Processing status.

The interface should feel natural, responsive, and humanised rather than robotic.

# 8. Document Upload Experience

Create a beautiful drag-and-drop document upload interface.

Features:
- Drag and drop files.
- Browse files.
- Support PDF, DOCX, and TXT.
- Display file name, size, and type.
- Upload progress bar.
- Processing animation.
- Success and failure notifications.
- Remove document option.
- Re-index document option.

Display processing stages:

Uploading → Extracting → Chunking → Embedding → Indexing → Completed.

Use meaningful status messages instead of generic loading spinners.

Example:

"Reading your document..."
"Understanding the content..."
"Creating searchable knowledge..."
"Your document is ready!"

Do not show a successful indexing status unless the backend confirms it.

# 9. AI Chat Experience

Create a high-quality conversational interface.

The assistant must:
- Understand natural-language questions.
- Answer based on retrieved document context.
- Provide clear and structured explanations.
- Support follow-up questions.
- Display source references.
- Mention the source document name.
- Show relevant page numbers or chunk references when available.
- Clearly communicate when the uploaded documents do not contain enough information.

Example:

User: "What is machine learning?"

AI:
"Machine learning is a branch of artificial intelligence that enables computers to learn patterns from data and make predictions without being explicitly programmed for every task."

Sources:
- Machine_Learning.pdf
- Page 4 (if page metadata is available)

When information is unavailable, respond honestly:

"I couldn't find sufficient information about this topic in your uploaded documents. Try uploading a relevant document or asking another question."

Never fabricate citations, page numbers, or document references.

# 10. Additional Features

Build these professional features:

- Document library.
- Multiple document uploads.
- Multi-document question answering.
- Conversation history.
- Document search.
- Document summarisation.
- Context-aware follow-up questions.
- Source citation panel.
- Dark/light theme toggle.
- Responsive dashboard.
- User authentication.
- User-specific document isolation.
- Loading, error, empty, and success states.
- Toast notifications.
- Settings page.
- Feedback buttons for AI responses.

# 11. Technology Stack

Frontend:
- React.js
- Vite
- JavaScript or TypeScript
- Tailwind CSS
- Framer Motion
- Three.js
- React Three Fiber
- Drei
- GSAP with ScrollTrigger
- Lucide React icons

Backend:
- Python
- FastAPI
- REST APIs
- Pydantic
- Uvicorn

RAG Pipeline:
- LangChain or a modular custom RAG implementation.
- Sentence Transformers for embeddings.
- ChromaDB or FAISS for vector storage.
- PDF extraction using PyMuPDF.
- DOCX extraction using python-docx.
- TXT file processing.
- OpenAI API or another configurable LLM provider.

Database:
- SQLite for a local prototype or PostgreSQL for production.
- Store user information, document metadata, and conversation history.

Development:
- Git and GitHub.
- Environment variables using .env.
- Postman for API testing.
- Docker support where practical.

Keep the architecture modular so that embedding models, vector databases, and LLM providers can be changed without rewriting the entire application.

# 12. Backend Functionality

Do not create only a frontend demonstration.

Implement actual FastAPI endpoints such as:

- POST /api/documents/upload
- GET /api/documents
- GET /api/documents/{document_id}
- DELETE /api/documents/{document_id}
- POST /api/documents/{document_id}/reindex
- POST /api/chat
- GET /api/conversations
- GET /api/health

Connect the React frontend to these APIs.

Implement:
- File validation.
- Secure file handling.
- Text extraction.
- Chunking.
- Embedding generation.
- Vector storage.
- Similarity-based retrieval.
- Context construction.
- LLM response generation.
- Source metadata.
- Proper exception handling.
- API validation.
- Logging.

Never expose API keys in frontend code. Use environment variables and backend-only secrets.

Add appropriate authentication and user-level access controls if implementing multi-user support.

# 13. Animation and Parallax Effects

Make the website visually extraordinary but smooth.

Implement:
- 3D floating AI elements.
- Mouse-following parallax.
- Scroll-triggered animations.
- Animated gradient backgrounds.
- Floating document cards.
- Neural network particle effects.
- Smooth section transitions.
- Glassmorphism hover effects.
- Animated pipeline connections.
- Subtle button interactions.
- Elegant page transitions.
- Scroll-based depth effects.

Use GSAP ScrollTrigger and Framer Motion carefully.

Animations should be smooth and lightweight. Respect reduced-motion settings and avoid unnecessary GPU-intensive effects.

# 14. Other Website Sections

Create these sections below the hero:

**Features**
Showcase semantic search, document understanding, contextual answers, citations, and multi-document support.

**How It Works**
Explain the complete document-to-answer workflow with animated illustrations.

**Technology Stack**
Display the technologies in attractive cards with their logos and descriptions.

**Use Cases**
Show applications in:
- Education.
- Research.
- Business documentation.
- Technical manuals.
- Legal document research.
- Personal knowledge management.

**Statistics**
Display live values from the backend where possible:
- Documents indexed.
- Total chunks.
- Conversations.
- System status.

Never invent real-time statistics. Use clearly labelled demo data only when the backend is not connected.

**Final Call to Action**

"Turn Your Documents Into Intelligence."

Button: "Launch AI Workspace"

**Footer**
Include project name, navigation, technology credits, GitHub link placeholder, and copyright information.

# 15. Humanised User Experience

The application should communicate like a friendly, intelligent assistant.

Use natural language for all interface messages.

Examples:
- "Welcome back! What would you like to explore today?"
- "Your document is being prepared."
- "I've found three relevant sections in your documents."
- "Here is what your document says."
- "I couldn't find enough information to answer confidently."

Avoid robotic messages such as:
- "Request processed."
- "Operation successful."
- "Data execution completed."

Add helpful empty states and clear instructions so first-time users can easily understand the platform.

# 16. Code Quality and Project Structure

Create a clean, modular project structure.

Suggested structure:

rag-platform/
  frontend/
    src/
      components/
      pages/
      layouts/
      hooks/
      services/
      assets/
      styles/
      App.jsx
      main.jsx
    package.json
    vite.config.js

  backend/
    app/
      api/
      core/
      models/
      schemas/
      services/
      rag/
      database/
      main.py
    requirements.txt
    .env.example

  README.md
  .gitignore

Separate UI components, API services, RAG logic, database operations, and configuration.

Do not put the entire application into one file.

# 17. Final Deliverables

Generate the complete working project.

I expect:

1. Complete frontend source code.
2. Complete FastAPI backend source code.
3. requirements.txt.
4. package.json.
5. .env.example.
6. Database setup.
7. Working document upload.
8. Actual RAG processing pipeline.
9. Working semantic retrieval.
10. LLM integration.
11. Source citations.
12. Responsive premium UI.
13. 3D parallax animations.
14. Error handling and validation.
15. README with installation and execution instructions.

Provide the complete code for every required file. Do not use placeholders for core functionality. If an external API key or service is required, explain how to configure it and provide a safe example configuration.

# 18. Execution Instructions

Make the project easy to run locally.

Provide exact commands for:

Frontend:
- Install dependencies.
- Start the Vite development server.

Backend:
- Create a Python virtual environment.
- Install requirements.
- Configure environment variables.
- Start FastAPI using Uvicorn.

Explain how to open the application, upload a document, ask questions, and verify that the RAG pipeline is working.

Include a health-check endpoint and explain how to test the backend using Swagger UI.

# FINAL QUALITY REQUIREMENT

The final result must look like a premium, modern AI SaaS product — not a college-level static website.

Prioritise these four things equally:

1. Stunning, humanised UI/UX.
2. Smooth 3D parallax and interactive animations.
3. A genuinely functional RAG pipeline.
4. Clean, secure, production-oriented code.

Build the application end-to-end. First establish the complete project structure, then implement the backend and frontend, connect them, and verify the complete document upload → retrieval → AI answer → source citation workflow.

Do not stop after generating the landing page. The final application must include a working AI workspace and a real backend-connected document assistant.
