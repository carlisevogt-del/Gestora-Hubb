# Roteiro da Sessão de Implantação

Este arquivo é para **você, consultora**, usar durante a sessão presencial ou remota com a cliente.

**Tempo total estimado:** 2h a 2h30  
**O que precisa estar pronto antes:** ver seção "Preparação"

---

## Preparação (fazer antes da sessão)

### No computador da cliente (confirmar com antecedência)
- [ ] Claude Desktop instalado e funcionando
- [ ] Conta no Notion criada e acessível
- [ ] Notion MCP conectado ao Claude Desktop
- [ ] Google Calendar MCP conectado ao Claude Desktop
- [ ] Gmail MCP conectado (para envio de relatórios)
- [ ] Git instalado
- [ ] Google Drive acessível (conta da cliente)
- [ ] Acesso ao e-mail da diretora/supervisora (para compartilhar dashboard)

### Você precisa ter em mãos
- [ ] Link do repositório: `https://github.com/anialquimiadigital-creator/gestora-hubb`
- [ ] A lista completa das 80 tarefas (está no guia 03)
- [ ] Nome completo da gestora
- [ ] Nome da unidade (Hubb)
- [ ] E-mail ou nome da diretora para o dashboard

---

## Bloco 1 — Instalação (15 min)

### O que fazer
Abra o terminal no computador da cliente e execute:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/anialquimiadigital-creator/gestora-hubb.git ~/.claude/skills/gestora-hubb
```

**Verificar:**
```bash
ls ~/.claude/skills/gestora-hubb
```
Deve aparecer: `README.md   guia   skill.md`

Reinicie o Claude Desktop.

**Teste rápido:** no Claude, digite `/gestora-hubb` e veja se responde.

**Se der erro:** ver `guia/01-instalacao.md` seção "Problemas comuns".

---

## Bloco 2 — Setup do Notion (20 min)

### O que fazer
No Claude Desktop, diga:
```
gestora-hubb setup
```

**Perguntas que o Claude vai fazer — respostas prontas:**
- Nome da gestora: `[nome dela]`
- Nome da unidade: `Hubb`
- E-mail da diretora: `[e-mail da supervisora]`

**Enquanto o Claude cria os bancos:**
- Acompanhe no Notion — vai aparecer a estrutura sendo criada
- Pode levar 2 a 3 minutos

**Ao final, anotar os IDs:**
Quando o Claude mostrar os links dos bancos criados, copie os IDs e abra o arquivo `skill.md` para preencher a seção **IDs do Workspace**:

```bash
nano ~/.claude/skills/gestora-hubb/skill.md
```
(ou abra com qualquer editor de texto — Bloco de Notas, VSCode, etc.)

Role até o final e preencha a tabela com os IDs.

**Verificar no Notion:**
- [ ] Banco Tarefas existe com todas as colunas (inclusive Tipo e Recorrência)
- [ ] Banco Projetos existe
- [ ] Banco Ideias existe
- [ ] Banco Histórico Semanal existe
- [ ] Workspace pessoal criado com os 4 quadrantes
- [ ] Dashboard criado

---

## Bloco 3 — Captura das Tarefas (30 min)

### O que fazer
No Claude Desktop, cole o comando de captura com todas as tarefas (ver `guia/03-capturar-tarefas.md` — a lista está pronta para copiar e colar).

**Enquanto o Claude classifica:**
- Revise com a cliente se as classificações fazem sentido
- Pergunte: "Tem alguma tarefa que você acha que está no quadrante errado?"

**Para as implantações** (CIPA, SAE, Gerifácil, etc.):
- Quando o Claude perguntar "quer quebrar em etapas?", responda **sim** para as principais
- Principais para detalhar agora:
  - Implantar SAE 100%
  - Aplicar 100% Gerifácil
  - Implantar CIPA
  - Implantar passagem de plantão

**Verificar no Notion após a captura:**
- [ ] Tarefas aparecem nos quadrantes corretos
- [ ] As implantações estão no banco Projetos com próximos passos
- [ ] O workspace mostra a grade 2×2 preenchida

---

## Bloco 4 — Teste do Ritual Matinal (10 min)

### O que fazer
Com as tarefas cadastradas, teste o modo morning:
```
bom dia
```

O Claude vai mostrar a agenda (se houver eventos no Google Calendar) e sugerir os Top 3 do dia.

**Pergunte à cliente:**
- "Faz sentido essas 3 prioridades para hoje?"
- "Trocaria alguma?"

Confirme os Top 3 para o Claude marcar no Notion.

---

## Bloco 5 — Criar as Planilhas no Drive (30 min)

### O que fazer
Abra o Google Drive da cliente e crie a pasta **"Hubb — Controles Operacionais"** com as subpastas:
- RH e Pessoas
- Operacional e Suprimentos
- Clínica e Enfermagem
- Qualidade e Indicadores
- Conformidade Regulatória

**Prioridade na sessão — criar apenas as mais urgentes:**

| Planilha | Por quê é urgente |
|---|---|
| Controle Diário de Insumos (fraldas) | Uso diário da equipe |
| Banco de Horas | Impacto direto na equipe |
| Controle de Quedas e Lesões | Exigência legal e segurança |
| Planilha de Recusa de Medicação | Exigência legal |
| Controle de Vacinas | Saúde dos hóspedes |

As demais planilhas podem ser criadas nas semanas seguintes conforme a rotina da gestora pedir.

**Para cada planilha criada:**
1. Criar no Drive com as colunas do `guia/04-planilhas-drive.md`
2. Copiar o link
3. Abrir a tarefa correspondente no Notion
4. Colar o link no campo Notas

---

## Bloco 6 — Compartilhar Dashboard com a Direção (5 min)

### O que fazer
1. Abra o Dashboard no Notion (link gerado no setup)
2. Clique em **Share** → **Copy link**
3. Envie para a diretora por WhatsApp ou e-mail

**Diga para a cliente:**
> "Você pode enviar esse link para a sua diretora agora. Ela vai poder ver em tempo real todas as suas tarefas organizadas por prioridade."

---

## Bloco 7 — Treino de Uso (10 min)

Deixe a cliente digitar sozinha os comandos abaixo enquanto você observa:

```
bom dia
```
```
captura: preciso marcar reunião com a equipe de enfermagem na próxima segunda
```
```
fechando o dia
```

**Objetivo:** a cliente sair da sessão sabendo digitar os 3 comandos principais sem ajuda.

---

## Checklist Final da Sessão

Antes de encerrar, confirme:

- [ ] Skill instalada e funcionando (`/gestora-hubb` responde)
- [ ] Estrutura Notion criada (4 bancos + workspace + dashboard)
- [ ] IDs registrados no `skill.md`
- [ ] 80 tarefas capturadas e classificadas no Notion
- [ ] Implantações principais no banco Projetos com próximos passos
- [ ] Pelo menos 5 planilhas criadas no Drive e vinculadas ao Notion
- [ ] Dashboard compartilhado com a direção
- [ ] Cliente sabe usar: `bom dia`, `captura:`, `fechando o dia`
- [ ] Cliente sabe onde fica o Workspace pessoal no Notion

---

## Pós-sessão — O que orientar a cliente

### Primeira semana
- Usar **`bom dia`** toda manhã
- Usar **`fechando o dia`** todo fim de expediente
- Quando surgir tarefa nova: **`adiciona tarefa:`**

### Na sexta-feira da primeira semana
- Rodar o primeiro **`relatório semanal`** junto com ela (pode ser por vídeo)
- Verificar se os IDs do Histórico estão funcionando

### Após 2 semanas
- Completar a criação das planilhas restantes do Drive
- Revisitar a classificação das tarefas (alguma coisa no quadrante errado?)
- Avaliar se faz sentido avançar para as sub-skills (`gestora-hubb:rh`, `gestora-hubb:operacional`, etc.)

---

## Contatos de Suporte

Problemas com a skill → abra uma issue no repositório:  
`https://github.com/anialquimiadigital-creator/gestora-hubb/issues`
