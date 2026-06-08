# Telegram Notify Bot

Assistente pessoal modular de notificações via Telegram, desenvolvido em Go.

## 1. Objetivo do projeto

O **Telegram Notify Bot** é um projeto backend para uso pessoal e portfólio.

A ideia é criar um bot no Telegram que fique rodando em um servidor e envie notificações úteis com base em eventos do dia a dia, como:

- lembretes;
- e-mails importantes;
- status de serviços;
- eventos do GitHub;
- compromissos;
- resumos diários;
- alertas personalizados.

O objetivo não é criar apenas um chatbot simples, mas sim um sistema backend modular, onde novas integrações possam ser adicionadas como plugins.

---

## 2. Descrição curta para o GitHub

```text
Personal notification assistant via Telegram, built with Go, PostgreSQL and modular plugins.
```

Descrição em português:

```text
Assistente pessoal modular de notificações via Telegram, desenvolvido em Go, PostgreSQL e arquitetura baseada em plugins.
```

---

## 3. Stack escolhida

### Stack inicial

```text
Go
Gin
PostgreSQL
GORM
Telegram Bot API
robfig/cron
Docker Compose
```

### Stack futura mais profissional

```text
Go
Gin
PostgreSQL
sqlc
golang-migrate
Redis
Asynq
OAuth Google
Docker Compose
```

---

## 4. Por que usar Go?

Go combina bem com:

- serviços que ficam rodando no servidor;
- bots;
- APIs;
- workers;
- tarefas agendadas;
- integração com APIs externas;
- deploy com Docker;
- aplicações leves e performáticas.

Além disso, usar Go no portfólio ajuda a mostrar variedade além de Python.

---

## 5. Papel de cada tecnologia

### Go

Linguagem principal do backend.

Responsável por:

- processar comandos do Telegram;
- executar regras de notificação;
- consultar plugins;
- salvar dados no banco;
- rodar tarefas agendadas;
- enviar mensagens.

### Gin

Framework web para criar rotas HTTP.

Será usado para:

- endpoint de health check;
- webhooks futuros;
- rotas internas;
- API de administração, caso exista no futuro.

Exemplos de rotas:

```text
GET  /health
GET  /plugins
GET  /events
POST /webhooks/telegram
POST /webhooks/gmail
```

### PostgreSQL

Banco de dados principal.

Será usado para salvar:

- usuários autorizados;
- plugins ativos;
- eventos recebidos;
- notificações enviadas;
- lembretes;
- regras;
- configurações;
- resumos diários.

### GORM

ORM para Go.

Na primeira versão, pode ser usado para facilitar a integração com o banco.

Vantagens:

- mais fácil para começar;
- reduz SQL manual;
- ajuda a criar CRUD rapidamente;
- bom para MVP.

### sqlc

Alternativa futura ao GORM.

Com sqlc, você escreve SQL manualmente e ele gera código Go tipado.

Vantagens:

- mais controle sobre SQL;
- código mais explícito;
- melhor para projetos backend mais profissionais;
- ótimo para portfólio.

### go-telegram-bot-api

Biblioteca para usar a Telegram Bot API em Go.

Será usada para:

- receber comandos;
- enviar mensagens;
- enviar notificações;
- responder interações;
- identificar o usuário pelo Telegram ID.

### robfig/cron

Biblioteca de agendamento.

Será usada para:

- verificar lembretes pendentes;
- gerar resumo diário;
- checar status de serviços;
- executar plugins periodicamente.

### Docker Compose

Será usado para rodar o projeto de forma padronizada.

Serviços iniciais:

```text
app
postgres
```

Serviços futuros:

```text
redis
worker
```

---

## 6. Funcionalidades principais

### 6.1 Funcionalidades do MVP

A primeira versão deve focar no básico funcional:

- bot Telegram online;
- autorização por Telegram ID;
- comando `/start`;
- comando `/help`;
- comando `/status`;
- sistema de lembretes;
- envio de notificações agendadas;
- banco PostgreSQL;
- estrutura inicial de plugins;
- health check da API;
- Docker Compose.

### 6.2 Funcionalidades da versão 2

Após o MVP:

- plugin de monitoramento de sites/APIs;
- resumo diário;
- registro de eventos;
- histórico de notificações;
- configuração de horário silencioso;
- comandos para listar lembretes;
- comandos para cancelar lembretes.

### 6.3 Funcionalidades da versão 3

Após a base estar estável:

- plugin Gmail;
- autenticação OAuth Google;
- classificação de e-mails por regras;
- notificação de e-mails importantes;
- resumo de e-mails do dia.

### 6.4 Funcionalidades futuras

- classificação com IA;
- plugin GitHub;
- plugin Google Calendar;
- plugin de vagas;
- Redis;
- Asynq;
- painel web;
- múltiplos usuários;
- regras personalizadas pelo Telegram.

---

## 7. Comandos planejados do bot

### Comandos básicos

```text
/start
/help
/status
/plugins
```

### Lembretes

```text
/lembrar estudar Go amanhã às 19h
/lembretes
/cancelar_lembrete 3
```

### Resumos

```text
/resumo_hoje
/resumo_email
```

### Sistema

```text
/pausar
/ativar
/config
```

### Futuro

```text
/conectar_gmail
/emails_importantes
/regras
/add_regra
```

---

## 8. Exemplos de mensagens do bot

### Start

```text
👋 Olá, Vitor!

Eu sou seu assistente pessoal de notificações.

Comandos disponíveis:
/status - Ver status do sistema
/lembrar - Criar um lembrete
/lembretes - Listar lembretes
/help - Ver ajuda
```

### Status

```text
✅ Telegram Notify Bot está ativo

Plugins:
- Lembretes: ativo
- Monitor de servidor: ativo
- Gmail: desativado
- GitHub: desativado

Resumo diário: 20:00
Modo silencioso: 23:00 até 08:00
```

### Lembrete

```text
⏰ Lembrete

Estudar Go hoje às 19h.
```

### Alerta de servidor

```text
🚨 Serviço fora do ar

Serviço: API Store
URL: https://api.exemplo.com/health
Status: 500

Ação sugerida:
Verificar logs e container.
```

### E-mail importante

```text
📩 E-mail importante recebido

De: recrutamento@empresa.com
Assunto: Processo seletivo Backend Jr

Resumo:
A empresa respondeu sua candidatura e pediu disponibilidade para entrevista.

Ação sugerida:
Responder ainda hoje.
```

---

## 9. Arquitetura geral

```text
Telegram
   ↓
Bot Handler
   ↓
Command Service
   ↓
Core Services
   ↓
Database
   ↓
Scheduler / Plugins
   ↓
Notification Service
   ↓
Telegram
```

Outra visão:

```text
[Telegram Bot]
      ↓
[Command Handlers]
      ↓
[Services]
      ↓
[Repositories]
      ↓
[PostgreSQL]

[Scheduler]
      ↓
[Plugins]
      ↓
[Event Manager]
      ↓
[Decision Engine]
      ↓
[Notification Service]
      ↓
[Telegram]
```

---

## 10. Estrutura de pastas sugerida

```text
telegram-notify-bot/
  cmd/
    api/
      main.go

  internal/
    bot/
      bot.go
      commands.go
      handlers.go
      messages.go

    config/
      config.go

    database/
      database.go

    models/
      user.go
      reminder.go
      event.go
      notification.go
      plugin.go
      rule.go

    repositories/
      user_repository.go
      reminder_repository.go
      event_repository.go
      notification_repository.go

    services/
      reminder_service.go
      notification_service.go
      event_service.go
      decision_service.go

    scheduler/
      scheduler.go

    plugins/
      base.go

      reminders/
        plugin.go

      servermonitor/
        plugin.go

      gmail/
        plugin.go
        service.go

      github/
        plugin.go

    utils/
      time.go
      errors.go

  migrations/
    001_create_users.sql
    002_create_reminders.sql
    003_create_events.sql
    004_create_notifications.sql

  docs/
    architecture.md
    roadmap.md

  .env.example
  .gitignore
  docker-compose.yml
  Dockerfile
  go.mod
  go.sum
  README.md
```

---

## 11. Variáveis de ambiente

Arquivo `.env.example`:

```env
APP_ENV=development
APP_PORT=8080

TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_ALLOWED_USER_ID=123456789

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=postgres
DATABASE_NAME=telegram_notify_bot
DATABASE_SSL_MODE=disable

DAILY_SUMMARY_TIME=20:00
QUIET_HOURS_START=23:00
QUIET_HOURS_END=08:00
```

---

## 12. Modelos iniciais

### 12.1 User

Representa um usuário autorizado.

Campos:

```text
id
telegram_user_id
name
is_active
created_at
updated_at
```

### 12.2 Reminder

Representa um lembrete.

Campos:

```text
id
user_id
message
scheduled_at
status
sent_at
created_at
updated_at
```

Status possíveis:

```text
pending
sent
cancelled
failed
```

### 12.3 Event

Representa um evento gerado por algum plugin.

Campos:

```text
id
user_id
source
event_type
external_id
title
content_preview
priority
category
metadata_json
received_at
created_at
```

### 12.4 Notification

Representa uma notificação enviada.

Campos:

```text
id
user_id
event_id
channel
message
status
sent_at
created_at
```

### 12.5 Plugin

Representa um plugin disponível.

Campos:

```text
id
name
display_name
is_enabled
created_at
updated_at
```

---

## 13. Sistema de plugins

A ideia é que cada integração seja um plugin independente.

Exemplo de plugins:

```text
reminders
server_monitor
gmail
github
calendar
jobs
```

Cada plugin deve ter responsabilidades claras.

Contrato inicial de plugin:

```go
type Plugin interface {
    Name() string
    IsEnabled() bool
    Run() error
}
```

Contrato futuro:

```go
type Plugin interface {
    Name() string
    DisplayName() string
    IsEnabled() bool
    CollectEvents() ([]Event, error)
    ProcessEvent(event Event) error
}
```

---

## 14. Fluxo de lembrete

```text
Usuário envia:
/lembrar estudar Go amanhã às 19h

Bot recebe comando
        ↓
Valida usuário
        ↓
Extrai texto e data
        ↓
Salva lembrete no banco
        ↓
Scheduler verifica lembretes pendentes
        ↓
Quando chegar o horário, envia Telegram
        ↓
Marca lembrete como enviado
```

---

## 15. Fluxo de monitoramento de servidor

```text
Scheduler roda a cada 1 minuto
        ↓
Plugin Server Monitor verifica URLs configuradas
        ↓
Se algum serviço falhar, cria evento
        ↓
Decision Service classifica prioridade
        ↓
Notification Service envia alerta
        ↓
Evento fica salvo no banco
```

---

## 16. Fluxo futuro do Gmail

```text
Plugin Gmail verifica novos e-mails
        ↓
Busca remetente, assunto e trecho
        ↓
Cria evento do tipo new_email
        ↓
Decision Service analisa palavras-chave
        ↓
Se for importante, envia Telegram
        ↓
Se não for, guarda para resumo diário
```

Palavras-chave iniciais para alta prioridade:

```text
vaga
entrevista
processo seletivo
urgente
prazo
proposta
boleto
pagamento
documento
certificado
```

Palavras-chave para baixa prioridade:

```text
promoção
oferta
newsletter
cupom
desconto
black friday
```

---

## 17. Decision Service

O Decision Service decide o que fazer com cada evento.

Entrada:

```json
{
  "source": "gmail",
  "event_type": "new_email",
  "title": "Processo seletivo Backend Jr",
  "content_preview": "Olá, Vitor..."
}
```

Saída:

```json
{
  "category": "job_opportunity",
  "priority": "high",
  "should_notify": true,
  "should_include_daily_summary": true,
  "suggested_action": "Responder informando disponibilidade."
}
```

Primeira versão pode ser baseada em regras simples.

Futuro:

- IA para resumo;
- score de importância;
- histórico do usuário;
- regras configuráveis.

---

## 18. Prioridades dos eventos

Prioridades possíveis:

```text
low
medium
high
critical
```

### low

Não notifica imediatamente.

Exemplos:

- newsletter;
- promoção;
- evento informativo.

### medium

Pode entrar no resumo diário.

Exemplos:

- aviso comum;
- e-mail sem urgência;
- lembrete distante.

### high

Notifica imediatamente, exceto em modo silencioso.

Exemplos:

- vaga;
- entrevista;
- prazo;
- compromisso próximo.

### critical

Notifica imediatamente mesmo em modo silencioso.

Exemplos:

- API fora do ar;
- falha grave;
- alerta de segurança;
- algo urgente.

---

## 19. Modo silencioso

O modo silencioso evita excesso de notificações.

Configuração inicial:

```text
Início: 23:00
Fim: 08:00
```

Regras:

```text
low: não notificar
medium: guardar para resumo
high: guardar ou notificar dependendo da configuração
critical: notificar sempre
```

---

## 20. Resumo diário

O resumo diário deve agrupar eventos úteis do dia.

Exemplo:

```text
🧾 Resumo do dia

E-mails importantes: 2
Lembretes concluídos: 3
Alertas de servidor: 0
Eventos pendentes: 1

Principais ações:
1. Responder empresa X sobre entrevista.
2. Revisar vaga Backend Jr.
3. Estudar Go às 19h.
```

Primeira versão:

- contar lembretes;
- contar eventos;
- listar notificações enviadas;
- listar pendências.

---

## 21. Roadmap de desenvolvimento

### Fase 0 — Preparação

Objetivo: preparar ambiente.

Tarefas:

- instalar Go;
- instalar Docker;
- criar repositório `telegram-notify-bot`;
- criar bot no BotFather;
- obter token do Telegram;
- criar `.env.example`;
- iniciar projeto com `go mod init`;
- criar README inicial.

Checklist:

```text
[ ] Go instalado
[ ] Docker instalado
[ ] Repositório criado
[ ] Bot criado no BotFather
[ ] Token salvo no .env
[ ] Projeto iniciado com go.mod
```

### Fase 1 — Bot básico

Objetivo: fazer o bot responder.

Tarefas:

- configurar go-telegram-bot-api;
- carregar variáveis de ambiente;
- validar usuário autorizado;
- criar comando `/start`;
- criar comando `/help`;
- criar comando `/status`;
- criar logs básicos.

Checklist:

```text
[ ] Bot conecta no Telegram
[ ] /start funciona
[ ] /help funciona
[ ] /status funciona
[ ] Usuário não autorizado é bloqueado
```

### Fase 2 — API com Gin

Objetivo: criar API mínima.

Tarefas:

- instalar Gin;
- criar rota `GET /health`;
- criar rota `GET /plugins`;
- subir servidor HTTP;
- organizar `cmd/api/main.go`;
- separar configuração em `internal/config`.

Checklist:

```text
[ ] Gin configurado
[ ] /health retorna ok
[ ] /plugins retorna lista básica
[ ] App roda sem depender só do bot
```

### Fase 3 — Banco PostgreSQL

Objetivo: conectar o projeto ao banco.

Tarefas:

- criar `docker-compose.yml` com PostgreSQL;
- configurar conexão;
- criar models iniciais;
- configurar GORM;
- criar tabela de usuários;
- criar tabela de lembretes;
- testar insert e select.

Checklist:

```text
[ ] PostgreSQL sobe via Docker
[ ] App conecta no banco
[ ] Models criados
[ ] Migração inicial funcionando
[ ] Dados são salvos
```

### Fase 4 — Lembretes

Objetivo: criar primeira funcionalidade útil.

Tarefas:

- implementar comando `/lembrar`;
- salvar lembrete no banco;
- implementar comando `/lembretes`;
- implementar comando `/cancelar_lembrete`;
- criar scheduler para verificar lembretes pendentes;
- enviar notificação no horário.

Checklist:

```text
[ ] Criar lembrete
[ ] Listar lembretes
[ ] Cancelar lembrete
[ ] Scheduler verifica pendentes
[ ] Bot envia lembrete
[ ] Lembrete muda para sent
```

### Fase 5 — Sistema de eventos

Objetivo: criar base para plugins.

Tarefas:

- criar model `Event`;
- criar service de eventos;
- criar repository de eventos;
- criar categorias e prioridades;
- criar Decision Service inicial;
- registrar eventos no banco.

Checklist:

```text
[ ] Model Event criado
[ ] Eventos são salvos
[ ] Prioridade é calculada
[ ] Categoria é calculada
[ ] Eventos podem gerar notificações
```

### Fase 6 — Plugin Server Monitor

Objetivo: criar primeiro plugin automático.

Tarefas:

- criar plugin `servermonitor`;
- configurar lista de URLs;
- verificar status HTTP;
- criar evento quando falhar;
- evitar notificação repetida;
- enviar alerta crítico.

Checklist:

```text
[ ] Plugin verifica URL
[ ] Falha gera evento
[ ] Falha envia Telegram
[ ] Repetições são controladas
```

### Fase 7 — Resumo diário

Objetivo: enviar fechamento do dia.

Tarefas:

- criar job diário às 20:00;
- buscar eventos do dia;
- buscar notificações do dia;
- montar mensagem resumida;
- enviar no Telegram.

Checklist:

```text
[ ] Job diário configurado
[ ] Eventos do dia são buscados
[ ] Mensagem é montada
[ ] Resumo é enviado
```

### Fase 8 — Gmail

Objetivo: integrar e-mails.

Tarefas:

- estudar OAuth Google;
- criar credenciais no Google Cloud;
- implementar fluxo OAuth;
- salvar tokens criptografados;
- buscar e-mails recentes;
- detectar e-mails novos;
- classificar por regras;
- enviar notificações importantes.

Checklist:

```text
[ ] OAuth configurado
[ ] Conta Gmail conectada
[ ] E-mails recentes são lidos
[ ] E-mails importantes são detectados
[ ] Bot envia resumo do e-mail
```

### Fase 9 — Melhorias profissionais

Objetivo: deixar o projeto mais forte para portfólio.

Tarefas:

- adicionar testes;
- melhorar README;
- criar docs de arquitetura;
- adicionar logs estruturados;
- adicionar Dockerfile;
- adicionar Makefile;
- adicionar CI com GitHub Actions;
- adicionar screenshots;
- adicionar exemplos de uso.

Checklist:

```text
[ ] Testes básicos
[ ] README completo
[ ] Dockerfile
[ ] Makefile
[ ] GitHub Actions
[ ] Prints ou GIFs de uso
[ ] Documentação de arquitetura
```

---

## 22. Comandos iniciais do projeto

Criar pasta:

```bash
mkdir telegram-notify-bot
cd telegram-notify-bot
```

Iniciar módulo Go:

```bash
go mod init github.com/VitorPinhoAlcantara/telegram-notify-bot
```

Instalar Gin:

```bash
go get github.com/gin-gonic/gin
```

Instalar Telegram Bot API:

```bash
go get github.com/go-telegram-bot-api/telegram-bot-api/v5
```

Instalar GORM:

```bash
go get gorm.io/gorm
go get gorm.io/driver/postgres
```

Instalar cron:

```bash
go get github.com/robfig/cron/v3
```

Rodar projeto:

```bash
go run ./cmd/api
```

Compilar:

```bash
go build -o telegram-notify-bot ./cmd/api
```

---

## 23. Exemplo de docker-compose inicial

```yaml
services:
  postgres:
    image: postgres:16
    container_name: telegram_notify_postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: telegram_notify_bot
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Futuro com app:

```yaml
services:
  app:
    build: .
    container_name: telegram_notify_app
    env_file:
      - .env
    ports:
      - "8080:8080"
    depends_on:
      - postgres

  postgres:
    image: postgres:16
    container_name: telegram_notify_postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: telegram_notify_bot
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

## 24. Exemplo inicial de main.go

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.GET("/health", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"status": "ok",
		})
	})

	router.Run(":8080")
}
```

---

## 25. Exemplo de README inicial

```md
# Telegram Notify Bot

Assistente pessoal modular de notificações via Telegram, desenvolvido em Go.

## Funcionalidades planejadas

- Bot Telegram
- Lembretes
- Notificações agendadas
- Monitoramento de serviços
- Resumo diário
- Plugin Gmail
- Arquitetura baseada em plugins

## Stack

- Go
- Gin
- PostgreSQL
- GORM
- Telegram Bot API
- robfig/cron
- Docker Compose

## Como rodar

Em breve.
```

---

## 26. Regras de segurança

Cuidados importantes:

```text
Nunca commitar o .env.
Nunca expor o token do Telegram.
Validar o Telegram User ID.
Não aceitar comandos de usuários não autorizados.
Criptografar tokens OAuth no futuro.
Evitar salvar conteúdo sensível desnecessário.
Usar HTTPS em produção.
```

`.gitignore` inicial:

```gitignore
.env
*.exe
bin/
tmp/
.DS_Store
```

---

## 27. Critérios para considerar o MVP pronto

O MVP pode ser considerado pronto quando:

```text
[ ] Bot responde no Telegram
[ ] Apenas usuário autorizado consegue usar
[ ] /start funciona
[ ] /help funciona
[ ] /status funciona
[ ] Banco PostgreSQL está integrado
[ ] É possível criar lembretes
[ ] É possível listar lembretes
[ ] É possível cancelar lembretes
[ ] Lembretes são enviados automaticamente
[ ] Existe rota /health
[ ] Projeto roda com Docker Compose
[ ] README explica como rodar
```

---

## 28. Próximos passos imediatos

Ordem recomendada para começar:

```text
1. Criar repositório telegram-notify-bot
2. Criar bot no BotFather
3. Criar projeto Go com go mod init
4. Criar /health com Gin
5. Fazer bot responder /start
6. Bloquear usuários não autorizados
7. Adicionar PostgreSQL com Docker
8. Criar model de lembrete
9. Implementar /lembrar
10. Implementar scheduler
```

---

## 29. Ideia de evolução para portfólio

Quando o projeto estiver funcional, apresentar no portfólio como:

```text
Telegram Notify Bot é um assistente pessoal modular via Telegram, desenvolvido em Go, que monitora eventos, processa regras de prioridade e envia notificações inteligentes ao usuário. O projeto conta com arquitetura baseada em plugins, banco PostgreSQL, tarefas agendadas, integração com APIs externas e deploy com Docker.
```

Pontos técnicos para destacar:

```text
- Go no backend
- API com Gin
- PostgreSQL
- Arquitetura modular
- Bot Telegram
- Scheduler
- Processamento de eventos
- Sistema de notificações
- Docker
- Segurança por Telegram ID
```

---

## 30. Observação final

O mais importante é não tentar fazer tudo de uma vez.

A primeira meta deve ser:

```text
Bot online + lembretes funcionando + banco integrado.
```

Depois disso, fica mais fácil adicionar plugins, Gmail, GitHub, resumo diário e IA.
