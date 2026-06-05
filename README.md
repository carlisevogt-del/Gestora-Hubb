# gestora-hubb

Skill Claude Code para Gestora de ILPI (Instituição de Longa Permanência para Idosos).

Sistema de produtividade com Matriz de Eisenhower integrado ao Notion e Google Calendar, calibrado para o contexto assistencial e de gestão de uma ILPI.

## O que esta skill faz

- Organiza tarefas clínicas, de RH, operacionais e de conformidade com a Matriz de Eisenhower
- Ritual matinal com Top 3 do dia e agenda do Google Calendar
- Captura de demandas (tarefas, eventos, projetos, ideias)
- Fechamento diário com taxa de conclusão
- Relatório semanal com histórico de métricas
- Relatório gerencial para a direção da ILPI

## Instalação

### Na máquina da gestora (Claude Desktop / Claude Code)

1. Crie a pasta da skill:
```bash
mkdir -p ~/.claude/skills/gestora-hubb
```

2. Baixe o arquivo da skill:
```bash
curl -o ~/.claude/skills/gestora-hubb/skill.md \
  https://raw.githubusercontent.com/anialquimiadigital-creator/gestora-hubb/main/skill.md
```

Ou clone o repositório completo:
```bash
git clone https://github.com/anialquimiadigital-creator/gestora-hubb.git \
  ~/.claude/skills/gestora-hubb
```

3. Reinicie o Claude Desktop (ou recarregue as skills).

4. A skill estará disponível como `/gestora-hubb`.

## Primeiro uso — Setup

Na primeira vez, diga ao Claude:

> "gestora-hubb setup"

A skill vai:
1. Perguntar nome da gestora e da unidade
2. Criar os bancos no Notion (Tarefas, Projetos, Ideias, Histórico)
3. Criar o workspace pessoal e o dashboard para a direção
4. Gerar os IDs — anote-os em `ids.md` (ver abaixo)

## Após o setup — registrar IDs

Edite o arquivo `skill.md` na seção **IDs do Workspace** e preencha com os IDs gerados pelo setup. Isso permite que os modos de relatório funcionem corretamente.

## Uso diário

| Comando | O que faz |
|---|---|
| `bom dia` | Ritual matinal — agenda + Top 3 |
| `captura: [lista]` | Classifica e salva tudo no Notion |
| `fechando o dia` | Registra o que foi feito |
| `relatório semanal` | Gera relatório + salva histórico |
| `relatório gerencial` | Relatório executivo para a direção |

## Pré-requisitos

- Claude Desktop ou Claude Code instalado
- Notion MCP configurado e conectado ao workspace da gestora
- Google Calendar MCP configurado
- Gmail MCP configurado (opcional — apenas para envio de relatórios)

## Sub-skills por área

Além da skill principal, o sistema tem sub-skills para cada área operacional da ILPI. Cada uma gerencia as planilhas do Google Drive da sua área.

| Sub-skill | Comando | Quando instalar |
|---|---|---|
| RH e Pessoas | `/gestora-hubb:rh` | Semana 3–4 |
| Clínica e Enfermagem | `/gestora-hubb:clinica` | Semana 3–4 (prioridade legal) |
| Operacional e Suprimentos | `/gestora-hubb:operacional` | Mês 2 |
| Qualidade e Indicadores | `/gestora-hubb:indicadores` | Mês 3+ |
| Criar nova área | `/gestora-hubb:padrao` | Quando precisar de uma nova área |

Como as sub-skills são instaladas junto com o clone do repositório, basta reiniciar o Claude Desktop após o `git clone` e elas já estarão disponíveis.

Para criar uma sub-skill de uma área que não existe ainda, use:
```
gestora-hubb:padrao criar sub-skill de [nome da área]
```

Veja o guia completo em `guia/08-sub-skills.md`.

## Estrutura do repositório

```
gestora-hubb/
├── skill.md              ← /gestora-hubb — skill principal (tarefas, agenda, relatórios)
├── README.md             ← este arquivo
├── padrao/
│   └── skill.md          ← /gestora-hubb:padrao — cria novas sub-skills
├── rh/
│   └── skill.md          ← /gestora-hubb:rh — banco de horas, ponto, avaliações
├── clinica/
│   └── skill.md          ← /gestora-hubb:clinica — quedas, LPP, vacinas, medicação
├── operacional/
│   └── skill.md          ← /gestora-hubb:operacional — insumos, compras, estoque
├── indicadores/
│   └── skill.md          ← /gestora-hubb:indicadores — qualidade, conformidade, dashboard
├── guia/                 ← documentação passo a passo (para a consultora e a cliente)
│   ├── 00-visao-geral.md
│   ├── 01-instalacao.md
│   ├── 02-setup-notion.md
│   ├── 03-capturar-tarefas.md
│   ├── 04-planilhas-drive.md
│   ├── 05-uso-diario.md
│   ├── 06-relatorios.md
│   ├── 07-roteiro-implantacao.md
│   └── 08-sub-skills.md  ← quando e como usar sub-skills
└── evals/                ← testes da skill (em desenvolvimento)
```
