# Token Economy Auditor

Skill para auditoria de aplicações de IA e sistemas agênticos com foco em **economia de tokens**, otimização de janela de contexto e redução de custos de LLM, baseada na especificação [validador-agentes-producao.md](./validador-agentes-producao.md).

## Estrutura

```text
.agents/skills/token-economy-auditor/
├── SKILL.md
└── references/
    ├── audit-checklist.md
    └── report-template.md
```

## Como reutilizar em outros projetos

### Por projeto (workspace)
Copie a pasta `.agents/skills/token-economy-auditor` para o diretório `.agents/skills/` do repositório que deseja auditar:

```bash
mkdir -p .agents/skills
cp -r /caminho/para/skill-performance-token-avaliator/.agents/skills/token-economy-auditor .agents/skills/
```

### Global (todos os projetos na máquina)
Copie para o diretório global de skills:

```bash
mkdir -p ~/.gemini/config/skills
cp -r /caminho/para/skill-performance-token-avaliator/.agents/skills/token-economy-auditor ~/.gemini/config/skills/
```

## Uso

Com a skill instalada, solicite ao agente:

> *"Audite esta aplicação para identificar onde podemos economizar tokens."*
