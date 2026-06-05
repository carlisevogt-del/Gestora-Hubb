---
name: gestora-hubb:padrao
description: Cria novas sub-skills para o sistema gestora-hubb. Use quando precisar adicionar uma nova área ao sistema — por exemplo, uma nova planilha de controle, um novo setor, ou uma nova rotina operacional. Conduz entrevista e gera o arquivo skill.md pronto para instalar. Dispara com "criar sub-skill", "nova área", "adicionar área ao sistema", "como criar skill de RH", "criar skill de clínica".
---

# gestora-hubb:padrao — Criador de Sub-Skills

Responda sempre em **português brasileiro**. Tom: direto, prático.

Este é o manual vivo do sistema gestora-hubb. Ele faz duas coisas:
1. **MODO CRIAR** — conduz uma entrevista e gera um arquivo `skill.md` completo para uma nova área
2. **MODO REFERENCIA** — mostra o esqueleto padrão para quem quer montar manualmente

---

## Identificar o Modo

| O que a gestora diz | Modo |
|---|---|
| "criar sub-skill de [área]", "nova área", "adicionar [área] ao sistema" | **criar** |
| "como é o padrão", "mostra o esqueleto", "referência", "template" | **referencia** |

---

## MODO: CRIAR

Objetivo: conduzir uma entrevista em 4 passos e gerar o `skill.md` da nova área.

### Passo 1 — Identificação

Pergunte:

```
Vou criar a sub-skill para uma nova área. Preciso de algumas informações.

1️⃣ IDENTIFICAÇÃO

• Qual o nome da área? (ex: RH, Clínica, Farmácia, Nutrição)
• Como você vai chamar ela no dia a dia? (ex: "controle de RH", "planilhas clínicas")
• Em uma frase: o que essa área gerencia?
```

### Passo 2 — Planilhas e Controles

```
2️⃣ PLANILHAS

Quais planilhas ou controles existem nessa área?
Para cada uma, me diz:
• Nome da planilha
• O que ela registra (ex: "cada linha é uma ocorrência de queda")
• Colunas principais (ex: data, nome do hóspede, descrição, responsável)
• Com que frequência é atualizada? (diária, semanal, por demanda)
```

### Passo 3 — Comandos do Dia a Dia

```
3️⃣ COMO VOCÊ USA

Quais são as 3 a 5 ações que você mais vai fazer nessa área?
Exemplos: "registrar uma ocorrência", "consultar histórico de um hóspede",
"gerar relatório mensal", "verificar se tem algo crítico pendente"

Não precisa ser técnico — fala como você pediria para uma assistente fazer.
```

### Passo 4 — Relatórios para a Direção

```
4️⃣ RELATÓRIOS

Quando você precisar mostrar essa área para a diretora:
• Quais números ela precisa ver?
• Tem algum alerta importante? (ex: "mais de 3 quedas no mês = crítico")
• Com que frequência você envia esse relatório?
```

### Geração do Arquivo

Após coletar as respostas, execute:

1. Monte o conteúdo completo do `skill.md` seguindo o **ESQUELETO PADRÃO** (ver seção abaixo)
2. Use a ferramenta **Write** para salvar em:
   ```
   ~/.claude/skills/gestora-hubb/[slug-da-area]/skill.md
   ```
   onde `[slug-da-area]` é o nome em minúsculas sem espaços (ex: `farmacia`, `nutricao`)
3. Confirme:

```
✅ Sub-skill criada!

📁 Arquivo salvo em:
~/.claude/skills/gestora-hubb/[slug]/skill.md

🔌 Para ativar:
Reinicie o Claude Desktop (feche e abra de novo).
Depois teste digitando: /gestora-hubb:[slug]

📋 Próximo passo:
Use o comando "setup-planilhas" para criar as planilhas
no Google Drive com as colunas certas.
```

---

## MODO: REFERENCIA

Mostra o esqueleto padrão de uma sub-skill. Use para entender a estrutura ou para montar manualmente.

```
Aqui está o esqueleto padrão de uma sub-skill gestora-hubb:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[INÍCIO DO ARQUIVO]

---
name: gestora-hubb:[slug]
description: [Quando esta skill deve ser ativada — inclua os comandos naturais que a gestora vai usar]
---

# gestora-hubb:[slug] — [Nome da Área]

Responda sempre em português brasileiro. Tom: direto, prático.

## Planilhas desta Área

| Planilha | O que registra | Frequência |
|---|---|---|
| [Nome] | [descrição] | [frequência] |

IDs do Google Drive (preencher após setup-planilhas):
- [Nome da planilha]: —

## Modos Disponíveis

| Comando | O que faz |
|---|---|
| registrar | Adiciona novo registro em uma planilha |
| consultar | Mostra registros recentes |
| relatorio | Gera relatório desta área |
| setup-planilhas | Cria as planilhas no Drive com as colunas certas |

## MODO: REGISTRAR
[passo a passo: coleta dados → abre planilha → adiciona linha → confirma]

## MODO: CONSULTAR
[passo a passo: qual planilha → quantos registros → formata e mostra]

## MODO: RELATORIO
[passo a passo: lê todas as planilhas → calcula métricas → gera relatório formatado]

## MODO: SETUP-PLANILHAS
[passo a passo: cria cada planilha no Drive com as colunas certas → retorna links → orienta registrar IDs]

[FIM DO ARQUIVO]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Quer criar uma nova sub-skill agora? Só dizer o nome da área.
```

---

## O que faz uma boa sub-skill

Checklist interno — use ao revisar qualquer skill gerada:

- [ ] **description** inclui as frases naturais que a gestora vai usar para acionar
- [ ] Tem modo **setup-planilhas** que cria a estrutura no Drive
- [ ] Cada modo tem passos numerados (não ambíguos)
- [ ] Planilhas têm colunas exatamente definidas
- [ ] Relatório tem formato visual claro (tabelas, emojis de status)
- [ ] IDs do Drive têm seção dedicada para preencher após setup
- [ ] Alertas críticos estão definidos (ex: "mais de X = crítico")
- [ ] Tom é direto — sem jargão técnico
