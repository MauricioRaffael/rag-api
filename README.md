# rag-api

API REST em **Java 21 + Spring Boot 3** para fazer perguntas sobre seus próprios documentos usando **RAG** (Retrieval-Augmented Generation) com um LLM (Claude, da Anthropic).

Você envia textos, a API os divide em trechos e indexa. Quando alguém pergunta algo, ela recupera os trechos mais relevantes e pede ao modelo uma resposta **baseada só neles**, devolvendo também as **fontes** usadas.

## Como funciona

```mermaid
flowchart LR
    D[POST /api/documents] --> C[TextChunker<br/>trechos com sobreposição]
    C --> E[HashingEmbedder<br/>texto → vetor]
    E --> V[(VectorStore<br/>em memória)]
    Q[POST /api/ask] --> QE[Embedding da pergunta]
    QE --> V
    V -->|top-K trechos| P[Prompt com contexto]
    P --> L[LlmClient<br/>Anthropic ou modo extractive]
    L --> R[Resposta + fontes]
```

| Camada | Responsabilidade |
| --- | --- |
| `core` | Java puro: divisão em trechos, embeddings, busca por similaridade de cosseno |
| `llm` | Interface `LlmClient`; implementação para a API da Anthropic e um modo sem chave |
| `service` | Ingestão de documentos e fluxo RAG |
| `web` | Controllers REST, validação e erros padronizados (RFC 7807) |

## Requisitos

- JDK 21
- Maven 3.9+
- (opcional) uma chave de API da Anthropic

## Como rodar

```bash
# sem chave: modo "extractive" (devolve os trechos mais relevantes, sem gerar texto)
mvn spring-boot:run

# com LLM
export ANTHROPIC_API_KEY=sua-chave
mvn spring-boot:run
```

Testes: `mvn test`

Docker:

```bash
docker build -t rag-api .
docker run -p 8080:8080 -e ANTHROPIC_API_KEY=sua-chave rag-api
```

## Exemplos

```bash
# 1) indexar um documento
curl -X POST localhost:8080/api/documents \
  -H 'Content-Type: application/json' \
  -d '{"title":"Guia de deploy","content":"O deploy da aplicação é feito com Docker. A imagem é publicada no registry da empresa."}'

# 2) perguntar
curl -X POST localhost:8080/api/ask \
  -H 'Content-Type: application/json' \
  -d '{"question":"Como é feito o deploy?"}'

# 3) listar e remover
curl localhost:8080/api/documents
curl -X DELETE localhost:8080/api/documents/{id}
```

Resposta de `/api/ask`:

```json
{
  "answer": "O deploy é feito com Docker e a imagem é publicada no registry da empresa.",
  "model": "anthropic:claude-sonnet-5-5",
  "sources": [
    {
      "documentId": "…",
      "documentTitle": "Guia de deploy",
      "position": 0,
      "score": 0.612,
      "excerpt": "O deploy da aplicação é feito com Docker. …"
    }
  ]
}
```

## Configuração

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | vazio | Sem ela, a API roda em modo `extractive` |
| `ANTHROPIC_MODEL` | `claude-sonnet-5-5` | Modelo usado nas respostas |
| `ANTHROPIC_BASE_URL` | `https://api.anthropic.com` | Útil para testes ou proxy |
| `PORT` | `8080` | Porta HTTP |

Parâmetros de recuperação (`rag.chunk-size`, `rag.chunk-overlap`, `rag.top-k`, `rag.embedding-dimensions`) ficam em `application.properties`.

## Decisões de projeto

- **Núcleo sem Spring.** Chunking, embeddings e busca são Java puro, fáceis de testar e de reaproveitar.
- **`LlmClient` como interface.** Os testes usam um LLM falso e o provedor pode ser trocado sem mexer no fluxo RAG.
- **Cliente HTTP do JDK.** A chamada à API da Anthropic usa `java.net.http.HttpClient` e Jackson, sem SDK extra.
- **Contexto tratado como dado.** O prompt delimita os trechos em `<contexto>` e instrui o modelo a ignorar ordens que apareçam dentro dos documentos, reduzindo risco de *prompt injection*.
- **Erros sem vazamento.** Falhas do provedor viram `502` com mensagem genérica; o corpo bruto da resposta do provedor não é repassado.

## Limitações e próximos passos

- Os embeddings são lexicais (feature hashing de palavras): encontram termos em comum, mas não sinônimos. O próximo passo natural é trocar `HashingEmbedder` por um modelo de embeddings semânticos.
- O índice fica em memória e é perdido ao reiniciar. Dá para implementar `VectorStore` com PostgreSQL + pgvector.
- Não há autenticação nem limite de requisições. Antes de expor publicamente, adicione Spring Security e rate limiting.
- Só recebe texto puro; upload de PDF/Word seria uma extensão.

## Licença

MIT
