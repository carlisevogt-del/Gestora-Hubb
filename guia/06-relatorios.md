# Passo 6 — Relatórios

## Tipos de relatório disponíveis

| Relatório | Comando | Para quem | Quando |
|-----------|---------|-----------|--------|
| Semanal pessoal | `relatório semanal` | Para a própria gestora | Toda sexta |
| Gerencial executivo | `relatório gerencial` | Para a diretora/supervisão | Quinzenal ou mensal |

---

## Relatório Semanal

**Comando:**
```
relatório semanal
```

**O que inclui:**
- Destaque da semana (entrega mais importante)
- Tarefas concluídas
- Implantações em andamento
- Tarefas atrasadas
- Foco da próxima semana
- Métricas (taxa de conclusão, Q1 pendentes, etc.)

**O que acontece automaticamente:**
- As métricas são salvas no Histórico Semanal no Notion
- O Claude pergunta se quer enviar por e-mail para a direção

---

## Relatório Gerencial (para a Direção)

**Comando:**
```
relatório gerencial
```

**O que inclui:**
- Snapshot atual (quantas tarefas abertas, em andamento, taxa de conclusão)
- Tabela de evolução das últimas semanas (tendência)
- Carga de trabalho por área (Clínica, RH, Operacional, etc.)
- Implantações ativas com % de progresso
- Alertas (Q1 parados há mais de 3 dias, prazos vencidos)
- Link do Dashboard ao vivo no Notion

**Opções de envio:**
O Claude oferece 3 opções após gerar:
1. Enviar por e-mail para a diretora (via Gmail)
2. Compartilhar o link do Dashboard ao vivo
3. Só visualizar no Claude

---

## Histórico de Métricas

O banco **Histórico Semanal** no Notion guarda automaticamente, toda vez que o relatório semanal é gerado:
- Semana de referência
- Número de tarefas concluídas
- Taxa de conclusão %
- Q1 pendentes
- Projetos ativos

Isso permite ver a evolução ao longo do tempo e comparar semanas.

---

## Dashboard ao vivo para a Direção

O **Dashboard** no Notion é uma página que mostra em tempo real:
- Q1 (urgente + importante)
- Q2 (importante, não urgente)
- Q3 (delegar)
- Q4 (eliminar)

Para compartilhar com a diretora:
1. Abra o Dashboard no Notion
2. Clique em **Share** (canto superior direito)
3. Clique em **Copy link**
4. Envie o link — a diretora pode abrir no navegador sem precisar ter conta Notion (se configurado como público)

---

## Próximas funcionalidades (em desenvolvimento)

As skills abaixo serão criadas em fases futuras para integrar os dados das planilhas do Google Drive:

| Skill futura | O que vai fazer |
|---|---|
| `gestora-hubb:rh` | Ler banco de horas, alertar sobre vencimento de exames, revisar ponto |
| `gestora-hubb:operacional` | Verificar estoque de insumos, gerar pedido de compras automático |
| `gestora-hubb:indicadores` | Consolidar indicadores de qualidade e gerar gráficos |
| `gestora-hubb:clinica` | Registrar quedas, controlar vacinas, monitorar SAE |

Essas skills serão adicionadas a este repositório conforme forem desenvolvidas.
