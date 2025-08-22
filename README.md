Features
Upload PDF documents (supports large files, 500+ pages).
Chat interface to ask questions about the PDF content.
Retrieval-Augmented Generation (RAG) approach for accurate answers.
Context-aware responses generated using OpenAI LLM.
Bonus/Creative Features (optional):
Highlighting answers in the original PDF text.
Multi-file PDF search.
Summarization of sections or chapters.
Chat history download.
Setup Instructions

Clone the repository.
Install backend dependencies:
pip install -r backend/requirements.txt

Set environment variables in .env (like OpenAI API key).
Run the backend server (Flask or FastAPI).
Open frontend/index.html in a browser to use the app.

How It Works
User uploads a PDF file.
Backend extracts text and splits it into chunks.
Each chunk is converted into embeddings and stored in a vector database (FAISS).
User asks a question. Relevant chunks are retrieved using similarity search.
OpenAI LLM generates an answer using retrieved context.
Answer is displayed in the chat interface.

Demo & Screenshots
Screenshot 1: PDF upload interface
Screenshot 2: Chat interface with answers


Testing
Tested with PDFs over 500 pages.

All major features verified for accuracy and performance.

Author

Name: Nikita Bhosage
