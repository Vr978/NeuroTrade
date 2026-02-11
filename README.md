# FinAI Agent: Intelligent Trading System

An enterprise-grade autonomous trading platform powered by locally-deployed Large Language Models, Apache Spark for distributed processing, and advanced Retrieval-Augmented Generation (RAG) techniques for context-aware market analysis.

---

## Overview

This project implements a cutting-edge AI trading system that combines the power of local language models with real-time market data processing. By utilizing Ollama for LLM deployment, ChromaDB for vector-based memory, and Apache Spark for scalable data processing, this system provides intelligent, data-driven trading insights without relying on external AI APIs.

**Status:** 🟢 Active Development

---

## Core Capabilities

### 🤖 Autonomous LLM-Powered Analysis
- Finance-optimized language model running locally via Ollama
- Zero dependency on third-party AI API services
- Fully customizable prompts and model configurations
- Optimized inference pipeline for trading scenarios

### ⚡ High-Performance Data Processing
- Distributed computation using Apache Spark
- Real-time market data streaming via Kafka
- Live technical indicator computation
- Concurrent multi-asset analysis

### 🧠 Intelligent Memory Architecture
- Vector-based episodic memory using ChromaDB
- Semantic similarity search for historical patterns
- Automated importance weighting for decisions
- Intelligent memory consolidation and pruning
- Context-sensitive information retrieval

### 📚 Advanced RAG Implementation
- Dual-stage retrieval: BM25 sparse + dense vector embeddings
- Cross-encoder reranking for precision
- Market-condition-aware context filtering
- Automated index optimization and maintenance
- Temporal windowing for relevant data selection
- Tunable relevance scoring thresholds

### 📊 Comprehensive Market Intelligence
- Multi-source financial data aggregation
- Real-time technical analysis (RSI, MACD, Bollinger Bands, etc.)
- Market regime detection and context integration
- News sentiment analysis
- Historical pattern matching
- Multi-factor risk assessment

---

## Technology Stack

| Component | Technology |
|-----------|-----------|
| **Language Model** | Ollama (Custom Finance Model) |
| **Vector Database** | ChromaDB + DuckDB |
| **Retrieval System** | Hybrid BM25 + Dense Vectors |
| **Reranker** | Cross-Encoder (MiniLM-L6) |
| **Big Data Processing** | Apache Spark 3.x |
| **Stream Processing** | Apache Kafka |
| **Market Data Provider** | Alpaca Markets API |
| **Embeddings** | OpenAI text-embedding-ada-002 |
| **NLP Libraries** | NLTK, Hugging Face Transformers |

---

## System Architecture

The platform follows a microservices-inspired architecture with distinct processing layers:

```
┌──────────────────────────────────────────────────────────────────┐
│                         Data Ingestion Layer                      │
│  ┌────────────────┐         ┌──────────────────┐                │
│  │  Alpaca Market │────────▶│  Apache Kafka    │                │
│  │  Data Stream   │         │  Message Broker  │                │
│  └────────────────┘         └──────────────────┘                │
└───────────────────────────────────┬──────────────────────────────┘
                                    │
┌───────────────────────────────────▼──────────────────────────────┐
│                       Processing Layer                            │
│  ┌──────────────────┐         ┌──────────────────┐              │
│  │  Spark Streaming │────────▶│  Technical       │              │
│  │  Engine          │         │  Indicators      │              │
│  └──────────────────┘         └──────────────────┘              │
└───────────────────────────────────┬──────────────────────────────┘
                                    │
┌───────────────────────────────────▼──────────────────────────────┐
│                      Intelligence Layer                           │
│  ┌──────────────────┐         ┌──────────────────┐              │
│  │  Research Data   │────────▶│                  │              │
│  │  Aggregator      │         │   Local LLM +    │              │
│  └──────────────────┘         │   RAG Engine     │              │
│                               │   (Ollama)       │              │
│  ┌──────────────────┐         │                  │              │
│  │  ChromaDB Vector │◀───────▶│                  │              │
│  │  Memory Store    │         └────────┬─────────┘              │
│  └──────────────────┘                  │                        │
└────────────────────────────────────────┼────────────────────────┘
                                         │
┌────────────────────────────────────────▼────────────────────────┐
│                       Decision Layer                             │
│  ┌──────────────────┐         ┌──────────────────┐             │
│  │  Trading Agent   │────────▶│  Risk-Adjusted   │             │
│  │  Orchestrator    │         │  Decision Engine │             │
│  └──────────────────┘         └──────────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

---

## Component Details

### RAG Pipeline
The Retrieval-Augmented Generation system enhances LLM responses with relevant historical and real-time data:

- **Hybrid Search**: Combines lexical (BM25) and semantic (vector embeddings) retrieval
- **Intelligent Reranking**: Cross-encoder model scores and reorders results for optimal relevance
- **Context-Aware Filtering**: Incorporates current market conditions and time windows
- **Dynamic Index Management**: Automatic updates and performance optimization
- **Flexible Configuration**: Customizable result counts and relevance cutoffs

### Memory System
ChromaDB-powered memory enables the system to learn from past decisions:

- **Persistent Storage**: All trading decisions stored as vector embeddings
- **Contextual Retrieval**: Market-state-aware similarity search
- **Priority Scoring**: Automated weighting based on outcome and confidence
- **Smart Consolidation**: Periodic aggregation of related memories
- **Temporal Decay**: Time-sensitive relevance adjustment

### Analysis Engine
Multi-stage analytical pipeline processes diverse data sources:

- **Data Fusion**: Combines technical indicators, news, and research
- **Technical Computation**: Real-time calculation of market metrics
- **Context Assessment**: Evaluates overall market conditions (bull/bear/volatile)
- **Risk Modeling**: Multi-dimensional risk factor analysis
- **Pattern Detection**: Identifies recurring price and volume patterns

---

## Configuration

Environment variables control system behavior. Example configuration:

```bash
# RAG System
RAG_INDEX_DIR=./rag_indices
RAG_MIN_RELEVANCE_SCORE=0.5
RAG_UPDATE_INTERVAL_HOURS=4
RAG_MAX_RESULTS=5

# LLM Settings
OLLAMA_MODEL=finance-llm:latest
OLLAMA_HOST=http://localhost:11434

# Data Sources
ALPACA_API_KEY=your_key_here
ALPACA_SECRET_KEY=your_secret_here

# Spark Configuration
SPARK_MASTER=local[*]
SPARK_EXECUTOR_MEMORY=4g
```

---

## Getting Started

### Prerequisites
- Python 3.9+
- Apache Spark 3.x
- Ollama installed and running
- Alpaca Markets account (for live data)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd FinAI-Agent-RAG-Spark-Pipeline

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration
```

### Running the System

```bash
# Start Ollama service
ollama serve

# Pull the finance model
ollama pull finance-llm:latest

# Run the trading system
python main.py
```


---

## Project Structure

```
├── src/                        # Source code
│   ├── core/                  # Core trading engine and config
│   │   ├── trading_engine.py  # Main trading orchestration
│   │   └── config.py          # Configuration management
│   ├── intelligence/          # AI and knowledge components
│   │   ├── knowledge_store.py    # Vector-based memory system
│   │   ├── rag_engine.py         # RAG retrieval system
│   │   ├── research_aggregator.py   # Multi-source research
│   │   └── context_retriever.py     # Contextual retrieval
│   └── data_streaming/        # Real-time data processing
│       └── market_streamer.py    # Market data streaming
├── main.py                     # Application entry point
├── requirements.txt            # Python dependencies
├── Dockerfile                  # Container configuration
├── docker-compose.yml          # Multi-container setup
└── modelfile                   # Ollama model configuration
```


---

## Contributing

We welcome contributions! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

This project leverages several open-source technologies and frameworks. We are grateful to the communities behind Apache Spark, Ollama, ChromaDB, and the broader ML/AI ecosystem.