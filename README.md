# GETA SaaS · Manuela

CRM de atendimento para WhatsApp com uma assistente de IA, a **Manuela**, que recebe leads, mantém o histórico de cada contato, qualifica a conversa, passa para um atendente humano quando necessário e marca reuniões reais no Google Agenda com link do Google Meet.

> Repositório de apresentação. O código-fonte é privado.

## Problema

Empresas que vendem pelo WhatsApp perdem leads por demora na resposta e por falta de registro das conversas. A Manuela responde na hora, organiza os contatos num CRM e agenda a reunião comercial sem troca manual de mensagens.

## Funcionalidades

- Recebimento de mensagens do WhatsApp via webhook, com deduplicação.
- CRM com leads, conversas, mensagens, notas, reuniões e auditoria.
- Assistente de IA com qualificação de leads, memória do contato e ferramentas próprias.
- Transcrição de áudios recebidos.
- Agendamento no Google Agenda com Google Meet: consulta a disponibilidade, respeita o horário comercial e revalida o horário antes de criar o evento. A assistente só confirma depois que o Google devolve o evento criado.
- Handoff humano: pausa e retomada da IA por contato, além de uma pausa global.
- Painel web com dashboard, lista de leads, chat e atendimento manual.
- Conexão do WhatsApp por QR Code dentro do painel.

## Arquitetura

```
WhatsApp ─► WAHA (Docker) ─► webhook ─► API Fastify ─► PostgreSQL (Prisma)
                                            │
                                            ├─► Fila Redis/BullMQ ─► Worker da IA ─► OpenAI
                                            │                                    └─► Google Calendar
                                            └─► Painel React (Vite)
```

Decisões de engenharia:

- **Fila com debounce** pela última mensagem recebida e trava renovável por conversa, para a IA responder uma vez a mensagens enviadas em sequência.
- **Sem reenvio automático:** a resposta é gravada antes do envio. Se a entrega não for confirmada, o contato é pausado para conferência humana, evitando mensagens duplicadas.
- **Saída estruturada e function calling** para a IA, com dados do lead, resumo e mensagens recentes como contexto.
- **Monorepo** com workspaces separando API e painel.

## Tecnologias

| Área | Tecnologias |
|---|---|
| Linguagem | TypeScript |
| Backend | Node.js, Fastify, Zod, JWT |
| Fila | Redis, BullMQ |
| Banco de dados | PostgreSQL, Prisma |
| Frontend | React, Vite |
| IA | OpenAI API |
| Integrações | WAHA (WhatsApp HTTP API), Google Calendar API, Google Meet |
| Infra | Docker, Docker Compose |
| Testes | Vitest |

## Telas

Capturas de uma instalação local de demonstração, com leads e conversas fictícios. Nenhum dado real de clientes aparece aqui.

<img src="assets/dashboard.png" alt="Dashboard" width="100%">

<img src="assets/conversa.png" alt="Conversa com lead" width="100%">

<img src="assets/configuracoes.png" alt="Configurações" width="100%">

| Acesso no celular | Conversas no celular |
|---|---|
| <img src="assets/login-mobile.png" alt="Acesso no celular" width="280"> | <img src="assets/conversas-mobile.png" alt="Conversas no celular" width="280"> |

## Minha participação

Desenvolvimento completo do projeto: programação do backend, frontend, integrações e implantação.

## Créditos

- **Matheus**: desenvolvimento e programação
- **Thalles**: sócio
