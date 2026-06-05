# Visão Geral do Sistema

## O que é este sistema

Este sistema usa o **Claude** (inteligência artificial) junto com o **Notion** e o **Google Calendar** para ajudar a gestora da Hubb a organizar todas as suas tarefas, acompanhar implantações e gerar relatórios para a direção.

## Como funciona na prática

A gestora abre o Claude no computador e digita comandos simples como:
- `"bom dia"` → Claude mostra a agenda do dia e as 3 prioridades
- `"captura: [lista de coisas]"` → Claude organiza tudo automaticamente no Notion
- `"fechando o dia"` → Claude registra o que foi feito
- `"relatório gerencial"` → Claude gera relatório para a diretora

## Estrutura do sistema

```
CLAUDE (cérebro)
    ↓
NOTION (onde ficam as tarefas, projetos, histórico)
    ↓
GOOGLE CALENDAR (onde ficam os compromissos com horário)
    ↓
GOOGLE DRIVE (onde ficam as planilhas de controle)
```

## As 4 fases de implantação

| Fase | O que fazer | Onde |
|------|------------|------|
| **1. Instalação** | Instalar a skill no computador da cliente | Terminal / Claude Desktop |
| **2. Setup Notion** | Criar os bancos de dados no Notion | Claude + Notion |
| **3. Captura de tarefas** | Inserir as 80 tarefas no sistema | Claude + Notion |
| **4. Planilhas de controle** | Criar as planilhas no Google Drive | Google Drive |

## Arquivos deste guia

- `01-instalacao.md` — Como instalar no computador da cliente
- `02-setup-notion.md` — Como criar a estrutura no Notion
- `03-capturar-tarefas.md` — Como inserir as tarefas
- `04-planilhas-drive.md` — Quais planilhas criar e como
- `05-uso-diario.md` — Comandos do dia a dia
- `06-relatorios.md` — Como gerar relatórios

**Siga os arquivos na ordem numerada.**
