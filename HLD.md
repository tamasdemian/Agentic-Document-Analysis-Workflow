# HLD - Agentic Document Analysis

## 1. Overview

### Objective

Demonstrate practical AI engineering techniques used in modern enterprise applications:

* OpenAI API integration
* Tool Calling
* MCP (Model Context Protocol)
* Structured Outputs
* FastAPI services
* Observability
* Evaluation
* Cost Monitoring

This project intentionally focuses on engineering concerns rather than autonomous AI behavior.

---

## 2. Architectural Principles

| Principle    | Description                                                    |
| ------------ | -------------------------------------------------------------- |
| API First    | All functionality exposed through REST APIs                    |
| Observable   | Every LLM interaction should be traceable                      |
| Structured   | No free-form parsing whenever structured outputs are available |
| Tool-Based   | External capabilities exposed through MCP tools                |
| Measurable   | Cost, latency and quality metrics collected                    |
| Reproducible | Dockerized deployment                                          |

---

## 3. Technology Stack

| Area             | Technology       |
| ---------------- | ---------------- |
| LLM              | OpenAI GPT-4.1   |
| Tool Calling     | OpenAI Tools API |
| MCP              | MCP Python SDK   |
| API              | FastAPI          |
| Validation       | Pydantic         |
| Persistence      | SQLite           |
| ORM              | SQLAlchemy       |
| Observability    | LangSmith        |
| Data Processing  | Polars           |
| Testing          | Pytest           |
| Evaluation       | DeepEval         |
| Containerization | Docker           |
| CI/CD            | GitHub Actions   |

---

## 4. High Level Architecture

```text
                    +----------------+
                    |     Client     |
                    +--------+-------+
                             |
                             v
                    +----------------+
                    |    FastAPI     |
                    +--------+-------+
                             |
                             v
                    +----------------+
                    | OpenAI Service |
                    +--------+-------+
                             |
                +------------+------------+
                |                         |
                v                         v
      +----------------+      +--------------------+
      | Structured     |      |   MCP Client       |
      | Output Parser  |      +----------+---------+
      +----------------+                 |
                                         |
                  +----------------------+----------------------+
                  |                      |                      |
                  v                      v                      v
        +----------------+   +----------------+   +----------------+
        | Summary Tool   |   | Entity Tool    |   | Cost Tool      |
        +----------------+   +----------------+   +----------------+

                             |
                             v

                     +---------------+
                     |   SQLite DB   |
                     +---------------+

                             |
                             v

                     +---------------+
                     | LangSmith     |
                     +---------------+
```

---

## 5. Component Responsibilities

| Component      | Responsibility                                 |
| -------------- | ---------------------------------------------- |
| FastAPI        | Exposes REST endpoints                         |
| OpenAI Service | Prompting, tool invocation, structured outputs |
| MCP Client     | Discovers and invokes tools                    |
| Summary Tool   | Generates executive summaries                  |
| Entity Tool    | Extracts entities                              |
| Cost Tool      | Tracks token and API costs                     |
| SQLite         | Stores requests and metrics                    |
| LangSmith      | Tracing and observability                      |

---

## 6. MCP Tools

### Tool Catalog

| Tool                | Purpose                 | Output                 |
| ------------------- | ----------------------- | ---------------------- |
| summarize_document  | Executive summary       | Summary text           |
| extract_entities    | Named entity extraction | Structured entity list |
| calculate_cost      | Cost estimation         | Cost metrics           |
| retrieve_statistics | Runtime statistics      | Metrics report         |

---

## 7. API Endpoints

### Document Analysis

| Method | Endpoint       | Purpose          |
| ------ | -------------- | ---------------- |
| POST   | /analyze       | Analyze document |
| GET    | /analysis/{id} | Retrieve result  |
| GET    | /health        | Health check     |

### Metrics

| Method | Endpoint | Purpose          |
| ------ | -------- | ---------------- |
| GET    | /metrics | Runtime metrics  |
| GET    | /costs   | Cost statistics  |
| GET    | /traces  | Trace references |

---

## 8. Structured Output Schema

### Analysis Result

| Field              | Type    |
| ------------------ | ------- |
| document_type      | string  |
| summary            | string  |
| entities           | list    |
| confidence         | float   |
| processing_cost    | float   |
| processing_time_ms | integer |

---

## 9. Observability

### Collected Metrics

| Metric           | Description                |
| ---------------- | -------------------------- |
| Request Count    | Number of analyses         |
| Latency          | End-to-end processing time |
| Token Usage      | OpenAI consumption         |
| Cost             | Estimated API spend        |
| Tool Invocations | MCP tool calls             |
| Error Rate       | Failed requests            |

### Tracing

| Trace Event                 |
| --------------------------- |
| Request Received            |
| Prompt Created              |
| Tool Selected               |
| Tool Executed               |
| Structured Output Generated |
| Response Returned           |

---

## 10. Security Considerations

| Risk               | Mitigation                       |
| ------------------ | -------------------------------- |
| Prompt Injection   | Input filtering and instructions |
| Invalid Documents  | Validation before processing     |
| Excessive Requests | Rate limiting                    |
| Malformed Outputs  | Pydantic validation              |

---

## 11. Evaluation Strategy

### Functional Evaluation

| Metric                  | Target |
| ----------------------- | ------ |
| JSON Validation Success | 100%   |
| MCP Tool Success Rate   | >95%   |
| API Availability        | >99%   |

### Quality Evaluation

| Metric             | Framework    |
| ------------------ | ------------ |
| Answer Relevancy   | DeepEval     |
| Task Completion    | DeepEval     |
| Output Consistency | Custom Tests |

### Performance Evaluation

| Metric              | Target   |
| ------------------- | -------- |
| Latency             | <15 sec  |
| Tool Execution Time | <5 sec   |
| Cost Per Request    | Recorded |

---

## 12. Future Extensions

| Extension            | Purpose                     |
| -------------------- | --------------------------- |
| Gemini Support       | Multi-provider architecture |
| Anthropic Support    | Vendor comparison           |
| Qdrant Integration   | RAG capabilities            |
| LangGraph            | Workflow orchestration      |
| GraphRAG Integration | Knowledge graph retrieval   |
| PostgreSQL           | Production persistence      |
