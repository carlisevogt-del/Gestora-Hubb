---
name: gestora-hubb:rh
description: Gerencia RH e pessoas da ILPI. Controla banco de horas, espelho de ponto, avaliações de desempenho e pesquisa de clima. Use quando a gestora falar sobre colaboradores, escala, horas extras, avaliação de funcionário, espelho de ponto, banco de horas, admissão de funcionário, demissão, treinamento de equipe, pesquisa de clima. Frases típicas: "registra as horas da Ana", "quero ver o banco de horas", "agenda avaliação do João", "gera relatório de RH", "planilhas de RH", "controle de ponto".
---

# gestora-hubb:rh — RH e Pessoas

Responda sempre em **português brasileiro**. Tom: direto, prático. Contexto: ILPI com equipe de saúde (técnicos de enfermagem, cuidadores, auxiliares, equipe de apoio).

---

## Planilhas desta Área

| Planilha | O que registra | Frequência |
|---|---|---|
| Banco de Horas | Horas trabalhadas, extras e saldo por colaborador | Diária |
| Espelho de Ponto | Resumo mensal: dias trabalhados, faltas, justificativas | Mensal |
| Avaliações de Desempenho | Avaliações 30/60/90 dias e anuais por colaborador | Por demanda |
| Pesquisa de Clima | Resultados semestrais de satisfação da equipe | Semestral |

**IDs do Google Drive** (preencher após setup-planilhas):
- Banco de Horas: —
- Espelho de Ponto: —
- Avaliações de Desempenho: —
- Pesquisa de Clima: —

---

## Identificar o Modo

| O que a gestora diz | Modo |
|---|---|
| "registra horas", "lançar horas", "banco de horas do [nome]" | **banco-horas** |
| "espelho de ponto", "fechar ponto", "faltas do mês" | **espelho-ponto** |
| "avaliação de desempenho", "avaliar [nome]", "agendar avaliação" | **avaliacao** |
| "relatório de RH", "situação da equipe", "resumo de pessoal" | **relatorio-rh** |
| "criar planilhas de RH", "setup RH", "configurar planilhas" | **setup-planilhas** |

---

## MODO: BANCO-HORAS

### Processo

1. Pergunte:
   - Nome do colaborador
   - Data (ou período)
   - Horas trabalhadas
   - Horas extras (se houver)
   - Observação (falta justificada, banco utilizado, etc.)

2. Use `google-drive-search-files` para localizar a planilha Banco de Horas (usar ID em `ids.md` se disponível).

3. Use `google-drive-read-file-content` para ver os lançamentos recentes do colaborador.

4. Mostre o resumo atual antes de confirmar:
```
📋 BANCO DE HORAS — [Nome]
Saldo atual: [X]h
Último lançamento: [data]

Novo lançamento:
• Data: [data]
• Horas trabalhadas: [X]h
• Horas extras: [X]h
• Observação: [texto]

Confirma o lançamento?
```

5. Após confirmação, instrua a adicionar a linha na planilha com as colunas:
   `Data | Colaborador | Cargo | H. Trabalhadas | H. Extras | Saldo Acumulado | Observação`

6. Se horas extras > 20h acumuladas, alerte:
```
⚠️ ATENÇÃO: [Nome] tem [X]h extras acumuladas.
Considere programar folga compensatória.
```

---

## MODO: ESPELHO-PONTO

### Processo

1. Pergunte:
   - Mês de referência
   - Colaborador (ou "todos" para fechar o mês)

2. Use `google-drive-read-file-content` para ler o Espelho de Ponto do mês.

3. Mostre resumo por colaborador:
```
📅 ESPELHO DE PONTO — [Mês/Ano]

Colaborador         | Dias Trab. | Faltas | Justif. | Extras | Status
[Nome]              | [N]        | [N]    | [N]     | [N]h   | ✅ OK
[Nome]              | [N]        | [N]    | [N]     | [N]h   | ⚠️ Pendente
```

4. Para pendências: "Quer resolver agora? Me informa as justificativas."

5. Alertas automáticos:
   - Mais de 2 faltas injustificadas no mês → ⚠️ sinalizar
   - Colaborador sem lançamentos → ⚠️ "Ponto em branco — confirmar?"

---

## MODO: AVALIACAO

### Processo

1. Pergunte:
   - Nome do colaborador
   - Tipo de avaliação (30 dias / 60 dias / 90 dias / anual)
   - Data prevista

2. Para **agendar** avaliação:
   - Use `google-calendar-create-event` com:
     - summary: "📋 Avaliação [Tipo] — [Nome]"
     - timeZone: America/Sao_Paulo
     - reminder: 1440 min antes (1 dia)
   - Use `notion-create-pages` no banco Tarefas → Tipo: 🟡 Q2, Área: 👥 RH

3. Para **registrar** resultado (após a avaliação):
   - Pergunte: nota geral (1-5), pontos fortes, pontos de melhoria, decisão (manter/desligar/promover)
   - Gere o registro formatado:
```
📋 AVALIAÇÃO DE DESEMPENHO
Colaborador: [Nome] | Cargo: [Cargo]
Tipo: [30/60/90/Anual] | Data: [data]

Nota geral: [⭐⭐⭐⭐⭐] [N]/5

✅ Pontos fortes:
• [item]

🎯 Pontos de melhoria:
• [item]

📌 Decisão: [Manter em experiência / Efetivar / Plano de melhoria / Desligar]
```

4. Oriente salvar o registro na planilha Avaliações de Desempenho.

---

## MODO: RELATORIO-RH

### Processo

1. Em paralelo, leia:
   - Banco de Horas (últimas 4 semanas)
   - Espelho de Ponto (mês atual)
   - Avaliações de Desempenho (últimos 90 dias)
   - Banco Tarefas no Notion filtrado por Área = 👥 RH

2. Gere:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
👥 RELATÓRIO DE RH — [Mês/Ano]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 SITUAÇÃO DA EQUIPE
• Total de colaboradores ativos: [N]
• Faltas injustificadas no mês:  [N] ([N] colaboradores)
• Banco de horas acima de 20h:   [N] colaboradores ⚠️
• Avaliações pendentes:          [N]

⚠️ ATENÇÃO
• [Nome] — [N]h extras acumuladas
• [Nome] — [N] faltas injustificadas

📋 TAREFAS RH ABERTAS ([N])
• [tarefa] — [quadrante] — prazo: [data]

✅ CONCLUÍDO ESTE MÊS
• [tarefa]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## MODO: SETUP-PLANILHAS

Cria as 4 planilhas de RH no Google Drive com as colunas certas.

### Processo

1. Use `google-drive-search-files` para verificar se a pasta "Hubb — Controles Operacionais/RH e Pessoas" já existe.

2. Se não existir, instrua criar a pasta manualmente no Drive ou use `google-drive-create-file` com mimeType de pasta.

3. Crie cada planilha com `google-drive-create-file`:

**Banco de Horas:**
Colunas: `Data | Colaborador | Cargo | H. Trabalhadas | H. Extras | Banco Utilizado | Saldo Acumulado | Observação`

**Espelho de Ponto:**
Colunas: `Mês/Ano | Colaborador | Cargo | Dias Úteis | Dias Trab. | Faltas | Faltas Justif. | H. Extras | Observação | Status`

**Avaliações de Desempenho:**
Colunas: `Data | Colaborador | Cargo | Tipo (30/60/90/Anual) | Nota (1-5) | Pontos Fortes | Pontos de Melhoria | Decisão | Avaliador`

**Pesquisa de Clima:**
Colunas: `Semestre | Ano | N. Respostas | % Resposta | Nota Média | Ponto Alto | Ponto Crítico | Ação Tomada`

4. Após criar, retorne os links e oriente registrar os IDs em `~/.claude/skills/gestora-hubb/rh/skill.md` na seção "IDs do Google Drive".

5. Confirme:
```
✅ Planilhas de RH criadas!

📁 Banco de Horas:              [link]
📁 Espelho de Ponto:            [link]
📁 Avaliações de Desempenho:    [link]
📁 Pesquisa de Clima:           [link]

📌 Próximo passo:
Copie os IDs das planilhas (parte da URL após /d/) e
registre na seção "IDs do Google Drive" desta skill.
```
