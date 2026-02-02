# Chatbot API - Academia Inteligente

Esta é a API principal do sistema de Academia Inteligente, que atua como um orquestrador entre o **RAG Server**, o **MCP Server** e a LLM (via **Ollama**).

## 📋 Sumário

- [Visão Geral](#visão-geral)
- [Arquitetura do Ecossistema](#arquitetura-do-ecossistema)
- [Repositórios do Projeto](#repositórios-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Configuração e Instalação](#configuração-e-instalação)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Execução](#execução)
- [Exemplos de Uso (Endpoints)](#exemplos-de-uso-endpoints)
- [Docker](#docker)

---

## 🚀 Visão Geral

O **Chatbot API Server** é o cérebro da aplicação. Ele recebe perguntas dos usuários em linguagem natural e decide a melhor estratégia para respondê-las, utilizando:
1. **RAG (Retrieval-Augmented Generation):** Para buscar conhecimento em documentos técnicos (Markdown).
2. **MCP (Model Context Protocol):** Para consultar dados estruturados de exercícios e grupos musculares.
3. **LLM (Ollama):** Para processar o contexto e gerar a resposta final amigável.

---

## 🏗️ Arquitetura do Ecossistema

```
┌─────────────────────────────────────────────────────────────┐
│                Chatbot API (Este Repositório)               │
│              Express.js + MCP Client + RAG Client            │
└─────────────────────────────────────────────────────────────┘
         ↓                              ↓
    ┌─────────┐                   ┌─────────┐
    │ MCP     │                   │ RAG     │
    │ Server  │                   │ Server  │
    │ (3401)  │                   │ (3402)  │
    └─────────┘                   └─────────┘
         ↓                              ↓
   ┌─────────────────────────────────────────┐
   │         Ollama (http://localhost:11434) │
   │  - nomic-embed-text (embeddings)        │
   │  - qwen2.5 (ou outro modelo LLM)        │
   └─────────────────────────────────────────┘
```

---

## 📦 Repositórios do Projeto

O ecossistema é composto por três repositórios principais:

1.  **Chatbot API (Atual):** Orquestrador e interface de chat.
    *   [GitHub](https://github.com/TiagoTi/chat-academia-server)
2.  **RAG Server:** Gerenciamento de base de conhecimento e busca semântica.
    *   [GitHub](https://github.com/TiagoTi/rag-academia-server)
3.  **MCP Server:** Servidor Model Context Protocol para dados de exercícios.
    *   [GitHub](https://github.com/TiagoTi/mcp-academia-server)

---

## 🔧 Pré-requisitos

- [Bun](https://bun.sh/) instalado.
- [Ollama](https://ollama.ai/) rodando com os modelos necessários:
  ```bash
  ollama pull nomic-embed-text
  ollama pull qwen2.5:0.5b # Ou o modelo de sua preferência
  ```
- RAG Server e MCP Server devidamente configurados e rodando.

---

## ⚙️ Configuração e Instalação

Clone o repositório e instale as dependências:

```bash
git clone https://github.com/TiagoTi/chat-academia-server.git
cd chat-academia-server
bun install
```

---

## 🌍 Variáveis de Ambiente

A API pode ser configurada através das seguintes variáveis de ambiente:

| Variável | Descrição | Padrão |
|----------|-----------|---------|
| `PORT` | Porta onde a API irá rodar | `3403` |
| `RAG_SERVER_URL` | URL base do servidor RAG | `http://localhost:3402/api/embeddings` |
| `MCP_SERVER_URL` | URL base do servidor MCP (SSE) | `http://localhost:3401` |
| `OLLAMA_URL` | URL base do Ollama | `http://localhost:11434` |

---

## 🏃 Execução

Para iniciar o servidor em modo de desenvolvimento:

```bash
bun run index.ts
```

O servidor estará disponível em `http://localhost:3403`.

---

## 💡 Exemplos de Uso (Endpoints)

### 1. Verificar Status (Ping)
```bash
curl http://localhost:3403/ping
```

### 2. Chat Inteligente (Orquestrado)
O endpoint `/chat` decide automaticamente se deve usar RAG, MCP ou ambos.

```bash
curl -X POST http://localhost:3403/chat \
  -H "Content-Type: application/json" \
  -d '{
    "mensagem": "Quais exercícios de peito eu devo fazer?"
  }'
```

### 3. Consulta de Técnica (Foco em RAG)
```bash
curl -X POST http://localhost:3403/chat \
  -H "Content-Type: application/json" \
  -d '{
    "mensagem": "Como executar o agachamento corretamente?"
  }'
```

---

## 🐳 Docker

### Build da Imagem
```bash
docker image build --pull -t chatbot-server-academia .
```

### Execução do Container
```bash
docker run \
  --restart=always \
  --name chatbot-server-academia \
  --network host \
  -d \
  -e PORT=3403 \
  chatbot-server-academia
```

---

## 📝 Notas de Versão
- Protocolo MCP v2024-11-05 (Streamable HTTP).
- Suporte a múltiplos servidores MCP.
- Orquestração inteligente baseada em intenção.
