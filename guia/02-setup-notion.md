# Passo 2 — Setup: Criar a Estrutura no Notion

## O que vai ser criado

Ao rodar o setup, o Claude vai criar automaticamente no Notion:

| O que cria | Para que serve |
|-----------|---------------|
| 📋 Banco **Tarefas** | Onde ficam todas as tarefas organizadas por quadrante |
| 📁 Banco **Projetos** | Onde ficam as implantações (SAE, CIPA, Gerifácil, etc.) |
| 💡 Banco **Ideias e Melhorias** | Para capturar ideias sem perder |
| 📈 Banco **Histórico Semanal** | Salva métricas toda semana automaticamente |
| 🗂️ Página **Workspace** | Hub pessoal da gestora — abre todo dia |
| 📊 Página **Dashboard** | Página para compartilhar com a direção |

---

## Como rodar o setup

1. Abra o **Claude Desktop**
2. Digite exatamente:
```
gestora-hubb setup
```

3. O Claude vai perguntar:
   - **"Qual é o seu nome?"** → Digite o nome da gestora (ex: Ana)
   - **"Qual é o nome da unidade?"** → Digite: Hubb
   - **"Qual é o e-mail ou nome da diretora?"** → Digite o e-mail ou nome da supervisora

4. O Claude vai criar tudo automaticamente. Aguarde — pode levar 2 a 3 minutos.

5. No final, o Claude vai mostrar os **links** de cada banco criado, assim:
```
✅ Seu sistema está pronto!

📋 Tarefas:     https://notion.so/...
📁 Projetos:    https://notion.so/...
💡 Ideias:      https://notion.so/...
📈 Histórico:   https://notion.so/...
🗂️ Workspace:   https://notion.so/...  ← abrir todo dia
📊 Dashboard:   https://notion.so/...  ← compartilhar com a direção
```

---

## IMPORTANTE: Salvar os IDs

Depois que o setup terminar, você precisa **anotar os IDs** dos bancos criados.

### O que são os IDs?

São os códigos internos que o Claude usa para encontrar os bancos no Notion. Parecem com isso:
```
collection://42098229-6bab-4af6-a004-25838f47fd76
```

### Como obter os IDs

O Claude vai mostrar os IDs no final do setup. Se não mostrar, diga:
```
quais são os IDs dos bancos que você criou?
```

### Onde salvar os IDs

Abra o arquivo `~/.claude/skills/gestora-hubb/skill.md` no computador, role até o final, e preencha a seção **IDs do Workspace**:

```
| 📋 Tarefas          | https://notion.so/[link] | collection://[id] |
| 📁 Projetos         | https://notion.so/[link] | collection://[id] |
| 💡 Ideias           | https://notion.so/[link] | collection://[id] |
| 📈 Histórico Semanal| https://notion.so/[link] | collection://[id] |
| 📊 Dashboard        | https://notion.so/[link] | —                 |
```

> ⚠️ Sem isso, os relatórios semanais não vão funcionar corretamente.

---

## Compartilhar o Dashboard com a Direção

1. Abra o link do **Dashboard** no Notion
2. Clique em **Share** (canto superior direito)
3. Clique em **Copy link**
4. Envie o link para a diretora/supervisora

O dashboard atualiza automaticamente conforme as tarefas são registradas.

---

## Próximo passo

Com a estrutura criada no Notion, vá para o arquivo `03-capturar-tarefas.md`.
