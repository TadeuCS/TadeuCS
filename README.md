# Tadeu Sousa

**AI Engineer Specialist | Agentic Workflows, AI Harness & RAG | Java 21, TypeScript, Cloud/GitOps (AWS & Rancher OCI) | N8N & LangSmith**

Mais de 11 anos de engenharia de software (Java 1.7 a 21, React + TypeScript, Flutter, Python) e arquitetura Cloud/GitOps, aplicados a **sistemas de IA prontos para produção**: governados, observáveis, seguros e economicamente viáveis.

> **Estado do portfólio (honesto).** Os cinco projetos abaixo foram construídos e testados **localmente**. Nenhum está publicado, implantado ou com demo no ar, e nenhum teve a stack completa subida com `docker compose up` nem teste end-to-end real. O SonarQube ainda não foi executado em nenhum deles. Veja [como cada projeto foi validado](#como-cada-projeto-foi-validado).

---

## Em 30 segundos

- **O que é:** cinco repositórios independentes que cobrem o ciclo de IA aplicada em engenharia: governança de harness, roteamento multi-LLM, RAG híbrido, orquestração SDD e automação de conteúdo.
- **Como se conectam:** por contratos (HTTP e MCP), sem acoplamento de runtime entre eles. Veja o [diagrama](#arquitetura-do-portfólio).
- **Diferencial:** cada projeto tem ADRs, testes automatizados, meta de cobertura de 90% no CI e uma seção de limitações escrita de propósito.
- **O que foi medido:** 130 + 72 testes no roteador, 261 no Project Brain, 334 no orquestrador SDD, 227 no motor de conteúdo e 48 shell + 7 vitest no kit de harness, todos rodados localmente em 2026-12-17.
- **O que não foi feito:** nada publicado, sem CI real executado, sem SonarQube e sem e2e com a stack no ar.

---

## O que eu construo

- **AI Harness & Spec-Driven Development (SDD):** governança de engenharia assistida por IA em vários harnesses (Claude Code, Codex CLI, OpenCode, Gemini/Antigravity, Grok), com hooks, skills empacotadas como plugin, MCP próprio e ADRs.
- **Roteamento multi-LLM e FinOps:** tiers de custo/qualidade, fallback automático, circuit breaker (Resilience4j), guarda contra *prompt injection*, redação de PII e auditoria.
- **RAG híbrido e grafo de conhecimento:** busca BM25 + vetor sobre regras de negócio por feature, grafo de relações e fluxo assíncrono idempotente (SQS, S3, webhook).
- **Workflows agênticos:** ciclo `SPEC → PLAN → TDD → SAST → REVIEW → PR` com checkpoints humanos, GitOps (GitLab CI → ArgoCD → Rancher) e scale-to-zero (KEDA/Knative).
- **Automação com N8N:** eventos do GitHub viram rascunho de post com aprovação humana, em modo dry-run por padrão.

---

## Destaques de engenharia

| Decisão | Onde está |
| --- | --- |
| Contrato HTTP versionado entre projetos: os workflows n8n usam `POST /api/v1/chat/completions` do roteador, com snapshot em `contracts/llm-router.snapshot.yaml` | `ai-content-engine` |
| Seguro por padrão: `LINKEDIN_DRY_RUN=true` e stubs ligados; publicação real exige passos manuais fora do repositório | `ai-content-engine` |
| Confiança em `X-Forwarded-For` restrita ao Traefik (sub-rede fixa e `LLM_ROUTER_TRUSTED_PROXIES`), e dashboard do Traefik só em `127.0.0.1` | `llm-router-observability-guard` |
| Meta de cobertura de 90% no CI de cada repositório, com badges estáticos e honestos sobre a data e o SHA da medição | todos os repositórios |
| Integração desacoplada: o executor real de agentes e a Multica ficam atrás de `TaskDelegator`, desligados e documentados em ADR | `agentic-sdd-workflows` |
| Governança como código: hooks de segurança, plugin com 2 skills e MCP `mcp-adr-governance` para consultar ADRs | `ai-harness-enterprise-kit` |
| Limitações registradas no próprio README (tags de imagem não conferidas, manifestos validados só estaticamente, sem autenticação nos painéis) | README de cada repositório (seção de limitações ou backlog) |

---

## Arquitetura do portfólio

Os cinco repositórios são independentes, mas se conectam por contratos. Linha cheia é integração existente no código (por contrato HTTP/MCP); linha tracejada é convenção ou uso opcional.

```mermaid
flowchart LR
  P1["Projeto 1<br/>ai-harness-enterprise-kit<br/>plugin, hooks, MCP de ADRs"]
  P2["Projeto 2<br/>llm-router-observability-guard<br/>roteador multi-LLM"]
  P3["Projeto 3<br/>project-brain-rag-graphify<br/>RAG, grafo e contratos"]
  P4["Projeto 4<br/>agentic-sdd-workflows<br/>orquestrador SDD e MCP"]
  P5["Projeto 5<br/>ai-content-engine<br/>workflows n8n"]

  P3 -->|"HTTP: rag-engine"| P4
  P2 -->|"POST /api/v1/chat/completions"| P5
  P1 -.->|"padrões SDD, ADRs, hooks"| P2
  P1 -.->|"padrões SDD, ADRs, hooks"| P3
  P1 -.->|"padrões SDD, ADRs, hooks"| P4
  P1 -.->|"padrões SDD, ADRs, hooks"| P5
```

Como ler:

- **Projeto 3 → Projeto 4:** o `mcp-project-brain` (MCP stdio do Projeto 4, tools `search_business_rules` e `get_feature_subgraph`) e o passo `PLAN` do orquestrador consultam o `rag-engine` do Projeto 3. No compose do Projeto 4 isso é o profile `brain`.
- **Projeto 2 → Projeto 5:** os workflows do n8n chamam `POST /api/v1/chat/completions` do roteador (contrato em `contracts/llm-router.snapshot.yaml` do Projeto 5). Por padrão apontam para um stub interno; trocar para o roteador real é mudar `LLM_BASE_URL`.
- **Projeto 1 → todos (tracejado):** é o modelo de governança (specs, ADRs, `GUIDELINES.md`, hooks, política de SAST) que os demais repositórios seguem por convenção. Não há dependência de runtime entre eles.
- **Projeto 4 → Projeto 2:** não há chamada hoje; o orquestrador usa executores fake ou esqueleto. Também não há integração real com Multica: ela fica atrás de `TaskDelegator` e está desligada (ADR 0006).

---

## Stack

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![React + TypeScript](https://img.shields.io/badge/React_+_TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL pgvector](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose_%26_DevContainer-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes Rancher OCI](https://img.shields.io/badge/Kubernetes-Rancher_OCI-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Lambda_%2F_SQS_%2F_S3-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-Pipeline-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![N8N](https://img.shields.io/badge/n8n-Self--Hosted-EA4B71?style=flat-square&logo=n8n&logoColor=white)

---

## Projetos

Os nomes abaixo são os dos repositórios locais. Nenhum foi publicado ainda, então não há links.

| # | Repositório | O que resolve | Stack | Status |
| --- | --- | --- | --- | --- |
| 1 | `ai-harness-enterprise-kit` | Evita *drift* de configuração entre harnesses de IA: specs, ADRs, hooks de segurança, plugin com 2 skills (`sdd-feature-kickoff`, `sast-security-audit`) e MCP `mcp-adr-governance`; `harness-sync` e publicação em Nexus (dry-run). | TypeScript (MCP, vitest), shell, Docker Compose (Nexus, SonarQube, Semgrep) | Local, revisado. 48 testes shell + 7 vitest (90,29% de linhas no TypeScript medido). Compose validado só com `config`. |
| 2 | `llm-router-observability-guard` | Roteia chat por tiers (Anthropic, Gemini/Groq, OpenRouter, local) com fallback, rate limit, idempotência, guarda de prompt injection e PII, métricas FinOps e dashboard. | Java 21, Spring Boot 3, Resilience4j, Traefik, Postgres, Redis, LocalStack, React (Vite) | Local, revisado. Backend (130 testes, 95,9%) e dashboard (72 testes, 100%); CI e manifestos GitOps escritos, não executados. Sem autenticação em `/api/v1` (backlog). |
| 3 | `project-brain-rag-graphify` | Base de regras de negócio com busca híbrida (BM25 + vetor, RRF), grafo por feature e worker de contratos (SQS → PDF no S3 → provedor → webhook) com portal web. | Java 21 / Spring Boot, Python, React + TypeScript, Postgres/pgvector, Redis, LocalStack, WireMock | Local, revisado. 261 testes (worker 139, engine 52, portal 70), cobertura de 97,1% a 98,8%. D4Sign/DocuSign são simulados por WireMock; Evolution API fora da stack. |
| 4 | `agentic-sdd-workflows` | Orquestra runs SDD com checkpoints humanos, MCP para o Projeto 3, console React e infra GitOps/scale-to-zero. | Node 22, TypeScript, React, Lambda (LocalStack), SQS, KEDA, Knative, ArgoCD, GitLab CI, GitHub Actions | Local, revisado. 334 testes, 99,6% de linhas e 91,6% de ramos (mínimo por pacote). Etapa `PR` só grava arquivo; nenhum agente real é chamado. |
| 5 | `ai-content-engine` | Transforma eventos do GitHub e métricas em rascunhos de post pt-BR com imagem, aprovação por link HMAC e publicação no LinkedIn **somente com dry-run desligado**. | n8n (queue mode), Node 22, Redis, Postgres, Kroki | Local, revisado. 227 testes, 96,8% a 99,05% de linhas. `LINKEDIN_DRY_RUN=true` e stubs por padrão; nunca falou com LinkedIn ou Discord reais. |

Em cada um há README, ADRs em `docs/adr/`, `.devcontainer/devcontainer.json` e `docker-compose.yml` próprios.

---

## Como cada projeto foi validado

Tudo rodou localmente, com ferramentas em containers descartáveis. Os números vêm dos badges de cada repositório, que são **estáticos**, medidos localmente em 2026-12-17 e atualizados à mão. O que **não** rodou está listado de propósito.

| Projeto | Rodou | Não rodou |
| --- | --- | --- |
| 1 | Testes shell (hook, `harness-sync`, plugin, publicação em dry-run), vitest e `tsc` do MCP, `docker compose config`, gitleaks, actionlint | SonarQube, `compose up` (Nexus/SonarQube), pipeline real |
| 2 | `mvn verify` (130 testes, JaCoCo 95,9%), dashboard (72 testes), testes de infra (44), smoke contra servidor fake, `compose config`, actionlint, zizmor, gitleaks | SonarQube, `compose up` e e2e, build de imagens, Semgrep, osv-scanner |
| 3 | JUnit e JaCoCo no worker, pytest no engine, vitest no portal, testes de infra do compose (40), `compose config`, gitleaks | SonarQube, `compose up` e e2e (Postgres, Redis, SQS, LocalStack), osv-scanner, Semgrep |
| 4 | Vitest por módulo com cobertura, testes de infra (93), scripts de deploy e GitOps com testes, smoke contra servidor fake, `compose config`, gitleaks, osv-scanner | SonarQube, `compose up`, Lambda real no LocalStack, ArgoCD/KEDA/Knative em cluster |
| 5 | Testes dos workflows n8n, renderer e stubs com cobertura, testes de infra (73), scripts, `compose config`, gitleaks | SonarQube, `compose up`, n8n real executando os workflows, Kroki |

Cada projeto também passou por **revisão independente** feita por um agente distinto de quem implementou. Resultados e pendências estão no relatório de auditoria do portfólio. Os repositórios não foram publicados.

---

## Estado e limitações

- Nada publicado, implantado ou com demo no ar; sem links para os repositórios por enquanto.
- Pipelines (GitLab CI e GitHub Actions) escritos, mas **não executados** em runners reais; manifestos Kubernetes validados só estaticamente.
- Sem `docker compose up` da stack completa e sem teste end-to-end real; SonarQube não executado.
- Ainda faltam: GIFs de demonstração (exigem a stack no ar), execução do SonarQube e publicação dos repositórios.

---

## Contato

LinkedIn: Tadeu Sousa (link será adicionado quando os repositórios forem publicados).
