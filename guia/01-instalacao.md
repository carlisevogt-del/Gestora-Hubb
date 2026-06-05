# Passo 1 — Instalação no Computador da Cliente

## Pré-requisitos (o que precisa estar instalado antes)

Antes de instalar a skill, confirme que a cliente tem:

- [ ] **Claude Desktop** instalado — baixar em: https://claude.ai/download
- [ ] **Conta no Notion** criada — criar em: https://notion.so
- [ ] **Notion MCP** configurado no Claude Desktop (ver abaixo)
- [ ] **Google Calendar MCP** configurado no Claude Desktop (ver abaixo)
- [ ] **Git** instalado no computador

---

## Como verificar se o Notion MCP está configurado

1. Abra o Claude Desktop
2. Clique no ícone de **configurações** (engrenagem ou menu)
3. Procure por "MCP" ou "Integrações"
4. Deve aparecer "Notion" na lista de integrações ativas

> Se não aparecer, entre em contato — o MCP precisa ser configurado antes de continuar.

---

## Instalando a skill

Abra o **Terminal** no computador da cliente e execute os comandos abaixo **um por vez**:

### Passo 1.1 — Criar a pasta de skills (se não existir)
```bash
mkdir -p ~/.claude/skills
```

### Passo 1.2 — Baixar a skill
```bash
git clone https://github.com/anialquimiadigital-creator/gestora-hubb.git ~/.claude/skills/gestora-hubb
```

### Passo 1.3 — Verificar se deu certo
```bash
ls ~/.claude/skills/gestora-hubb
```

Deve aparecer:
```
README.md   guia   skill.md
```

### Passo 1.4 — Reiniciar o Claude Desktop

Feche o Claude Desktop completamente e abra novamente.

---

## Verificando se a skill foi instalada

Abra o Claude Desktop e digite:
```
/gestora-hubb
```

Se aparecer uma resposta do Claude sobre o sistema de gestão da Hubb ILPI, a instalação foi bem-sucedida.

---

## Atualizando a skill no futuro

Quando houver atualizações, execute no terminal:
```bash
cd ~/.claude/skills/gestora-hubb && git pull
```

---

## Problemas comuns

**"Command not found: git"**
→ Git não está instalado. Baixe em: https://git-scm.com/downloads

**"Permission denied"**
→ Tente adicionar `sudo` antes do comando

**A skill não aparece no Claude**
→ Verifique se o arquivo está em `~/.claude/skills/gestora-hubb/skill.md` (nome exato)
→ Reinicie o Claude Desktop

---

## Próximo passo

Com a skill instalada, vá para o arquivo `02-setup-notion.md`.
