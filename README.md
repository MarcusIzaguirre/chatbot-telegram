# Bot de Clima no Telegram com n8n

Chatbot em n8n que recebe o nome de uma cidade brasileira via Telegram, consulta a API OpenWeather e responde com a temperatura atual de forma curta e amigável.

## Funcionalidades

- Recebe mensagens pelo **Telegram Trigger**
- Valida o formato da entrada
- Normaliza o texto antes da consulta
- Consulta a **OpenWeather** via HTTP Request
- Envia resposta formatada no Telegram
- Trata dois tipos de erro:
  - formato inválido
  - cidade não encontrada

## Exemplo de uso

Envie uma mensagem no bot com um formato como:

```text
São Paulo,SP
```

Resposta esperada:

```text
🌤️ A temperatura em São Paulo é de 29°C.
```

Para erro de formato:

```text
❌ Formato inválido. Use Cidade,UF (ex.: São Paulo,SP).
```

Para cidade inexistente:

```text
❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).
```

## Arquivos do projeto

- `workflow-chatbot-telegram.json` — workflow exportado do n8n
- `README.md` — documentação do projeto

## Requisitos

- Conta no Telegram
- Bot criado via **BotFather**
- Conta na OpenWeather
- n8n rodando via Docker Compose ou outro ambiente com acesso à internet
- URL pública para o webhook do Telegram (neste projeto, via ngrok)

## Variáveis e credenciais

### OpenWeather

O workflow usa a variável de ambiente:

```text
OPENWEATHER_API_KEY
```

Essa chave é usada no node HTTP Request para consultar a API da OpenWeather.

### Telegram

1. No Telegram, procure por **@BotFather**.
2. Envie o comando `/newbot` para criar um novo bot.
3. Escolha um nome para o bot e depois um **username** que termine em `bot`.
4. O formato do username precisa seguir a regra do Telegram e terminar com `bot`.
5. Neste projeto, o bot criado foi **marcusvri_weather_bot**.
6. Copie o token do bot.
7. No n8n, crie uma credencial do tipo **Telegram API**.
8. Cole o token no campo de acesso.
9. Selecione essa credencial no node **Telegram Trigger** e nos nodes **Telegram Send Message**.

### OpenWeather

1. Crie uma conta na OpenWeather.
2. Gere sua API Key.
3. Configure a variável de ambiente `OPENWEATHER_API_KEY` no ambiente onde o n8n está rodando.
4. O node **HTTP Request** já usa essa variável automaticamente.

## Como subir o ambiente com Docker Compose

Este projeto foi preparado para rodar com Docker Desktop usando `docker-compose.yml`.

1. Abra um terminal na pasta do projeto.
2. Suba os containers com:

```bash
docker compose up -d
```

3. Para parar tudo:

```bash
docker compose down
```

4. Verifique no Docker Desktop se os containers estão ativos:
   - `n8n-editor-ftr`
   - `n8n-worker-1`
   - `postgres-1`
   - `redis-1`
   - `ngrok`

## Como configurar o ngrok

O webhook público usado neste projeto é:

```text
https://psychoprophylactic-disputatiously-mao.ngrok-free.dev/
```

As variáveis do n8n devem apontar para essa URL pública, especialmente:

- `WEBHOOK_URL`
- `N8N_EDITOR_BASE_URL`

Essas configurações garantem que o Telegram consiga chamar corretamente o webhook do n8n mesmo rodando localmente.

## Como executar

1. Suba o ambiente com `docker compose up -d`.
2. Abra o n8n pela URL pública do ngrok ou pela interface que você estiver usando.
3. Ative o workflow no n8n.
4. Envie uma cidade no Telegram no formato esperado, por exemplo:
   - `São Paulo,SP`
   - `Santos,SP`
   - `Curitiba,PR`
5. Confira a resposta enviada pelo bot.

## Testes realizados

- `São Paulo,SP` → temperatura retornada com sucesso
- `Santos,SP` → temperatura retornada com sucesso
- `São Paulo` → formato inválido
- `Chinforinpola,SP` → cidade não encontrada

## Observações

- Nenhuma credencial real deve ser enviada no JSON ou no README.
- O repositório deve ser público para a avaliação.
- Se estiver usando n8n local, o `WEBHOOK_URL` deve apontar para a URL pública do túnel (por exemplo, ngrok).

