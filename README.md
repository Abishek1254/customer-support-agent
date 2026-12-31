
# Customer Support Agent

A multi-agent AI customer support system built using **TypeScript, Bun, LangChain, and LangGraph**. It routes customer queries to specialised agents for marketing and learning-related support.

## Features

- **Intelligent Routing:** Classifies queries and directs them to the appropriate agent.
- **Marketing Agent:** Handles promotional offers and discount-related queries.
- **Learning Agent:** Answers course-related questions using a RAG-based knowledge base.
- **Conversation Memory:** Maintains conversation state using LangGraph's checkpointer.

## Tech Stack

- TypeScript & Bun
- LangChain & LangGraph
- Groq LLM (`openai/gpt-oss-120b`)
- Pinecone Vector Database
- OpenAI Embeddings

## Architecture

```mermaid
flowchart TD
    A[Customer Query] --> B[Front Desk Agent]
    B -->|Marketing| C[Marketing Agent]
    B -->|Learning| D[Learning Agent]
    B -->|General Response| E[Direct Response]
    C --> F[Customer Response]
    D --> F
    E --> F
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Abishek1254/customer-support-agent.git
cd customer-support-agent
```

### 2. Install dependencies

```bash
bun install
```

### 3. Configure environment variables

Create a `.env` file and add:

```env
GROQ_API_KEY=
OPENAI_API_KEY=
PINECONE_API_KEY=
PINECONE_INDEX_NAME=
TAVILY_API_KEY=
```

### 4. Run the application

```bash
bun run src/graph.ts
```

## Author

**Abhishek Salaria**

[GitHub](https://github.com/Abishek1254)
