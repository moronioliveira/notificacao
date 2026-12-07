# ✉️ Serviço de Notificação

Microsserviço que **envia o e-mail de lembrete de uma tarefa**. Recebe os dados da tarefa por HTTP, renderiza um template HTML (Thymeleaf) e envia via SMTP. Não tem banco: é um serviço sem estado e com uma única responsabilidade.

> Parte de um sistema com 4 repositórios: [`usuario`](https://github.com/moronioliveira/usuario) · [`agendador-tarefas`](https://github.com/moronioliveira/agendador-tarefas) · [`notificacao`](https://github.com/moronioliveira/notificacao) (este) · [`bff-agendador-tarefas`](https://github.com/moronioliveira/bff-agendador-tarefas).

## Fluxo

```mermaid
sequenceDiagram
    autonumber
    participant A as Agendador de Tarefas
    participant N as Notificação :8082
    participant T as Template Thymeleaf
    participant S as Servidor SMTP

    A->>N: POST /email { nomeTarefa, descricao, dataEvento, emailUsuario }
    N->>T: renderiza notificacao.html
    T-->>N: HTML do e-mail
    N->>S: envia MimeMessage (UTF-8, HTML)
    S-->>N: aceito
    N-->>A: 200 OK
```

## Decisões de projeto (e por quê)

| Decisão | Motivo |
|---|---|
| **Serviço próprio para e-mail** | Envio de e-mail é lento e falha por motivos externos (SMTP). Isolado, uma falha ali não derruba o CRUD de tarefas e o canal pode ser trocado (SMS, push) sem tocar no resto. |
| **Thymeleaf para o corpo do e-mail** | Layout em HTML puro (`templates/notificacao.html`), sem concatenar string no código; designer e dev editam separados. |
| **`JavaMailSender` do Spring** | Abstrai o SMTP; trocar de provedor é só configuração. |
| **Exceção de domínio (`EmailException`)** | Erros de mensageria ficam traduzidos em uma exceção do próprio serviço. |
| **Sem persistência** | Nada a guardar: o estado da notificação (`PENDENTE/NOTIFICADO`) pertence ao agendador. |

## Stack

Java 21 · Spring Boot 4 · Spring Mail · Thymeleaf · Lombok · Gradle · GitHub Actions

## Endpoint

| Método | Rota | Corpo | O que faz |
|---|---|---|---|
| POST | `/email` | `TarefasDTO` (`nomeTarefa`, `descricao`, `dataEvento`, `emailUsuario`) | Envia o e-mail de lembrete |

## Como rodar localmente

Pré-requisitos: **JDK 21** e uma conta SMTP. Para Gmail, use uma *senha de app* (nunca a senha da conta).

```bash
git clone https://github.com/moronioliveira/notificacao.git
cd notificacao
```

Configure as variáveis de ambiente (nenhuma credencial fica no código) e rode:

```bash
export MAIL_USERNAME="seu-usuario-smtp"
export MAIL_PASSWORD="senha-de-app-smtp"
export MAIL_FROM="remetente@exemplo.com"
```

```bash
./gradlew bootRun        # http://localhost:8082
```

```bash
curl -X POST localhost:8082/email -H "Content-Type: application/json" \
  -d '{"nomeTarefa":"Reunião","descricao":"Alinhamento","dataEvento":"10-01-2027 09:00:00","emailUsuario":"voce@exemplo.com"}'
```

> Para testar sem enviar e-mail de verdade, use um SMTP falso como o [MailHog](https://github.com/mailhog/MailHog) (`localhost:1025`).

## Estado atual e próximos passos

- [x] Credenciais SMTP e remetente lidos de variáveis de ambiente (`MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM`).
- [ ] Ser chamado automaticamente pelo agendador (job `@Scheduled`) — ver o roadmap em [`agendador-tarefas`](https://github.com/moronioliveira/agendador-tarefas).
- [ ] Envio assíncrono com fila (RabbitMQ/Kafka) e *retry* para não perder lembretes se o SMTP cair.
- [ ] Testes com GreenMail/MailHog.
