# WeChat API (ponte WeChat ↔ n8n)

Serviço pequeno em Node que liga uma conta do WeChat a um fluxo do n8n. Mensagens que chegam no WeChat viram um POST para o webhook do n8n, e o n8n responde chamando a rota `/send`. Assim o fluxo recebe e responde mensagens sem ninguém copiar e colar.

## Veja funcionando

Ilustração do fluxo com dados fictícios: o serviço sobe, mostra o QR code para entrar na conta, recebe uma mensagem, manda o JSON para o n8n e envia a resposta que o n8n devolveu. Os textos do log são os mesmos que o código imprime.

![Fluxo da ponte: login, mensagem recebida, webhook do n8n e resposta](docs/images/gifs/fluxo.gif)

## Como funciona

- Usa o [Wechaty](https://wechaty.js.org) com o puppet `wechaty-puppet-wechat4u`, que entra como um WeChat Desktop.
- **WeChat → n8n:** cada mensagem de texto recebida (menos as suas) é enviada para `N8N_WEBHOOK_URL` com `contact_name`, `contact_id`, `text` e `is_room`.
- **n8n → WeChat:** `POST /send` com `{ "contact_id": "...", "message": "..." }` manda a mensagem para o contato. Use o `contact_id` que veio no webhook.
- **Status:** `GET /status` devolve `{ "logged_in": true | false }`.

## Rodar

```bash
cd wechat-api
npm install
N8N_WEBHOOK_URL=https://seu-n8n/webhook/wechat npm start
```

Na primeira vez, escaneie o QR code que aparece no log com o app do WeChat. A porta padrão é 3000 (variável `PORT`). Há um `Dockerfile` na pasta para subir o serviço em um container, por exemplo no EasyPanel.

## Cuidados

- A rota `/send` não tem autenticação. Deixe o serviço numa rede privada ou atrás de um proxy com senha.
- Contas novas ou automações muito ativas podem ser bloqueadas pelo WeChat.
