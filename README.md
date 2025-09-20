# Agentic RAG Starter

Spin up a modern, production-minded RAG stack in a day. Go beyond "retrieve + answer" with an agent that can plan steps, call tools, and verify its own work. The template covers ingestion (PDF/HTML/MD), chunking & embeddings, a plug-in vector store (pgvector/Qdrant), optional re-ranking, and a slim evaluation harness (RAG-style precision/faithfulness checks + task unit tests) so you can measure improvements instead of guessing. Model adapters make it easy to switch between cloud and local LLMs, while simple guardrails (prompt/PII basics) and logging give you confidence to demo to stakeholders quickly. Ideal for teams who want a clean starting point that already thinks about observability, evals, and cost.

## 🚀 Features

- **Agentic RAG**: Beyond simple retrieval - agents that can plan, use tools, and self-verify
- **Multi-format Ingestion**: Support for PDF, HTML, and Markdown documents
- **Flexible Vector Stores**: Choose between pgvector (PostgreSQL) or Qdrant
- **Model Adapters**: Easy switching between cloud (OpenAI, Anthropic) and local LLMs
- **Evaluation Framework**: Built-in RAG evaluation with precision, faithfulness, and unit tests
- **Guardrails**: Basic prompt and PII protection
- **Observability**: Comprehensive logging and monitoring
- **Production Ready**: Designed for deployment and scaling

## 📋 Prerequisites

- Python 3.8+
- Docker (for vector stores)
- API keys for your chosen LLM provider (OpenAI, Anthropic, etc.)

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/EdisonTKPcom/agentic-rag-starter.git
   cd agentic-rag-starter
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys and configuration
   ```

## 🚀 Quick Start

1. **Start the vector store**
   ```bash
   docker-compose up -d vector-store
   ```

2. **Ingest documents**
   ```bash
   python scripts/ingest.py --input-dir ./data --output-dir ./processed
   ```

3. **Run the agent**
   ```bash
   python main.py --query "What are the key features of this RAG system?"
   ```

## 📁 Project Structure

```
agentic-rag-starter/
├── src/
│   ├── agents/          # Agent implementations
│   ├── ingestion/       # Document ingestion pipeline
│   ├── models/          # LLM adapters and interfaces
│   ├── stores/          # Vector store implementations
│   ├── evaluation/      # Evaluation and testing framework
│   └── utils/           # Utility functions
├── scripts/             # Utility scripts
├── data/                # Sample data and documents
├── tests/               # Unit and integration tests
├── docker-compose.yml   # Container orchestration
├── requirements.txt     # Python dependencies
└── README.md           # This file
```

## 🔧 Configuration

### Vector Stores

**PostgreSQL with pgvector:**
```yaml
vector_store:
  type: pgvector
  host: localhost
  port: 5432
  database: rag_db
```

**Qdrant:**
```yaml
vector_store:
  type: qdrant
  host: localhost
  port: 6333
```

### LLM Models

**OpenAI:**
```yaml
llm:
  provider: openai
  model: gpt-4
  api_key: ${OPENAI_API_KEY}
```

**Local Models:**
```yaml
llm:
  provider: local
  model: llama-2-7b-chat
  base_url: http://localhost:8000
```

## 🧪 Evaluation

Run the evaluation suite to measure your RAG system's performance:

```bash
# Run all evaluations
python -m pytest tests/evaluation/ -v

# Run specific evaluation
python scripts/evaluate.py --metric precision --dataset test_set.json
```

### Metrics

- **Precision**: Accuracy of retrieved information
- **Faithfulness**: How well responses match source documents
- **Relevance**: How relevant retrieved documents are to queries
- **Latency**: Response time performance

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with inspiration from modern RAG research
- Thanks to the open-source community for amazing tools and libraries
- Special thanks to contributors and early adopters

## 📞 Support

If you have questions or need help:

- 📧 Email: support@example.com
- 💬 Discord: [Join our community](https://discord.gg/example)
- 🐛 Issues: [GitHub Issues](https://github.com/EdisonTKPcom/agentic-rag-starter/issues)

---

⭐ **Star this repo** if you find it helpful!gentic-rag-starter

Spin up a modern, production-minded RAG stack in a day. Go beyond “retrieve + answer” with an agent that can plan steps, call tools, and verify its own work. The template covers ingestion (PDF/HTML/MD), chunking & embeddings, a plug-in vector store (pgvector/Qdrant), optional re-ranking, and a slim evaluation harness (RAG-style precision/faithfulness checks + task unit tests) so you can measure improvements instead of guessing. Model adapters make it easy to switch between cloud and local LLMs, while simple guardrails (prompt/PII basics) and logging give you confidence to demo to stakeholders quickly. Ideal for teams who want a clean starting point that already thinks about observability, evals, and cost.
