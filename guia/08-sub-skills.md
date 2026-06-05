# Sub-Skills por Área — Quando Usar e Como Criar

Este guia explica quando adicionar uma sub-skill ao sistema e como fazer isso.

---

## O que são sub-skills?

A skill principal (`gestora-hubb`) gerencia **tarefas, projetos e agenda**. Ela organiza tudo na Matriz de Eisenhower no Notion.

As sub-skills gerenciam **planilhas específicas de cada área** — registros, controles operacionais, indicadores e relatórios que vão além de uma simples tarefa.

| Skill | Para que serve |
|---|---|
| `/gestora-hubb` | Organizar o dia, capturar tarefas, ver prioridades, relatório semanal |
| `/gestora-hubb:rh` | Banco de horas, espelho de ponto, avaliações de desempenho |
| `/gestora-hubb:clinica` | Quedas, LPP, medicação recusada, vacinas, admissões |
| `/gestora-hubb:operacional` | Controle de insumos, pedidos de compra, estoque, manutenção |
| `/gestora-hubb:indicadores` | Indicadores de qualidade, conformidade, relatório para direção |

---

## Quando criar uma sub-skill?

Crie uma nova sub-skill quando você tiver **planilhas que precisam ser atualizadas com frequência** e quiser usar o Claude para:

- Registrar dados rapidamente (sem precisar abrir a planilha)
- Gerar relatórios automáticos com os dados da planilha
- Receber alertas quando algum número estiver crítico
- Criar a estrutura da planilha com as colunas certas

**Não precisa de sub-skill** quando a tarefa é simples e pode ser capturada com `/gestora-hubb` normalmente.

---

## Sub-skills disponíveis neste repositório

### `/gestora-hubb:rh` — RH e Pessoas
**Instale quando:** a gestora começar a usar banco de horas, fechar espelho de ponto mensalmente ou fazer avaliações de desempenho regularmente.

Planilhas: Banco de Horas · Espelho de Ponto · Avaliações de Desempenho · Pesquisa de Clima

### `/gestora-hubb:clinica` — Clínica e Enfermagem
**Instale quando:** precisar registrar ocorrências clínicas (quedas, LPP, medicação recusada) de forma rastreável para exigências legais.

Planilhas: Controle de Quedas · Recusa de Medicação · Controle de Vacinas · LPP · Admissão e Alta

### `/gestora-hubb:operacional` — Operacional e Suprimentos
**Instale quando:** o controle de fraldas e insumos for diário e a gestora precisar gerar pedidos de compra com frequência.

Planilhas: Controle Diário de Insumos · Pedidos de Compra · Controle de Estoque · Manutenção

### `/gestora-hubb:indicadores` — Qualidade e Indicadores
**Instale quando:** a direção começar a pedir relatórios de qualidade ou a ILPI precisar monitorar indicadores para acreditação ou vigilância sanitária.

Planilhas: Painel de Indicadores · Registro de Auditorias · Pesquisa de Satisfação · Controle de Treinamentos

---

## Como instalar uma sub-skill

Abra o terminal no computador da gestora e execute:

```bash
# A pasta já existe se você instalou a skill principal.
# Basta confirmar:
ls ~/.claude/skills/gestora-hubb

# Para instalar UMA sub-skill específica (exemplo: rh):
# Nada a fazer — já está dentro da pasta clonada!
# As sub-skills são instaladas junto com a skill principal.
```

Se você clonou o repositório completo durante a instalação (`git clone`), todas as sub-skills já estão disponíveis. Basta reiniciar o Claude Desktop e usar o comando.

**Para atualizar** (buscar novas sub-skills adicionadas ao repositório):
```bash
cd ~/.claude/skills/gestora-hubb && git pull
```

---

## Como criar uma nova sub-skill (para uma área que não existe ainda)

Use a sub-skill `gestora-hubb:padrao`. Ela faz a entrevista e gera o arquivo automaticamente.

No Claude, diga:
```
gestora-hubb:padrao criar sub-skill de [nome da área]
```

Ela vai perguntar sobre as planilhas, os comandos do dia a dia e os relatórios — e gerar o arquivo `skill.md` pronto para usar.

---

## Sequência recomendada de implantação

Não instale tudo de uma vez. Siga esta ordem conforme a gestora for se adaptando:

```
Semana 1-2: só /gestora-hubb
  → A gestora aprende o ritual diário (bom dia / captura / fechando o dia)

Semana 3-4: + /gestora-hubb:clinica
  → Registros de ocorrências são obrigatórios por lei — prioridade

Mês 2: + /gestora-hubb:operacional
  → Controle de insumos se torna rotina diária

Mês 2-3: + /gestora-hubb:rh
  → Fechamento de ponto e banco de horas estabilizam

Mês 3+: + /gestora-hubb:indicadores
  → Quando a direção começar a pedir relatórios de qualidade
```

---

## Após instalar cada sub-skill: setup-planilhas

Cada sub-skill tem um modo `setup-planilhas` que cria automaticamente as planilhas no Google Drive com as colunas certas.

Use assim:
```
setup-planilhas de RH
```
ou
```
gestora-hubb:rh setup-planilhas
```

Após criar, copie os IDs das planilhas (parte da URL do Drive após `/d/`) e registre na seção "IDs do Google Drive" dentro de cada arquivo `skill.md`.
