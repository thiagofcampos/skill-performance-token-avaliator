---
name: token-economy-auditor
description: >-
  Audita aplicações de IA e sistemas agênticos para identificar desperdícios de
  tokens, gargalos de janela de contexto e oportunidades de redução de custo em
  prompts, schemas de ferramentas, histórico de memória, raciocínio estendido,
  mídia multimodal e chamadas em lote. Use quando o usuário pedir para auditar
  uma aplicação visando economia de tokens, otimização de contexto ou redução de
  custos de LLM. Não use para tarefas genéricas sem componentes de IA/LLM.
---

# Auditoria de Economia de Tokens em Aplicações de IA

Esta skill conduz uma auditoria estruturada no código-fonte de uma aplicação de IA para localizar onde tokens estão sendo desperdiçados e propor correções concretas, ordenadas por impacto.

## Fluxo de Auditoria

### 1. Mapeamento Inicial da Aplicação

Antes de auditar detalhes, mapeie os pontos de integração com LLMs no repositório (usando buscas como `rg` / `grep` por SDKs, `system`, `tools`, `messages`, `thinking`, `image`, `batch`):

1. **Arquitetura e Orquestração**: Identifique loops autônomos (`while`, agentes, subagentes) versus fluxos determinísticos.
2. **Prompts e Ferramentas**: Localize prompts de sistema estáticos, definições de `tools`/schemas JSON e servidores MCP conectados.
3. **Gestão de Contexto e Memória**: Localize como o histórico de mensagens e retornos de ferramentas são acumulados, podados ou persistidos entre turnos e sessões.
4. **Raciocínio e Streaming**: Verifique configurações de `thinking` / `reasoning_effort` e tratamento de stream.
5. **Multimodal e Lotes**: Verifique envio de imagens/PDFs (resolução, base64, URL, Files API) e loops de chamadas síncronas.

### 2. Inspeção pelas 5 Camadas de Economia

Avalie cada subsistema encontrado contra os critérios detalhados em [audit-checklist.md](./references/audit-checklist.md):

1. **Arquitetura (Workflow vs. Agente)**: Há loops agênticos onde um fluxo programático determinístico resolveria sem múltiplas rodadas de raciocínio? Prompts especializados estão sendo injetados estaticamente em toda conversa em vez de carregados sob demanda?
2. **Camada 1 — Schemas e Catálogo de Ferramentas**: Há excesso de ferramentas/MCPs ativos simultaneamente? Descrições vagas ou falta de regras negativas ("quando NÃO usar") estão causando chamadas erradas e retentativas? Faltam schemas estritos (`strict` / JSON Schema) gerando erros de formato e re-execuções?
3. **Camada 2 — Contexto e Retornos de Ferramentas**: Retornos reais de ferramentas estão sendo injetados crus sem filtragem/poda (*pruning*) ou compactação? Resultados de múltiplas ferramentas do mesmo turno estão separados em várias mensagens? Falta delegação para subagentes (*handoffs*) para isolar contextos pesados?
4. **Camada 3 — Streaming e Raciocínio Estendido**: `Extended Thinking` / `reasoning` está ligado com orçamento alto para tarefas simples ou determinísticas? Quedas de stream mantêm turnos parciais corrompidos no histórico?
5. **Camada 4 — Memória Entre Sessões**: Há concatenação bruta de transcrições de sessões anteriores no contexto ativo (inflando o contexto inicial para dezenas de milhares de tokens)? Falta janela delimitada, sumarização ou armazenamento externo?
6. **Camada 5 — Multimodal e Processamento em Lote**: Imagens estão sendo enviadas sem redimensionamento prévio (orçamento visual: $\lceil \text{largura}/28 \rceil \times \lceil \text{altura}/28 \rceil$)? Arquivos recorrentes usam `Inline Base64` em vez de `Files API` ou URL? Cargas offline/evals usam loops síncronos sequenciais em vez de `Message Batches API`?

### 3. Classificação e Priorização

Para cada achado, registre:
- **Localização exata** (`arquivo:linhas`).
- **Mecanismo de desperdício** (ex.: acúmulo quadrático de histórico por turno, payload visual sem redimensionamento, catálogo de ferramentas inflado).
- **Impacto estimado** (`Alto`, `Médio`, `Baixo`) em tokens de entrada, tokens de saída/raciocínio ou custo financeiro.
- **Ação corretiva recomendada** (mudança específica de código ou arquitetura).

### 4. Entrega do Relatório

Apresente os resultados seguindo a estrutura de [report-template.md](./references/report-template.md), separando:
- **Quick Wins** (ganhos imediatos de baixo esforço, como poda de retorno de ferramenta, ajuste de `thinking` ou redimensionamento de imagem).
- **Refatorações Estruturais** (troca de agente por workflow determinístico, migração de memória para armazenamento externo/sumarizado, migração de loops síncronos para Batch API).

## Verificação da Auditoria

Antes de finalizar o relatório ao usuário, confirme que:
- Todos os arquivos e símbolos citados foram realmente lidos no repositório auditado.
- Cada recomendação aponta para um ponto concreto do código ou configuração inspecionada.
- Nenhuma camada aplicável à aplicação foi omitida sem justificativa.

