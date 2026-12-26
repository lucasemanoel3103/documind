# DocuMind

Assistente inteligente para consulta de documentos utilizando arquitetura RAG (Retrieval-Augmented Generation), busca semântica e inteligência artificial generativa.

## Objetivo

Desenvolver uma aplicação backend capaz de processar documentos, gerar embeddings, recuperar informações relevantes e produzir respostas contextualizadas.

## Tecnologias

- Node.js
- TypeScript
- NestJS
- PostgreSQL 17
- pgvector
- Docker
- Docker Compose

## Funcionalidades planejadas

- [ ] Autenticação e autorização
- [ ] Upload e processamento de documentos
- [ ] Chunking de documentos
- [ ] Geração de embeddings
- [ ] Busca por similaridade vetorial
- [ ] Pipeline RAG
- [ ] Respostas com referências aos documentos
- [ ] Histórico de conversas
- [ ] Testes automatizados
- [ ] Pipeline CI/CD

## Infraestrutura implementada

- [x] Configuração inicial do NestJS
- [x] PostgreSQL com pgvector
- [x] Docker Compose
- [x] Persistência de dados
- [x] Healthcheck do banco de dados
- [x] Configuração por variáveis de ambiente
- [x] Script de inicialização do pgvector

## Executando localmente

### Pré-requisitos

- Node.js
- npm
- Docker
- Docker Compose

### Instalação

```bash
npm install
cp .env.example .env
```

Configure as variáveis de ambiente no arquivo `.env`.

### Inicializando a infraestrutura

```bash
docker compose up -d
```

### Executando a aplicação

```bash
npm run start:dev
```

A API estará disponível em `http://localhost:3000`.

## Status do projeto

Em desenvolvimento.

## Autor

Lucas Emanoel