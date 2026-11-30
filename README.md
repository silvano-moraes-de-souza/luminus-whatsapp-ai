<p align="center">
  <img src="docs/banner-animated.svg" alt="Luminus: uma conversa no WhatsApp e o pool de modelos Gemini caindo para o próximo modelo" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776ab?logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/Flask-webhook-000000?logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Celery-Redis%20queue-37814a?logo=celery&logoColor=white" alt="Celery">
  <img src="https://img.shields.io/badge/Gemini-model%20pool-8e75b2?logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/PostgreSQL-conversation%20history-4169e1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-6%20services-2496ed?logo=docker&logoColor=white" alt="Docker">
</p>

> Um assistente pessoal que vive no WhatsApp. Ele responde só os contatos que você permite, alterna entre um modo de assistente executivo e um modo de atendimento ao cliente por comando, lembra cada conversa no Postgres e continua funcionando quando um modelo ou uma chave de API estoura a cota.

Esta é a versão Python do assistente. Uma versão no-code mais leve da mesma ideia, construída com n8n, está em [n8n-whatsapp-waha](https://github.com/silvano-moraes-de-souza/n8n-whatsapp-waha).

## Como uma mensagem flui

```mermaid
sequenceDiagram
    participant U as WhatsApp contact
    participant E as Evolution API
    participant F as Flask webhook
    participant Q as Celery (Redis)
    participant R as Router
    participant G as Gemini pool
    participant D as Postgres

    U->>E: message
    E->>F: POST /webhook (Bearer secret)
    F->>F: check secret, sanitize input
    F->>Q: enqueue task, return 200 at once
    Q->>R: process_whatsapp_message
    R->>D: load history and mode (secretary / support)
    R->>R: allow-list, commands (/sac, /secretary, /mobile)
    R->>G: prompt + persona + history
    G-->>R: reply (tries next model or key on failure)
    R->>D: store reply
    Q->>E: send text
    E->>U: reply
```

## O que ele faz

| | |
|---|---|
| Canal | WhatsApp através da [Evolution API](https://github.com/EvolutionAPI/evolution-api), com seu próprio Postgres e Redis |
| Ingestão | Webhook Flask autenticado com Bearer secret; a entrada é sanitizada e truncada antes de usar |
| Processamento assíncrono | O webhook só enfileira. Um worker Celery (broker Redis, até 3 retries) faz a parte lenta, então a Evolution API nunca espera o modelo |
| Modelos | Um pool de 11 modelos Gemini tentados em ordem, entre uma chave primária e uma de fallback. `/mobile` desvia para um modelo local servido pelo LM Studio |
| Modos | `/secretary` (assistente executivo) e `/sac` (atendimento ao cliente), guardados por conversa |
| Memória | Histórico de conversa e modo atual por contato no Postgres |
| Controle de acesso | Só números ou nomes em `ALLOWED_CONTACTS` recebem resposta; todo o resto é ignorado silenciosamente |
| Respostas | Mantidas em uma linha curta, como uma mensagem de chat deve ser |

Cerca de 1.160 linhas de Python, mais a stack Compose.

## Como rodar

```bash
cp .env.example .env     # Evolution API, chaves Gemini, segredo do webhook, senhas do banco, OWNER_NUMBER
docker compose up -d     # Evolution API + Postgres + Redis, app Luminus + worker + Postgres + Redis
```

Depois crie a instância do WhatsApp na Evolution API (`scripts/create_instance.json` é um payload de exemplo), escaneie o QR code e aponte o webhook da instância para `http://luminus_app:3000/webhook` com o mesmo segredo de `WEBHOOK_SECRET`.

Testes:

```bash
pip install -r requirements.txt pytest
PYTHONPATH=. pytest tests/test_memory.py tests/test_router.py
```

## Decisões de engenharia

| Decisão | Motivo |
|---|---|
| Fila entre webhook e modelo | Chamadas de LLM levam segundos. Responder o webhook na hora evita timeouts da Evolution API e entregas duplicadas, e o Celery refaz os jobs que falharam. |
| Pool de modelos com rotação de chaves | Planos gratuitos batem rate limit várias vezes ao dia. Percorrer uma lista de modelos e duas chaves transforma uma queda em outro modelo respondendo. |
| Roteamento determinístico por comando | Trocar de modo com `/sac` ou `/secretary` é previsível e não custa nada, ao contrário de pedir a um modelo para classificar intenção em cada mensagem. |
| Allow-list por padrão | Um número pessoal recebe spam e mensagens de grupo. Responder só contatos conhecidos mantém baixo o custo de modelo e o risco. |
| Segredos só no `.env` | Chaves de API, segredo do webhook, senhas do banco e o número do dono são variáveis de ambiente; nada sensível fica no código. |

## Limitações

- 2 dos 7 testes de unidade em `tests/test_router.py` estão desatualizados: esperam um nó Groq que o roteador não tem mais.
- Mensagens de áudio são identificadas mas não transcritas.
- A Evolution API usa a tag de imagem `latest`; fixe uma versão para qualquer coisa além de uso pessoal.

## Autor

**Silvano Moraes de Souza**, Engenheiro de Software · Python, APIs, automação e dados em produção
[LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/) · [GitHub](https://github.com/silvano-moraes-de-souza)
