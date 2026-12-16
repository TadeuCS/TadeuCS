# Tadeu Sousa

**AI Engineer Specialist | Agentic Systems, AI Harness & Distributed Architecture (Java 21 • TypeScript • Cloud/GitOps)**

Engenheiro de Software com sólida base em sistemas distribuídos corporativos e foco em **AI Engineering**, **Agentic Workflows**, **Spec-Driven Development (SDD)** e infraestrutura **Cloud/GitOps** pronta para produção.

---

## Tech Stack

### Core & Application
![Java 1.7-21](https://img.shields.io/badge/Java-1.7--21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![React + TypeScript](https://img.shields.io/badge/React_+_TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)

### Data, AI & Observability
![PostgreSQL pgvector](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-Observability-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![N8N](https://img.shields.io/badge/n8n-Self--Hosted-EA4B71?style=flat-square&logo=n8n&logoColor=white)

### Cloud, Containers & GitOps
![Docker](https://img.shields.io/badge/Docker-Compose_%26_DevContainer-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes Rancher OCI](https://img.shields.io/badge/Kubernetes-Rancher_OCI-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Lambda_%2F_ECS_%2F_SQS_%2F_S3-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-Pipeline-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?style=flat-square&logo=argo&logoColor=white)

---

## O que eu construo

- **AI Harness & SDD (Spec-Driven Development)**: Governança corporativa de engenharia assistida por IA — padronização multi-harness (Claude Code, Codex CLI, OpenCode, Gemini/Antigravity, Grok), MCP Servers customizados, hooks de validação, skills versionáveis e distribuição via Sonatype Nexus.
- **FinOps & Fallback Multi-LLM**: Roteamento inteligente por complexidade e custo entre modelos frontier, tiers gratuitos (Groq, OpenRouter) e execução local (Ollama/vLLM), com Circuit Breaker (Resilience4j), cache semântico em Redis e telemetria no LangSmith.
- **RAG Híbrido & Graphify**: Memória semântica corporativa combinando busca híbrida (BM25 + `pgvector`) e grafos de conhecimento (*Feature → Regra de Negócio → Serviço → Tabela → Evento*) para eliminar alucinações em agentes de código e negócio.
- **Segurança SAST & Guardrails**: Detecção de *Prompt Injection*, sanitização de PII e vazamento de segredos em runtime, aliados a pipelines com SonarQube, Semgrep, GitGuardian e Checkstyle/ESLint/Ruff.
- **Sistemas Distribuídos & GitOps**: Arquiteturas assíncronas resilientes (SQS, DLQ, *Idempotency-Key*, locks distribuídos com Redis), pipelines duais (GitLab CI + ArgoCD em Rancher OCI e GitHub Actions + AWS Lambda/ECS) e workers com *Scale to Zero* via KEDA/Knative.

---

## Arquitetura do Portfólio

Os 5 repositórios âncora formam um ecossistema integrado de engenharia agêntica, observabilidade e entrega contínua:

```mermaid
flowchart LR
    H["ai-harness-enterprise-kit (Governanca, SDD, MCPs & Nexus)"] -->|"Padroes, Specs & Hooks"| W["agentic-sdd-workflows (Orquestracao SDD & Scale-to-Zero)"]
    B["project-brain-rag-graphify (RAG Hibrido, Graphify & Contratos)"] -->|"Contexto & Regras via MCP"| W
    W -->|"Chamadas LLM & Guardrails"| G["llm-router-observability-guard (FinOps, Fallback, LangSmith & Security)"]
    G -->|"Traces & Metricas"| C["ai-content-engine (Automacao n8n, Discord & LinkedIn)"]
    W -->|"Eventos de PR, ADR & Releases"| C
```

---

## Projetos em Destaque

| Repositório | Problema que Resolve | Stack Principal |
| --- | --- | --- |
| [`ai-harness-enterprise-kit`](https://github.com/tadeu-sousa/ai-harness-enterprise-kit) | Elimina *drift* entre times ao padronizar specs (SDD), ADRs, hooks, skills e MCP servers para múltiplos harnesses de IA com distribuição corporativa via Nexus. | TypeScript, MCP, Docker, Nexus, SonarQube, Semgrep |
| [`llm-router-observability-guard`](https://github.com/tadeu-sousa/llm-router-observability-guard) | Reduz custos de tokens e evita *vendor lock-in* com roteamento Multi-LLM, fallback automático, proteção contra *Prompt Injection*, LangSmith e alertas no Discord. | Java 21, Spring Boot 3, Traefik, Redis, Postgres, LangSmith, React/TS |
| [`project-brain-rag-graphify`](https://github.com/tadeu-sousa/project-brain-rag-graphify) | Combate alucinações em IA e falhas de concorrência unindo RAG híbrido (`pgvector`), grafo de conhecimento Graphify e fluxo assíncrono idempotente com SQS/S3/D4Sign. | Java 21, Spring Boot 3, Python, pgvector, Redis, LocalStack, React/TS |
| [`agentic-sdd-workflows`](https://github.com/tadeu-sousa/agentic-sdd-workflows) | Automatiza o ciclo `Spec → Plano → TDD → SAST → Review → PR` com múltiplos agentes via Multica, GitOps (GitLab CI + ArgoCD/Rancher OCI) e *Scale to Zero* na AWS/KEDA. | TypeScript, Python, Multica, MCP, GitLab CI, ArgoCD, AWS, KEDA |
| [`ai-content-engine`](https://github.com/tadeu-sousa/ai-content-engine) | Transforma eventos reais de engenharia (commits, PRs, ADRs e métricas do LangSmith) em conteúdo técnico estruturado com aprovação humana via Discord e publicação no LinkedIn. | n8n (Queue Mode), Redis, Postgres, OpenRouter/Groq, Discord, LinkedIn API |

---

## Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tadeu_Sousa-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tadeu-sousa)
[![GitHub](https://img.shields.io/badge/GitHub-tadeu--sousa-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/tadeu-sousa)
