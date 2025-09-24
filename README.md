# agenteIA_whatsapp_zapi_OpenAi
Esse projeto é uma automação com n8n, Z-API, Whatsapp e OpenAI, toda explicação está incluída no README.

# 🤖 Agente de IA no WhatsApp com n8n + Z-API

Este projeto demonstra como criei uma automação que conecta **WhatsApp**, **Z-API** e **n8n**, permitindo a construção de um **agente inteligente de atendimento**.  

Com essa solução, é possível receber mensagens no WhatsApp, processá-las via fluxo do **n8n** (incluindo uso de IA, se desejado) e responder de forma automática.

---

## 🚀 Tecnologias Utilizadas
- [n8n](https://n8n.io/) — Automação de fluxos
- [Z-API](https://z-api.io/) — Integração com WhatsApp
- WhatsApp — Canal de comunicação
- IA (opcional) — Para processamento e resposta inteligente

---

## 📌 Como Funciona
1. O usuário envia uma mensagem para o WhatsApp.  
2. A **Z-API** recebe a mensagem e encaminha para o **n8n**.  
3. O **n8n** processa os dados e pode aplicar lógica personalizada ou IA.  
4. A resposta é enviada de volta ao usuário pelo WhatsApp.  

---

## 📂 Estrutura do Fluxo (JSON)
O fluxo do **n8n** pode ser importado diretamente no editor.  
⚠️ **Atenção:** todos os dados sensíveis (número, token, ID, IP, foto) foram substituídos por **placeholders**.  

```json
[
  {
    "headers": {
      "host": "{{SEU_HOST_N8N}}",
      "user-agent": "{{USER_AGENT}}",
      "content-length": "775",
      "accept-encoding": "gzip, br",
      "cdn-loop": "cloudflare; loops=1; subreqs=1",
      "cf-connecting-ip": "{{IP_PLACEHOLDER}}",
      "cf-ew-via": "15",
      "cf-ipcountry": "BR",
      "cf-ray": "{{RAY_ID}}",
      "cf-visitor": "{\"scheme\":\"https\"}",
      "cf-worker": "n8n.cloud",
      "content-type": "application/json",
      "origin": "https://api.z-api.io",
      "server": "Z-API",
      "x-forwarded-for": "{{IP_PLACEHOLDER}}, {{IP_PLACEHOLDER}}",
      "x-forwarded-host": "{{SEU_HOST_N8N}}",
      "x-forwarded-port": "443",
      "x-forwarded-proto": "https",
      "x-forwarded-server": "{{SERVER_PLACEHOLDER}}",
      "x-is-trusted": "yes",
      "x-real-ip": "{{IP_PLACEHOLDER}}",
      "z-api-token": "{{SEU_TOKEN_ZAPI}}"
    },
    "params": {},
    "query": {},
    "body": {
      "isStatusReply": false,
      "chatLid": "{{CHAT_LID}}",
      "connectedPhone": "{{NUMERO_WHATSAPP_CONECTADO}}",
      "waitingMessage": false,
      "isEdit": false,
      "isGroup": false,
      "isNewsletter": false,
      "instanceId": "{{INSTANCE_ID}}",
      "messageId": "{{MESSAGE_ID}}",
      "phone": "{{NUMERO_REMETENTE}}",
      "fromMe": false,
      "momment": 1758730448000,
      "status": "RECEIVED",
      "chatName": "{{NOME_CONTATO}}",
      "senderPhoto": null,
      "senderName": "{{NOME_REMETENTE}}",
      "photo": "{{URL_FOTO}}",
      "broadcast": false,
      "participantLid": null,
      "messageExpirationSeconds": 0,
      "forwarded": false,
      "type": "ReceivedCallback",
      "fromApi": false,
      "text": {
        "message": "Oi"
      }
    },
    "webhookUrl": "{{URL_WEBHOOK_N8N}}",
    "executionMode": "production"
  }
]
````
## ⚙️ Como Usar

1. Faça login no seu workspace do n8n.

2. Crie um novo workflow.

3. Clique em Import from File e cole o JSON acima.

4. Substitua os placeholders pelos seus dados reais:

- {{SEU_TOKEN_ZAPI}}

- {{NUMERO_WHATSAPP_CONECTADO}}

- {{SUA_CREDENCIAL_OPENAI}}

- {{URL_WEBHOOK_N8N}}

## 📸 Demonstração
<img width="1085" height="379" alt="agente_IA_whats_1" src="https://github.com/user-attachments/assets/6f0a76bd-8ebe-4eab-bcdb-58e1e9590289" />

## 🎯 Aplicações

- Atendimento automatizado com IA

- Respostas inteligentes e contextualizadas via OpenAI

- Suporte 24/7

- Pré-qualificação de leads para vendas

## 📌 Observação

Este repositório é educacional e todos os dados sensíveis foram removidos.
Substitua os placeholders pelos seus valores reais antes de executar em produção.
