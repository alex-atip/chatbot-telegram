# Chatbot de Clima no Telegram com N8N

Bot para consultar a temperatura atual de qualquer cidade via Telegram, usando N8N e a API do OpenWeather.

## Como funciona

O usuário envia o nome de uma cidade para o bot no Telegram e recebe a temperatura atual. Em caso de cidade inválida, recebe uma mensagem de erro.

**Exemplo:**
- Entrada: `São Paulo,SP,BR`
- Resposta: `🌤️ A temperatura em São Paulo é de 21°C.`

## Requisitos

- N8N (via Docker)
- Conta no Telegram com um bot criado via @BotFather
- Chave de API do OpenWeather

## Variáveis necessárias

| Variável | Descrição |
|----------|-----------|
| `TELEGRAM_BOT_TOKEN` | Token gerado pelo @BotFather |
| `OPENWEATHER_API_KEY` | Chave de API do OpenWeather |

## Como importar o workflow no N8N

1. Suba o N8N com Docker:
```bash
docker run -d --name n8n -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  -e WEBHOOK_URL=https://sua-url-publica.ngrok-free.app \
  n8nio/n8n
```

2. Acesse `http://localhost:5678` e faça login
3. Clique em **"Add workflow"** → **"Import from file"**
4. Selecione o arquivo `workflow-chatbot-telegram.json`

## Como inserir as credenciais

### Telegram
1. No workflow, clique no nó **Telegram Trigger**
2. Em **Credential**, clique em **Create new**
3. Cole o `TELEGRAM_BOT_TOKEN` no campo **Access Token**
4. Clique em **Save**

### OpenWeather
1. Clique no nó **HTTP Request**
2. No parâmetro `appid`, cole sua `OPENWEATHER_API_KEY`

## Como executar

1. Com o workflow importado e credenciais configuradas, clique em **Publish**
2. Abra o Telegram e encontre seu bot pelo username
3. Envie o nome de uma cidade:
   - `São Paulo,SP,BR`
   - `Curitiba,PR`
   - `Rio de Janeiro,RJ,BR`
4. O bot responderá com a temperatura atual

## Expondo o N8N publicamente (ngrok)

Para o webhook do Telegram funcionar localmente, use o ngrok:
```bash
brew install ngrok
ngrok config add-authtoken SEU_TOKEN_NGROK
ngrok http 5678
```

Use a URL gerada no parâmetro `WEBHOOK_URL` ao subir o container.

## Testando erros

Envie uma cidade inexistente para testar o tratamento de erro:
- Entrada: `Grifinoria,XX,BR`
- Resposta: `❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).`