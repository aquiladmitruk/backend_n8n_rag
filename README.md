# Backend N8N RAG

Sistema de busca híbrida (vetorial + lexical) usando n8n, OpenAI e PostgreSQL para consulta em base de conhecimento.

## 📋 Descrição

Este projeto implementa um agente de IA que realiza buscas híbridas em uma base de conhecimento, combinando:
- **Busca Vetorial**: Usando embeddings da OpenAI (text-embedding-3-small)
- **Busca Lexical**: Usando PostgreSQL Full-Text Search
- **Agente IA**: GPT-4.1-mini para processamento de linguagem natural

## 🏗️ Arquitetura

### Workflow Principal (`backend_db.json`)
- Recebe requisições via webhook
- Processa perguntas do usuário através de um agente IA
- Mantém histórico de conversação com memória de sessão
- Retorna respostas contextualizadas

### Subworkflow (`banco_informacoes.json`)
- Gera embeddings das consultas
- Executa busca híbrida no PostgreSQL
- Combina scores vetoriais (70%) e lexicais (30%)
- Retorna os 10 resultados mais relevantes

## 📚 Documentos Suportados

O sistema possui conhecimento sobre:
1. Guia técnico integração API Sicredi
2. Documentação integração Tray
3. Manual API Cobrança Sicredi
4. Manual boleto PIX Sicoob
5. Configuração banco Inter Evol7
6. Imagem Tray
7. Manual boleto híbrido Sicredi
8. Evol ERP

## 🚀 Configuração

### Pré-requisitos

- n8n instalado e configurado
- PostgreSQL com extensão pgvector
- Conta OpenAI com acesso à API
- Node.js (para n8n)

### Instalação

1. Clone o repositório:
```bash
git clone <seu-repositorio>
cd backend_n8n_rag
```

2. Configure as variáveis de ambiente:
```bash
cp .env.example .env
```

3. Edite o arquivo `.env` com suas credenciais:
   - `OPENAI_API_KEY`: Sua chave da API OpenAI
   - Configurações do PostgreSQL
   - URL do webhook n8n

4. Importe os workflows no n8n:
   - Importe `backend_db.json` como workflow principal
   - Importe `subworkflow/banco_informacoes.json` como subworkflow

5. Configure as credenciais no n8n:
   - **OpenAI API**: Adicione sua chave da OpenAI
   - **PostgreSQL**: Configure a conexão com o banco de dados

### Estrutura do Banco de Dados

O PostgreSQL deve ter a tabela `base_conhecimento` com a seguinte estrutura:

```sql
CREATE TABLE evol7_core_desenvolvimento.base_conhecimento (
    id SERIAL PRIMARY KEY,
    text TEXT,
    nome_documento VARCHAR(255),
    pagina_documento INTEGER,
    chunk_index INTEGER,
    metadados JSONB,
    fonte TEXT,
    embedding VECTOR(1536),
    ativo BOOLEAN DEFAULT true
);

-- Índices para otimização
CREATE INDEX idx_embedding ON base_conhecimento USING ivfflat (embedding vector_cosine_ops);
CREATE INDEX idx_text_search ON base_conhecimento USING gin(to_tsvector('portuguese', text));
CREATE INDEX idx_nome_documento ON base_conhecimento(nome_documento);
```

## 🔧 Uso

### Endpoint da API

**POST** `/response/agente`

**Body:**
```json
{
  "message": "Como configurar boleto no Sicredi?",
  "session_id": "user-123"
}
```

**Resposta:**
```json
{
  "output": "Para configurar boleto no Sicredi, siga os passos...",
  "sessionId": "user-123"
}
```

### Exemplo de Requisição

```bash
curl -X POST https://seu-n8n-instance.com/webhook/response/agente \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Como integrar com a API do Sicredi?",
    "session_id": "sessao-001"
  }'
```

## 🔒 Segurança

- **Nunca commite** arquivos `.env` ou credenciais
- As chaves de API devem ser configuradas como variáveis de ambiente
- Use o arquivo `.env.example` como referência
- Configure credenciais diretamente no n8n

## 🛠️ Tecnologias

- **n8n**: Automação de workflows
- **OpenAI**: GPT-4.1-mini e text-embedding-3-small
- **PostgreSQL**: Banco de dados com pgvector
- **LangChain**: Framework para agentes IA

## 📝 Notas Importantes

- O agente mantém contexto de conversação usando `session_id`
- Busca híbrida combina similaridade semântica e correspondência de texto
- Sistema configurado para português brasileiro
- Limite de 10 resultados por consulta

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT.

## ✉️ Contato

Para dúvidas ou sugestões, abra uma issue no repositório.
