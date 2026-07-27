# OpenSearch & Bedrock

## Overview
OpenSearch = managed search/log analytics (Elasticsearch fork). Bedrock = managed access to foundation models (Claude, Titan, Llama, etc.) — directly relevant to your GenAI/RAG project work (DocuMind, Hermes).

## Diagram

```mermaid
flowchart TB
    Logs[App Logs / CloudTrail] --> OS[OpenSearch Domain]
    OS --> Kibana[OpenSearch Dashboards]
    Docs[Documents] -->|chunk + embed| Bedrock1[Bedrock: Titan Embeddings]
    Bedrock1 -->|vectors| OSVec[OpenSearch - Vector/k-NN Index]
    Query[User Query] -->|embed| Bedrock1
    Bedrock1 -->|query vector| OSVec
    OSVec -->|top-k chunks| Bedrock2[Bedrock: Claude - Generate Answer]
    Bedrock2 --> Response[Final Answer with Citations]
```

## Key Concepts

### OpenSearch
- Two flavors: **OpenSearch Service** (managed cluster, you size nodes) vs **OpenSearch Serverless** (auto-scaling, pay per usage)
- Common uses: log analytics (paired with CloudWatch Logs subscription or Firehose), full-text search, and **vector search (k-NN)** for RAG applications
- **Vector engine / k-NN index**: stores embeddings, supports approximate nearest-neighbor search — this is the piece that would replace/complement pgvector in your DocuMind-style projects if moving to AWS-native
- Security: fine-grained access control, VPC-only domains (never expose publicly), IAM-based auth

### Bedrock
- Serverless API access to multiple foundation models (Anthropic Claude, Amazon Titan, Meta Llama, Mistral, etc.) without managing GPU infrastructure
- **Knowledge Bases for Bedrock**: fully managed RAG — handles chunking, embedding, vector store (OpenSearch Serverless, Pinecone, etc.), and retrieval-augmented generation in one managed pipeline
- **Agents for Bedrock**: managed tool-calling/orchestration layer — AWS's answer to building agentic systems (relevant to your Hermes orchestrator work, as a comparison point)
- **Guardrails**: configurable content filtering, PII redaction, and topic denial — important for a fintech-adjacent GenAI product
- Model access must be explicitly requested/enabled per model in the console before first use

## Example: Bedrock RAG query (Python/boto3) + OpenSearch k-NN index

```python
import boto3, json

bedrock = boto3.client('bedrock-runtime')

# 1. Embed the user query
embed_resp = bedrock.invoke_model(
    modelId='amazon.titan-embed-text-v2:0',
    body=json.dumps({"inputText": "What is our refund policy?"})
)
query_vector = json.loads(embed_resp['body'].read())['embedding']

# 2. k-NN search against OpenSearch (pseudocode - opensearch-py client)
search_body = {
    "size": 5,
    "query": {"knn": {"embedding_vector": {"vector": query_vector, "k": 5}}}
}
# results = os_client.search(index="docs-index", body=search_body)

# 3. Generate answer with retrieved context using Claude via Bedrock
prompt = f"Context: {retrieved_chunks}\n\nQuestion: What is our refund policy?\n\nAnswer based only on the context:"
resp = bedrock.invoke_model(
    modelId='anthropic.claude-sonnet-4-6-v1:0',
    body=json.dumps({
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 500,
        "messages": [{"role": "user", "content": prompt}]
    })
)
print(json.loads(resp['body'].read()))
```

```hcl
resource "aws_opensearchserverless_collection" "vector_store" {
  name = "docs-vector-collection"
  type = "VECTORSEARCH"
}
```

## Common Pitfalls
- Deploying an OpenSearch domain with a public endpoint and open access policy — a very common misconfiguration exposing log/search data
- Not requesting model access in Bedrock before trying to invoke it (fails silently with an access-denied-looking error)
- Skipping Bedrock Guardrails in a fintech-adjacent app that handles user-facing generated content
- Rolling your own chunking/embedding pipeline when Bedrock Knowledge Bases would cover 80% of it managed — worth evaluating before building fully custom like your current DocuMind/Hermes stack

## Interview/Cert Notes
- This is a strong area to connect your existing GenAI/RAG project experience (DocuMind, Hermes) to AWS-native equivalents — interviewers like hearing "I built it from scratch to understand the pieces, and here's the managed AWS equivalent and its tradeoffs"
- Bedrock Guardrails + fine-grained OpenSearch access control ties directly into your AppSec angle on GenAI systems (prompt injection, data exposure)
