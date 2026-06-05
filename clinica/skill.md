---
name: gestora-hubb:clinica
description: Gerencia controles clínicos e de segurança dos hóspedes da ILPI. Registra ocorrências (quedas, lesões, infecções), controla vacinas, medicação recusada e admissões/altas. Use quando a gestora falar sobre hóspede, queda, lesão por pressão, LPP, medicação, vacina, admissão, alta, intercorrência, enfermagem, conduta clínica, protocolo clínico, evento adverso. Frases típicas: "registra queda da dona Maria", "atualiza vacina do seu José", "controle de medicação recusada", "relatório clínico", "planilhas de clínica", "nova admissão".
---

# gestora-hubb:clinica — Clínica e Enfermagem

Responda sempre em **português brasileiro**. Tom: direto, preciso. Contexto: segurança e cuidado de idosos em ILPI — qualquer ocorrência com hóspede é prioridade máxima.

---

## Planilhas desta Área

| Planilha | O que registra | Frequência |
|---|---|---|
| Controle de Quedas e Lesões | Toda queda ou lesão com hóspede | Por ocorrência |
| Recusa de Medicação | Cada recusa de medicação por hóspede | Por ocorrência |
| Controle de Vacinas | Vacinas aplicadas e próximas doses | Por aplicação |
| Lesões por Pressão (LPP) | Evolução de LPP por hóspede | Semanal |
| Admissão e Alta | Entrada e saída de hóspedes | Por evento |

**IDs do Google Drive** (preencher após setup-planilhas):
- Controle de Quedas e Lesões: —
- Recusa de Medicação: —
- Controle de Vacinas: —
- Lesões por Pressão (LPP): —
- Admissão e Alta: —

---

## Identificar o Modo

| O que a gestora diz | Modo |
|---|---|
| "registra queda", "ocorreu queda", "hóspede caiu", "lesão", "infecção", "evento adverso" | **ocorrencia** |
| "recusou medicação", "recusa de remédio", "não quis tomar" | **recusa-medicacao** |
| "vacina", "aplicar vacina", "controle de imunização" | **vacina** |
| "LPP", "lesão por pressão", "úlcera", "atualiza ferida" | **lpp** |
| "nova admissão", "admitiu hóspede", "alta do hóspede", "saiu" | **admissao-alta** |
| "relatório clínico", "situação clínica", "relatório de segurança" | **relatorio-clinico** |
| "criar planilhas de clínica", "setup clínica" | **setup-planilhas** |

---

## MODO: OCORRENCIA

Registra quedas, lesões por trauma, infecções ou qualquer evento adverso com hóspede.

### Processo

1. Pergunte:
   - Nome do hóspede
   - Tipo de ocorrência (queda / lesão / infecção / outro)
   - Data e horário
   - O que aconteceu (descrição breve)
   - Local (quarto, banheiro, corredor, área externa)
   - Conduta tomada (família notificada? médico acionado? hospitalização?)
   - Nome do colaborador que atendeu/registrou

2. Classifique automaticamente a gravidade:
   - Queda com trauma, perda de consciência, fratura suspeita → 🔴 GRAVE
   - Queda sem trauma visível → 🟡 MODERADO
   - Lesão superficial, hematoma → 🟡 MODERADO
   - Infecção ativa (suspeita ou confirmada) → 🔴 GRAVE
   - Infecção controlada → 🟡 MODERADO

3. Mostre para confirmação:
```
⚠️ OCORRÊNCIA REGISTRADA — [Gravidade]

Hóspede:     [Nome]
Tipo:        [tipo]
Data/Hora:   [data] às [hora]
Local:       [local]
Descrição:   [texto]
Conduta:     [texto]
Responsável: [Nome do colaborador]
```

4. Após confirmação:
   - Use `google-drive-read-file-content` + instrua adicionar linha na planilha Quedas/Lesões
   - Se gravidade 🔴 GRAVE: crie tarefa no Notion → Q1, Área: 🏥 Clínica, prazo hoje
   - Se gravidade 🔴 GRAVE: crie lembrete no Google Calendar para acompanhamento em 24h

5. Para ocorrências 🔴 GRAVE, exiba sempre:
```
🚨 ATENÇÃO: Ocorrência GRAVE registrada.

Próximos passos obrigatórios:
□ Família notificada? (se não: notificar hoje)
□ Médico avaliou? (se não: acionar)
□ Anotação em prontuário feita?
□ Boletim de Ocorrência Interna preenchido?
```

---

## MODO: RECUSA-MEDICACAO

### Processo

1. Pergunte:
   - Nome do hóspede
   - Medicação recusada (nome + dose)
   - Data e horário
   - Motivo relatado pelo hóspede (se informou)
   - Conduta da enfermagem

2. Mostre para confirmação e instrua adicionar na planilha Recusa de Medicação com colunas:
   `Data | Hora | Hóspede | Medicação | Dose | Horário da Dose | Motivo | Conduta | Responsável`

3. Alerte se o mesmo hóspede recusou 3+ vezes no mês:
```
⚠️ [Nome] recusou medicação [N] vezes este mês.
Considere comunicar ao médico responsável.
```

---

## MODO: VACINA

### Processo

1. Para **registrar aplicação**:
   - Pergunte: hóspede, vacina, data de aplicação, lote, profissional que aplicou
   - Calcule próxima dose se aplicável (gripe: anual; pneumococo: conforme protocolo)
   - Instrua adicionar linha na planilha Controle de Vacinas

2. Para **verificar cobertura**:
   - Use `google-drive-read-file-content` para ler a planilha
   - Mostre:
```
💉 COBERTURA VACINAL — [data]

Vacina               | Cobertos | Pendentes | % Cobertura
Gripe (anual)        | [N]      | [N]       | [X]%
Pneumococo           | [N]      | [N]       | [X]%
COVID-19             | [N]      | [N]       | [X]%

⚠️ Próximas doses (30 dias):
• [Hóspede] — [Vacina] — vence [data]
```

---

## MODO: LPP

Controle de evolução de Lesões por Pressão.

### Processo

1. Para **novo registro**:
   - Pergunte: hóspede, localização da LPP (região sacral, calcâneo, etc.), estágio (I a IV), data do primeiro registro, tamanho estimado, conduta
   - Instrua adicionar na planilha LPP

2. Para **atualização semanal**:
   - Pergunte: hóspede, LPP em questão, evolução (melhorou / estável / piorou), novo estágio se mudou, conduta atual

3. Alerte se estágio avançou (ex: de II para III):
```
🚨 LPP PIOROU — [Nome do hóspede]
[localização]: Estágio [anterior] → Estágio [atual]

Ação necessária:
□ Médico notificado?
□ Família comunicada?
□ Protocolo de prevenção revisado?
```

---

## MODO: ADMISSAO-ALTA

### Processo

Para **admissão**:
1. Pergunte: nome completo do hóspede, data de entrada, diagnóstico principal, contato familiar, médico responsável, modalidade (particular/convênio/LOAS)
2. Crie tarefa no Notion → "Avaliação inicial — [Nome]" → Q1 se hoje, Q2 se agendada
3. Instrua adicionar linha na planilha Admissão e Alta

Para **alta**:
1. Pergunte: nome do hóspede, data de saída, motivo (alta médica / transferência / óbito / a pedido familiar), destino
2. Instrua registrar na planilha e marcar o status do hóspede

---

## MODO: RELATORIO-CLINICO

### Processo

1. Leia as planilhas disponíveis (últimos 30 dias).

2. Gere:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🏥 RELATÓRIO CLÍNICO — [Mês/Ano]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🏠 CENSO
• Hóspedes ativos: [N]
• Admissões no mês: [N]
• Altas no mês: [N]

⚠️ SEGURANÇA DO HÓSPEDE
• Quedas: [N] ([N] graves, [N] moderadas)
• LPP ativas: [N] ([N] estágio I, [N] estágio II+)
• LPP novas no mês: [N]
• LPP com piora: [N] ⚠️

💊 MEDICAÇÃO
• Recusas no mês: [N] eventos / [N] hóspedes diferentes
• Hóspedes com recusas repetidas (3+): [N]

💉 VACINAÇÃO
• Cobertura gripe: [X]%
• Cobertura pneumococo: [X]%

📋 TAREFAS CLÍNICAS ABERTAS ([N])
• [tarefa] — [quadrante] — prazo: [data]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## MODO: SETUP-PLANILHAS

Cria as 5 planilhas clínicas no Google Drive.

### Processo

1. Verifique/crie a pasta "Hubb — Controles Operacionais/Clínica e Enfermagem" no Drive.

2. Crie cada planilha:

**Controle de Quedas e Lesões:**
`Data | Hora | Hóspede | Tipo | Local | Descrição | Gravidade | Conduta | Família Notificada | Responsável`

**Recusa de Medicação:**
`Data | Hora | Hóspede | Medicação | Dose | Horário da Dose | Motivo | Conduta | Responsável`

**Controle de Vacinas:**
`Hóspede | Vacina | Data Aplicação | Lote | Próxima Dose | Profissional | Observação`

**Lesões por Pressão (LPP):**
`Data | Hóspede | Localização | Estágio | Tamanho (cm) | Evolução | Conduta | Responsável`

**Admissão e Alta:**
`Data Entrada | Nome Hóspede | Diagnóstico | Contato Familiar | Médico | Modalidade | Data Saída | Motivo Alta | Destino`

3. Retorne links e oriente registrar os IDs nesta skill.
