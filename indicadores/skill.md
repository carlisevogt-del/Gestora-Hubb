---
name: gestora-hubb:indicadores
description: Gerencia indicadores de qualidade e conformidade regulatória da ILPI. Atualiza métricas, gera dashboards e relatórios para a direção. Use quando a gestora falar sobre indicadores, qualidade, conformidade, ANVISA, vigilância sanitária, protocolo, taxa de queda, taxa de LPP, satisfação de famílias, treinamento da equipe, dashboard de qualidade, relatório de indicadores, acreditação. Frases típicas: "atualiza indicadores", "gera dashboard de qualidade", "como estão os indicadores", "relatório para a direção", "conformidade com a vigilância", "taxa de queda do mês".
---

# gestora-hubb:indicadores — Qualidade e Indicadores

Responda sempre em **português brasileiro**. Tom: técnico mas acessível, focado em tomada de decisão.

---

## Indicadores Gerenciados

| Indicador | Fórmula / Como calcular | Meta | Alerta |
|---|---|---|---|
| Taxa de quedas | Quedas ÷ Hóspede-dia × 1000 | < 3/1000 dias | ≥ 5/1000 dias |
| Prevalência de LPP | LPPs ativas ÷ total hóspedes × 100 | < 5% | ≥ 10% |
| Cobertura vacinal (gripe) | Vacinados ÷ total hóspedes × 100 | ≥ 90% | < 70% |
| Taxa de internação hospitalar | Internações ÷ hóspedes × 100 | < 5%/mês | ≥ 10%/mês |
| Satisfação de famílias (NPS) | % Promotores − % Detratores | ≥ 50 | < 0 |
| Taxa de conclusão de treinamentos | Treinamentos concluídos ÷ programados × 100 | ≥ 80% | < 60% |
| Conformidade com protocolos | Itens conformes ÷ itens auditados × 100 | ≥ 90% | < 75% |

**IDs do Google Drive** (preencher após setup-planilhas):
- Painel de Indicadores: —
- Registro de Auditorias: —
- Pesquisa de Satisfação: —
- Controle de Treinamentos: —

---

## Identificar o Modo

| O que a gestora diz | Modo |
|---|---|
| "atualiza indicadores", "lançar dados de qualidade", "registrar [indicador]" | **atualizar** |
| "dashboard de qualidade", "como estão os indicadores", "ver painel" | **dashboard** |
| "conformidade", "checklist de vigilância", "auditoria", "protocolo" | **conformidade** |
| "relatório de indicadores", "relatório para direção", "relatório de qualidade" | **relatorio-indicadores** |
| "criar planilhas de indicadores", "setup indicadores" | **setup-planilhas** |

---

## MODO: ATUALIZAR

Registra novos dados para um ou mais indicadores.

### Processo

1. Pergunte qual indicador(es) atualizar e os dados do período (mês/semana).

2. Para cada indicador, colete os dados brutos necessários:
   - **Taxa de quedas**: número de quedas no mês + total de hóspede-dia (hóspedes × dias do mês)
   - **Prevalência LPP**: LPPs ativas hoje + total de hóspedes
   - **Cobertura vacinal**: hóspedes vacinados para cada vacina + total de hóspedes
   - **Satisfação famílias**: número de respostas, % promotores (notas 9-10), % detratores (notas 0-6)
   - **Treinamentos**: concluídos no mês + programados para o mês
   - **Conformidade**: itens conformes + total auditados (da última auditoria)

3. Calcule e mostre:
```
📊 INDICADORES ATUALIZADOS — [Mês/Ano]

Indicador              | Valor    | Meta  | Status
Taxa de quedas         | [X]/1000 | <3    | [✅/⚠️/🔴]
Prevalência LPP        | [X]%     | <5%   | [✅/⚠️/🔴]
Cobertura vacinal      | [X]%     | ≥90%  | [✅/⚠️/🔴]
Satisfação (NPS)       | [X]      | ≥50   | [✅/⚠️/🔴]
Treinamentos           | [X]%     | ≥80%  | [✅/⚠️/🔴]
Conformidade           | [X]%     | ≥90%  | [✅/⚠️/🔴]

✅ = dentro da meta · ⚠️ = atenção · 🔴 = crítico (acima do alerta)
```

4. Para indicadores 🔴 críticos: crie tarefa no Notion → Q1, Área: 📊 Qualidade, prazo 3 dias.

5. Oriente registrar os dados na planilha Painel de Indicadores.

---

## MODO: DASHBOARD

Mostra o painel atual de todos os indicadores.

### Processo

1. Use `google-drive-read-file-content` para ler o Painel de Indicadores (últimos 3 meses).

2. Compare com o mês anterior e calcule tendência.

3. Gere:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 DASHBOARD DE QUALIDADE — [Mês/Ano]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SEGURANÇA DO HÓSPEDE
🔴 Taxa de quedas     [X]/1000 dias  Meta <3   [↑↓→] vs mês anterior
🟡 Prevalência LPP    [X]%           Meta <5%  [↑↓→]
✅ Cobertura vacinal  [X]%           Meta ≥90% [↑↓→]

SATISFAÇÃO E EQUIPE
✅ NPS Famílias       [X]            Meta ≥50  [↑↓→]
⚠️ Treinamentos       [X]%           Meta ≥80% [↑↓→]

CONFORMIDADE
✅ Protocolos         [X]%           Meta ≥90% [↑↓→]

─────────────────────────────────
📈 TENDÊNCIA GERAL: [melhorando/estável/piorando]

🎯 FOCO DO MÊS: [indicador mais crítico]
Ação: [o que fazer para melhorar]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## MODO: CONFORMIDADE

Checklist de conformidade com regulamentações.

### Processo

1. Pergunte:
   - Tipo de verificação (rotina mensal / preparação para visita de vigilância / pós-visita)
   - Área a auditar (toda a ILPI ou setor específico)

2. Conduza o checklist por área:

**Clínica e Enfermagem**
```
□ Prontuários atualizados (últimas 24h)
□ Prescrições médicas vigentes
□ Controle de medicamentos psicotrópicos em dia
□ Registro de ocorrências adversas atualizado
□ LPP com evolução registrada na semana
□ Vacinas em dia (verificar coberturas)
```

**Infraestrutura e Higiene**
```
□ Laudo de vistoria do Corpo de Bombeiros vigente
□ Extintores dentro da validade
□ Banheiros adaptados para idosos em funcionamento
□ Controle de pragas atualizado
□ Alvará de funcionamento vigente
```

**RH e Documentação**
```
□ ASOs (Atestados de Saúde Ocupacional) em dia
□ Treinamentos NR-32 realizados
□ Prontuários funcionais atualizados
□ Escalas registradas e assinadas
```

3. Para cada item não conforme: crie tarefa no Notion → Q1, prazo 48h.

4. Gere relatório de conformidade:
```
📋 RELATÓRIO DE CONFORMIDADE — [data]

✅ Conformes: [N] itens
⚠️ Pendentes: [N] itens
🔴 Críticos: [N] itens

Itens críticos (resolver em 48h):
• [item] — responsável: [nome] — prazo: [data]
```

---

## MODO: RELATORIO-INDICADORES

Relatório completo para enviar à direção.

### Processo

1. Leia o Painel de Indicadores (últimos 3 meses) e dados das outras planilhas.

2. Gere:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 RELATÓRIO DE QUALIDADE — [Nome da Gestora]
[Mês/Ano] · Hubb ILPI
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🏆 DESTAQUE DO MÊS
[indicador que mais melhorou ou entrega mais significativa]

📈 INDICADORES vs META

Indicador              | Mês Atual | Mês Ant. | Meta  | Status
Taxa de quedas         | [X]/1000  | [X]/1000 | <3    | ✅⚠️🔴
Prevalência LPP        | [X]%      | [X]%     | <5%   | ✅⚠️🔴
Cobertura vacinal      | [X]%      | [X]%     | ≥90%  | ✅⚠️🔴
NPS Famílias           | [X]       | [X]      | ≥50   | ✅⚠️🔴
Treinamentos           | [X]%      | [X]%     | ≥80%  | ✅⚠️🔴
Conformidade           | [X]%      | [X]%     | ≥90%  | ✅⚠️🔴

⚠️ ATENÇÃO DA DIREÇÃO
[itens críticos que precisam de decisão ou recurso]

🎯 PLANO DE AÇÃO (próximo mês)
• [indicador]: [ação concreta] — responsável: [nome] — prazo: [data]

🔗 Dashboard ao vivo: [link do Painel de Indicadores no Drive]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

3. Pergunte: "Quer enviar este relatório por e-mail para a direção?"

---

## MODO: SETUP-PLANILHAS

### Processo

1. Verifique/crie a pasta "Hubb — Controles Operacionais/Qualidade e Indicadores" no Drive.

2. Crie cada planilha:

**Painel de Indicadores (principal):**
`Mês/Ano | Taxa Quedas | Prev. LPP | Cob. Vacinal Gripe | Cob. Vacinal Pneumo | Taxa Internação | NPS Famílias | Taxa Treinamentos | Conformidade | Observação`

**Registro de Auditorias:**
`Data | Tipo (Rotina/Vigilância/Interna) | Área Auditada | Conformes | Pendentes | Críticos | Responsável | Prazo Resolução | Status`

**Pesquisa de Satisfação de Famílias:**
`Semestre | Ano | N. Hóspedes | N. Famílias Respondentes | % Resposta | Promotores (%) | Neutros (%) | Detratores (%) | NPS | Principal Elogio | Principal Crítica | Ação`

**Controle de Treinamentos:**
`Mês/Ano | Treinamento | Carga Horária | Programados | Realizados | % Conclusão | Responsável | Observação`

3. Na planilha Painel de Indicadores, pré-configure as fórmulas de alerta (formatação condicional): vermelho se acima do alerta, amarelo se entre meta e alerta, verde se dentro da meta.

4. Retorne links e oriente registrar os IDs nesta skill.
