# 📊 CS Analytics — Monitor NPS

Pipeline para monitoramento automático de NPS com alertas em tempo real via Slack, usando n8n e Google Sheets.

> Projeto desenvolvido como parte do [meu portfólio de dados](https://monithelly.github.io) com foco em automação aplicada à rotina de Customer Success.

---

## 💡 Problema resolvido

Em muitos times de CS, os sinais de insatisfação chegam tarde demais. Às vezes o cliente já cancelou ou já escalou o problema quando alguém percebe. 

O fluxo costuma ser assim:

- Cliente responde pesquisa NPS com nota baixa
- Dado fica parado na planilha até alguém analisar
- Alguém do time olha esses dados depois, normalmente uma vez por semana ou até menos
- A ação só acontece dias depois, quando o cliente já está frustrado

**Com este pipeline, o ciclo vira:**

Cliente responde → dado entra na planilha → n8n identifica em até uma hora → alerta chega no Slack com contexto → o time consegue agir na hora

---

## ⚙️ Como funciona

O workflow roda automaticamente a cada hora e segue este fluxo:

```
Schedule Trigger (1h)
      ↓
Google Sheets — lê respostas da planilha
      ↓
Code (JavaScript) — calcula NPS e identifica alertas
      ↓
IF — há algum alerta?
      ↓ sim
Slack — envia mensagem no canal #cs-alertas
```

### Condições de alerta

| Condição | Threshold | Prioridade |
|---|---|---|
| NPS Score abaixo da meta | < 50 | Alta |
| Detrator Enterprise | Nota ≤ 6 | Crítica |
| Tempo de resolução crítico | > 8 horas | Alta |

---

## 🛠 Tecnologias

- **n8n** para orquestrar o workflow
- **Google Sheets** como fonte dos dados de NPS
- **Slack** como canal de alertas (`#cs-alertas`)
- **JavaScript** para calcular NPS e aplicar as regras

---

## 📁 Estrutura do repositório

```
📂 cs-analytics-monitor-nps/
├── 📄 README.md
├── 📊 cs_nps_monitoring.xlsx     — planilha com dados e painel
├── 📋 nps_respostas.csv          — dados brutos das respostas
├── 🔄 n8n_workflow_nps.json      — workflow pronto para importar no n8n
└── 📝 documentacao_projeto.pdf   — documentação técnica completa
```

---

## 📐 Estrutura dos dados

### Planilha: Respostas NPS

| Campo | Tipo | Descrição |
|---|---|---|
| Data | Date | Data da resposta |
| ID Cliente | String | Identificador único |
| Cliente | String | Nome da empresa |
| Segmento | String | Enterprise / Mid-Market / SMB |
| Nota NPS | Integer | Nota de 0 a 10 |
| Classificação | String | Promotor / Neutro / Detrator |
| Comentário | String | Texto qualitativo |
| Canal | String | Chat / Telefone / Email |
| Tempo Resolução (h) | Float | Horas até resolução |
| Atendente | String | Nome do atendente |

---

## 🚀 Como reproduzir

### Pré-requisitos
- Conta no [n8n](https://n8n.io) (gratuito)
- Google Sheets
- Workspace no Slack

### Passo a passo

1. Faça upload do arquivo `cs_nps_monitoring.xlsx` no Google Drive e abra como **Google Planilhas** (`Arquivo → Salvar como Google Planilhas`)

2. No Slack, crie um canal `#cs-alertas` e um app em [api.slack.com/apps](https://api.slack.com/apps) com **Incoming Webhooks** ativado

3. No n8n, importe o workflow via `(...) → Import from file` e selecione o arquivo `n8n_workflow_nps.json`

4. Configure as credenciais:
   - **Google Sheets:** autentique via OAuth2
   - **Slack:** conecte via OAuth2 ou cole a Webhook URL

5. No node **Google Sheets**, atualize a URL da planilha

6. Clique em **Publish** para ativar — pronto, monitoramento automático no ar!

---

## 📬 Exemplo de alerta

```
🚨 Alerta CS Analytics — NPS

NPS Score: -7 (meta: ≥ 50)
Respostas: 30
Promotores: 11 | Detratores: 13
Tempo médio: 6.7h

NPS abaixo da meta — ação necessária!

Monitorado automaticamente via n8n
```

---

## 📈 Resultados

- Tempo de detecção de problemas críticos reduzido de **dias para menos de 1 hora**
- Zero dependência de análise manual para alertas de emergência
- Parâmetros configuráveis diretamente na planilha

---

## 🔮 Evoluções possíveis

- Integração com CRM (HubSpot/Pipedrive) para criar tarefa de follow-up automático
- Análise de sentimento com OpenAI nos comentários dos detratores
- Dashboard em tempo real com Power BI conectado à planilha
- Histórico de alertas com análise de tendência semanal

---

## 👩‍💻 Autora

**Monithelly Simões**  
[Portfolio](https://monithelly.github.io) · [LinkedIn](https://www.linkedin.com/in/monithellysimoes)
