# Relatório de Auditoria: Economia de Tokens

## 1. Resumo Executivo
- **Aplicação / Escopo auditado**: `<nome ou diretório>`
- **Principais fontes de desperdício**: `<resumo em 2–3 bullets>`
- **Potencial de economia**: `<Alto / Médio / Baixo — descrever onde está o maior ganho>`

---

## 2. Quick Wins (Baixo Esforço, Alto Retorno)

| # | Camada | Arquivo / Símbolo | Problema Encontrado | Recomendação | Impacto Estimado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `<ex: Camada 2>` | `[arquivo.ts](file:///caminho#L10-L30)` | `<ex: Retorno bruto de API injetado sem poda>` | `<ex: Filtrar apenas campos X, Y, Z>` | `Alto` |

---

## 3. Refatorações Estruturais

### 3.1 `<Título do Achado>`
- **Camada**: `<Arquitetura / Camada 1–5>`
- **Evidência**: `[arquivo](file:///caminho#L1-L20)`
- **Causa Raiz**: `<por que está consumindo tokens em excesso>`
- **Solução Proposta**: `<mudança arquitetural concreta>`
- **Trade-off**: `<latência, complexidade ou risco de perda de nuance>`

---

## 4. Checklist de Conformidade (Quality Gates de Eficiência)

- [ ] **Arquitetura**: Loops autônomos restritos a tarefas dinâmicas; instruções especializadas carregadas sob demanda.
- [ ] **Ferramentas**: Catálogo ativo enxuto; descrições com regras positivas/negativas; schemas estritos onde aplicável.
- [ ] **Contexto**: Retornos de ferramentas podados/compactados; resultados do mesmo turno agrupados em uma única mensagem.
- [ ] **Raciocínio**: Orçamento de `thinking` calibrado à complexidade da tarefa; blocos preservados no histórico quando exigido.
- [ ] **Memória**: Sem concatenação bruta entre sessões; uso de janela delimitada, sumarização ou armazenamento externo.
- [ ] **Multimodal & Batch**: Imagens dimensionadas; ativos recorrentes via URL/Files API; cargas offline em Batch API com `custom_id`.

