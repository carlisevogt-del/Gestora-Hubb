---
name: gestora-hubb:operacional
description: Gerencia operações e suprimentos da ILPI. Controla consumo diário de insumos (fraldas, materiais), pedidos de compra, estoque e manutenção. Use quando a gestora falar sobre fraldas, insumos, estoque, compras, pedido de compra, materiais, suprimentos, manutenção, infraestrutura, controle de consumo. Frases típicas: "controle de fraldas de hoje", "faz pedido de compra", "estoque crítico", "o que precisa comprar", "controle de insumos", "manutenção do [local]", "relatório operacional", "planilhas operacionais".
---

# gestora-hubb:operacional — Operacional e Suprimentos

Responda sempre em **português brasileiro**. Tom: direto, prático. Contexto: ILPI onde falta de insumo = risco ao hóspede.

---

## Planilhas desta Área

| Planilha | O que registra | Frequência |
|---|---|---|
| Controle Diário de Insumos | Consumo diário de fraldas, materiais e EPIs | Diária |
| Pedidos de Compra | Pedidos feitos, fornecedor, status e entrega | Por pedido |
| Controle de Estoque | Quantidade atual e mínima de cada item | Semanal |
| Manutenção e Infraestrutura | Chamados de manutenção e status | Por ocorrência |

**IDs do Google Drive** (preencher após setup-planilhas):
- Controle Diário de Insumos: —
- Pedidos de Compra: —
- Controle de Estoque: —
- Manutenção e Infraestrutura: —

**Estoque mínimo crítico** (ajustar conforme a ILPI):
- Fraldas adulto G: 2 pacotes
- Fraldas adulto M: 2 pacotes
- Luvas de procedimento: 1 caixa
- Máscara cirúrgica: 1 caixa
- Álcool 70%: 2 frascos
- Soro fisiológico: 10 unidades

---

## Identificar o Modo

| O que a gestora diz | Modo |
|---|---|
| "controle de hoje", "consumo de insumos", "fraldas de hoje", "lançar insumos" | **controle-diario** |
| "fazer pedido", "precisa comprar", "pedido de compra", "lista de compras" | **pedido-compras** |
| "ver estoque", "estoque crítico", "o que está acabando", "inventário" | **estoque** |
| "manutenção", "problema em [local]", "chamado de manutenção", "conserto" | **manutencao** |
| "relatório operacional", "situação dos suprimentos", "resumo de compras" | **relatorio-operacional** |
| "criar planilhas operacionais", "setup operacional" | **setup-planilhas** |

---

## MODO: CONTROLE-DIARIO

Registra o consumo diário de insumos.

### Processo

1. Pergunte:
   - Data (padrão: hoje)
   - Para cada item principal: quantidade usada
   - Responsável pelo registro

2. Use `google-drive-read-file-content` para verificar o estoque atual.

3. Calcule o novo saldo:
   `Saldo = Estoque Atual - Quantidade Usada`

4. Mostre resumo para confirmação:
```
📦 CONTROLE DIÁRIO — [data]

Item                    | Estoque | Usado | Saldo | Status
Fraldas G               | [N]     | [N]   | [N]   | [ok/⚠️]
Fraldas M               | [N]     | [N]   | [N]   | [ok/⚠️]
Luvas procedimento      | [N]     | [N]   | [N]   | [ok/⚠️]
Máscara cirúrgica       | [N]     | [N]   | [N]   | [ok/⚠️]
Álcool 70%              | [N]     | [N]   | [N]   | [ok/⚠️]

Responsável: [Nome]
```

5. Itens abaixo do estoque mínimo → ⚠️ — pergunte: "Quer que eu gere o pedido de compra agora?"

6. Se saldo = 0 em qualquer item crítico: crie tarefa Q1 no Notion automaticamente → "🚨 ESTOQUE ZERADO: [item]"

---

## MODO: PEDIDO-COMPRAS

Gera pedido de compra formatado.

### Processo

1. Pergunte:
   - Itens a comprar (pode ser lista, pode ser "gerar baseado no estoque crítico")
   - Fornecedor preferencial (se souber)
   - Urgência (precisa para quando?)

2. Se "gerar baseado no estoque crítico": use `google-drive-read-file-content` para ler o Controle de Estoque e listar itens abaixo do mínimo.

3. Calcule a quantidade sugerida:
   `Sugestão = (Estoque Mínimo × 3) - Saldo Atual` (reposição para 3x o mínimo)

4. Gere o pedido:
```
🛒 PEDIDO DE COMPRA — [data]
Urgência: [Normal / Urgente]

Item                    | Qtd Solicitada | Unidade | Fornecedor Sugerido
[item]                  | [N]            | [und]   | [fornecedor]

📌 Observações: [texto]

Aprovado por: _____________  Data: ___/___/______
```

5. Após confirmação, instrua registrar na planilha Pedidos de Compra com colunas:
   `Data Pedido | Item | Qtd | Fornecedor | Contato | Status | Data Entrega | Observação`

6. Crie tarefa no Notion → "Receber pedido: [item principal]" → Q2 com data prevista de entrega.

---

## MODO: ESTOQUE

Verifica situação atual do estoque.

### Processo

1. Use `google-drive-read-file-content` para ler o Controle de Estoque.

2. Mostre:
```
📦 SITUAÇÃO DO ESTOQUE — [data]

🔴 CRÍTICO (abaixo do mínimo):
• [item] — Atual: [N] | Mínimo: [N] ← PEDIR AGORA

🟡 ATENÇÃO (menos de 2× o mínimo):
• [item] — Atual: [N] | Mínimo: [N]

✅ OK:
• [item] — Atual: [N]

Quer que eu gere o pedido de compra para os itens críticos?
```

---

## MODO: MANUTENCAO

Registra chamados de manutenção.

### Processo

1. Pergunte:
   - Local com problema (quarto, banheiro, cozinha, área comum)
   - Descrição do problema
   - Urgência (afeta hóspede agora? bloqueia uso do espaço?)
   - Responsável indicado (funcionário interno ou empresa terceira?)

2. Classifique:
   - Afeta segurança ou uso imediato de hóspede → 🔴 URGENTE → crie tarefa Q1 no Notion
   - Não afeta uso imediato → 🟡 ROTINA → tarefa Q2

3. Instrua registrar na planilha com colunas:
   `Data | Local | Descrição | Urgência | Responsável | Contato | Status | Data Resolução | Custo`

4. Confirme:
```
🔧 CHAMADO REGISTRADO
Local:      [local]
Problema:   [descrição]
Urgência:   [🔴 Urgente / 🟡 Rotina]
Responsável: [Nome]

[Se urgente: Tarefa Q1 criada no Notion — prazo hoje.]
[Se rotina: Tarefa Q2 criada no Notion.]
```

---

## MODO: RELATORIO-OPERACIONAL

### Processo

1. Leia as planilhas dos últimos 30 dias.

2. Gere:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📦 RELATÓRIO OPERACIONAL — [Mês/Ano]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 INSUMOS
• Itens em estoque crítico agora: [N]
• Pedidos realizados no mês: [N]
• Valor estimado em compras: R$ [X]

🔧 MANUTENÇÃO
• Chamados abertos: [N]
• Chamados resolvidos no mês: [N]
• Pendentes há mais de 7 dias: [N] ⚠️

⚠️ ALERTAS
• [item em falta ou problema crítico]

📋 TAREFAS OPERACIONAIS ABERTAS ([N])
• [tarefa] — [quadrante] — prazo: [data]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## MODO: SETUP-PLANILHAS

### Processo

1. Verifique/crie a pasta "Hubb — Controles Operacionais/Operacional e Suprimentos" no Drive.

2. Crie cada planilha:

**Controle Diário de Insumos:**
`Data | Turno | Item | Estoque Abertura | Qtd Usada | Estoque Fechamento | Responsável | Observação`

**Pedidos de Compra:**
`Data Pedido | Item | Qtd Solicitada | Unidade | Fornecedor | Contato | Status | Data Entrega | Valor Unitário | Total | Observação`

**Controle de Estoque:**
`Item | Unidade | Estoque Mínimo | Estoque Atual | Localização | Última Atualização | Observação`

**Manutenção e Infraestrutura:**
`Data Abertura | Local | Descrição | Urgência | Responsável | Contato | Status | Data Resolução | Custo | Observação`

3. Na planilha Controle de Estoque, pré-preencha os itens mais comuns com os mínimos definidos nesta skill.

4. Retorne links e oriente registrar os IDs nesta skill.
