# Token Economy Auditor

Skill reutilizável para auditoria técnica de aplicações de IA e sistemas agênticos com foco em **economia de tokens**, **otimização de janela de contexto**, **calibração de raciocínio** e **redução de custos de LLM**, fundamentada na especificação [validador-agentes-producao.md](./validador-agentes-producao.md).

---

## Sumário

1. [O que esta Skill faz](#1-o-que-esta-skill-faz)
2. [Estrutura do Repositório](#2-estrutura-do-repositório)
3. [Como Instalar](#3-como-instalar)
4. [Como Executar Auditorias (Exemplos de Uso)](#4-como-executar-auditorias-exemplos-de-uso)
5. [Tudo o que ela Avalia e Como Fazer Cada Coisa](#5-tudo-o-que-ela-avalia-e-como-fazer-cada-coisa)
   - [5.0 Arquitetura: Workflow vs. Agente e Carregamento Sob Demanda](#50-arquitetura-workflow-vs-agente-e-carregamento-sob-demanda)
   - [5.1 Camada 1 — Schemas e Catálogo de Ferramentas](#51-camada-1--schemas-e-catálogo-de-ferramentas)
   - [5.2 Camada 2 — Engenharia de Contexto e Retornos de Ferramentas](#52-camada-2--engenharia-de-contexto-e-retornos-de-ferramentas)
   - [5.3 Camada 3 — Streaming e Calibração de Raciocínio](#53-camada-3--streaming-e-calibração-de-raciocínio)
   - [5.4 Camada 4 — Arquitetura de Memória Entre Sessões](#54-camada-4--arquitetura-de-memória-entre-sessões)
   - [5.5 Camada 5 — Multimodal e Processamento em Lote (Batch)](#55-camada-5--multimodal-e-processamento-em-lote-batch)
6. [O que o Relatório de Auditoria Entrega](#6-o-que-o-relatório-de-auditoria-entrega)

---

## 1. O que esta Skill faz

Quando acionada sobre um repositório que integra LLMs ou agentes, a skill executa um fluxo investigativo completo em **4 etapas**:

1. **Mapeamento automático do código-fonte**: vasculha o repositório procurando SDKs de IA, prompts de sistema (`system`), definições de ferramentas (`tools` / MCPs), gestão de histórico (`messages`), parâmetros de raciocínio (`thinking` / `reasoning_effort`), envio de mídia (`image`, `pdf`, `base64`) e loops de requisição (`batch`, `for`/`while`).
2. **Inspeção profunda em 6 frentes (Arquitetura + 5 Camadas)**: confronta o código real contra o checklist técnico em [`audit-checklist.md`](./.agents/skills/token-economy-auditor/references/audit-checklist.md) para localizar onde tokens de entrada, saída ou raciocínio estão sendo desperdiçados.
3. **Classificação e priorização por impacto**: aponta o arquivo e as linhas exatas (`arquivo:linhas`), explica o mecanismo de desperdício e estima o impacto (`Alto`, `Médio` ou `Baixo`).
4. **Geração de plano de ação estruturado**: entrega um relatório baseado em [`report-template.md`](./.agents/skills/token-economy-auditor/references/report-template.md), separando **Quick Wins** (ajustes rápidos de alto retorno) de **Refatorações Estruturais**, além de um checklist de *Quality Gates* para produção.

---

## 2. Estrutura do Repositório

```text
.
├── README.md                                          # Documentação e guia prático completo
├── validador-agentes-producao.md                      # Especificação teórica e arquitetural de referência
└── .agents/skills/token-economy-auditor/
    ├── SKILL.md                                       # Instruções principais da skill (carregadas sob demanda)
    └── references/
        ├── audit-checklist.md                         # Critérios detalhados de inspeção por camada
        └── report-template.md                         # Modelo padronizado do relatório de auditoria
```

---

## 3. Como Instalar

O formato da pasta (`SKILL.md` + `references/`) é 100% compatível tanto com o **Antigravity** quanto com o **Claude Code**.

### No Antigravity

**Global — em todos os projetos (1 comando):**
- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills" | Out-Null; Copy-Item -Recurse -Force .agents\skills\token-economy-auditor "$HOME\.gemini\config\skills\"
  ```
- **Linux / macOS (Bash):**
  ```bash
  mkdir -p ~/.gemini/config/skills && cp -r .agents/skills/token-economy-auditor ~/.gemini/config/skills/
  ```

**Por projeto (na raiz do repositório que deseja auditar):**
- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force .agents\skills | Out-Null; Copy-Item -Recurse -Force C:\caminho\para\skill-performance-token-avaliator\.agents\skills\token-economy-auditor .agents\skills\
  ```
- **Linux / macOS (Bash):**
  ```bash
  mkdir -p .agents/skills && cp -r /caminho/para/skill-performance-token-avaliator/.agents/skills/token-economy-auditor .agents/skills/
  ```

---

### No Claude Code

No Claude Code, skills ficam em `~/.claude/skills/` (global) ou `.claude/skills/` (por projeto) e também podem ser chamadas direto pelo comando `/token-economy-auditor`.

**Global — em todos os projetos (1 comando):**
- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null; Copy-Item -Recurse -Force .agents\skills\token-economy-auditor "$HOME\.claude\skills\"
  ```
- **Linux / macOS (Bash):**
  ```bash
  mkdir -p ~/.claude/skills && cp -r .agents/skills/token-economy-auditor ~/.claude/skills/
  ```

**Por projeto (na raiz do repositório que deseja auditar):**
- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force .claude\skills | Out-Null; Copy-Item -Recurse -Force C:\caminho\para\skill-performance-token-avaliator\.agents\skills\token-economy-auditor .claude\skills\
  ```
- **Linux / macOS (Bash):**
  ```bash
  mkdir -p .claude/skills && cp -r /caminho/para/skill-performance-token-avaliator/.agents/skills/token-economy-auditor .claude/skills/
  ```

---

## 4. Como Executar Auditorias (Exemplos de Uso)

Com a skill instalada, basta pedir em linguagem natural no chat do agente. Veja como acionar cada modo de trabalho:

- **Auditoria completa do repositório:**
  > *"Audite esta aplicação para identificar onde podemos economizar tokens e reduzir custos de LLM."*
- **Auditoria focada em um módulo ou pasta específica:**
  > *"Use o token-economy-auditor para auditar apenas a pasta `src/agents/` focando em janela de contexto e ferramentas."*
- **Auditoria temática (ex.: multimodal ou memória):**
  > *"Audite nosso pipeline de envio de PDFs e imagens e o histórico de sessões visando economia de tokens."*
- **Auditoria + implementação imediata dos Quick Wins:**
  > *"Faça uma auditoria de economia de tokens neste projeto e, em seguida, aplique os Quick Wins encontrados."*
- **Validação pré-deploy (Quality Gate):**
  > *"Rode o checklist de economia de tokens para validar se nosso agente está pronto para ir para produção."*

---

## 5. Tudo o que ela Avalia e Como Fazer Cada Coisa

Abaixo está o detalhamento completo de cada frente auditada pela skill: **o que ela procura no código** e **como implementar a solução correta**.

---

### 5.0 Arquitetura: Workflow vs. Agente e Carregamento Sob Demanda

#### O que a skill avalia
- Loops autônomos (`while` chamando o LLM repetidamente) usados para executar etapas sempre iguais e previsíveis.
- Prompts de sistema monolíticos contendo regras para dezenas de cenários que raramente acontecem juntos.
- Um único agente acumulando pesquisa bruta, planejamento e execução na mesma lista de mensagens.

#### Como fazer na prática
1. **Trocar Agentes por Workflows onde o fluxo é fixo**:
   - Se a tarefa segue sempre `Extrair dados -> Consultar API -> Formatar resposta`, orquestre essas etapas diretamente em funções no código e chame o LLM apenas nos passos que exigem interpretação semântica. Reserve loops agênticos abertos somente quando o caminho depender dinamicamente dos dados.
2. **Carregar instruções sob demanda (*Progressive Disclosure*)**:
   - Mantenha o `system prompt` base curto (identidade e regras universais). Carregue instruções específicas apenas após classificar a intenção do usuário ou através de *Skills*/arquivos de referência sob demanda.
3. **Delegar tarefas pesadas para Subagentes com contexto isolado**:
   - Se uma etapa precisa ler vários arquivos ou grandes listagens, inicialize um subagente com histórico limpo apenas para essa subtarefa e retorne ao agente principal somente o resumo consolidado (ex.: 300 tokens em vez de 15.000 tokens de logs brutos).

---

### 5.1 Camada 1 — Schemas e Catálogo de Ferramentas

As definições de ferramentas (`tools`) são enviadas em **toda requisição**. Catálogos inflados aumentam o custo fixo de entrada, e descrições vagas causam chamadas erradas (desperdiçando turnos inteiros de ida e volta).

#### O que a skill avalia
- Excesso de ferramentas ou servidores MCP conectados globalmente sem necessidade na rota atual.
- Descrições genéricas (ex.: `"Busca dados do cliente"`) sem critérios claros de uso e exclusão.
- Parâmetros sem tipo, sem formato esperado ou fora do array `required`.
- Extração de JSON confiando apenas em pedidos no texto do prompt em vez de schema forçado na API.

#### Como fazer na prática
1. **Filtrar o catálogo ativo por escopo**:
   - Passe no array `tools` da chamada da API apenas as ferramentas pertinentes àquela rota ou etapa da conversa, desconectando MCPs ociosos.
2. **Escrever descrições bipolares (Quando usar + Quando NÃO usar)**:
   ```json
   {
     "name": "update_customer_plan",
     "description": "Altera o plano ativo de cobrança do cliente. Use APENAS quando o usuário confirmar explicitamente a troca de plano. NÃO use para consultar preços, simular valores ou verificar o plano atual (use get_customer_plan para leitura)."
   }
   ```
3. **Aplicar tipagem estrita e `Structured Outputs`**:
   - Defina `type`, `description` com exemplo de formato (ex.: `"ID no padrão usr_12345"`), liste todos os campos mandatórios em `required` e habilite `strict: true` / `response_format` com JSON Schema na chamada da API para eliminar *retries* por erro de sintaxe JSON.
4. **Tratar cancelamentos humanos (HITL) sem quebrar o protocolo**:
   - Em ações críticas com aprovação humana, se o usuário recusar a ação, retorne formalmente um `tool_result` vinculado ao `tool_call_id` informando `"Operação cancelada pelo usuário"`, evitando erros de pareamento na API.

---

### 5.2 Camada 2 — Engenharia de Contexto e Retornos de Ferramentas

Em produção, respostas reais de APIs e bancos costumam ser **3x a 5x maiores** do que em testes locais, saturando rapidamente a janela de contexto.

#### O que a skill avalia
- Injeção direta de objetos JSON inteiros de APIs externas, tabelas grandes ou arquivos completos no histórico da conversa.
- Envio de várias mensagens separadas de usuário quando o modelo pediu múltiplas ferramentas no mesmo turno.
- Queda de qualidade após muitos turnos tratada erroneamente com "mais regras no prompt".

#### Como fazer na prática
1. **Podar (*Pruning*) e compactar retornos antes de salvar no histórico**:
   - Crie um *mapper*/filtro entre a execução da ferramenta e o retorno enviado ao LLM: remova metadados inúteis, pagine listas longas (ex.: top 10 itens + contagem total) e trunque logs extensos mantendo apenas trechos relevantes.
2. **Consolidar múltiplos resultados do mesmo turno em uma única mensagem**:
   - Se o assistente emitiu 3 `tool_calls` em uma mesma resposta, execute as 3 ferramentas e devolva os 3 blocos `tool_result` (cada um com seu respectivo `tool_use_id`/`tool_call_id`) agrupados dentro de **uma única mensagem subsequente**, preservando a alternância limpa de turnos.
3. **Corrigir degradação limpando o contexto**:
   - Se o agente começa a errar ferramentas após 10+ turnos, não aumente o prompt: comprima turnos antigos de ferramentas ou resuma resultados já processados.

---

### 5.3 Camada 3 — Streaming e Calibração de Raciocínio

#### O que a skill avalia
- `Extended Thinking` / `reasoning_effort` ativado globalmente com orçamento alto para tarefas simples.
- Remoção dos blocos internos de `thinking` ao montar o histórico para a próxima chamada de ferramenta.
- Persistência de mensagens pela metade quando a conexão de streaming cai antes do fim.

#### Como fazer na prática
1. **Calibrar o orçamento de raciocínio por complexidade**:
   - Desative ou use orçamento mínimo de `thinking` em classificações, roteamento de intenção e extrações diretas. Ative orçamentos altos apenas em planejamento complexo, matemática, depuração profunda ou análise multi-etapas.
2. **Preservar blocos de `thinking` em ciclos de ferramentas**:
   - Quando o modelo retorna blocos de raciocínio junto com chamadas de ferramentas, mantenha esses blocos intactos na mensagem do assistente ao enviar o resultado da ferramenta no turno seguinte (evitando erros de validação de assinatura/API e perda de linha de raciocínio).
3. **Validar fechamento formal no Streaming**:
   - Só persista o turno no histórico e só dispare ferramentas após receber o evento explícito de fim da mensagem (`message_stop` / `finish_reason`). Se o stream cair no meio, descarte o rascunho parcial antes de tentar novamente.

---

### 5.4 Camada 4 — Arquitetura de Memória Entre Sessões

Concatenar transcrições antigas inteiras faz sessões em produção já começarem com **40.000+ tokens** antes mesmo da primeira pergunta do dia.

#### O que a skill avalia
- Carregamento irrestrito de todas as mensagens de sessões passadas na lista ativa de mensagens.
- Escolha inadequada do mecanismo de retenção de estado para o perfil de uso da aplicação.

#### Como fazer na prática
Escolha e implemente o padrão de memória compatível com o caso de uso:

| Padrão | Como implementar | Quando usar |
| :--- | :--- | :--- |
| **Stateless** | Não envie histórico algum entre execuções; cada requisição é isolada. | Classificações, extrações pontuais, análises fechadas e jobs em lote. |
| **Janela Delimitada** | Carregue apenas os últimos `N` turnos recentes (ex.: últimas 6–10 mensagens). | Chats de suporte rápido onde apenas o contexto imediato importa. |
| **Summarized Memory** | Ao encerrar uma sessão (ou atingir um limite de tokens), gere um resumo estruturado curto e injete apenas esse resumo na próxima sessão. | Conversas contínuas longas onde manter tudo estouraria o orçamento. |
| **External Storage** | Salve fatos, preferências e estado em banco de dados/vetorial e exponha uma ferramenta de busca sob demanda ao agente. | Assistentes recorrentes que precisam lembrar perfil e dados históricos entre vários acessos. |

---

### 5.5 Camada 5 — Multimodal e Processamento em Lote (Batch)

#### O que a skill avalia
- Envio de imagens e capturas de tela em resolução original sem redimensionamento prévio.
- Reenvio repetido de arquivos grandes via `Inline Base64` em múltiplos turnos.
- Loops `for`/`while` disparando centenas de chamadas síncronas para rotinas que não têm usuário esperando na tela.

#### Como fazer na prática
1. **Redimensionar imagens antes do envio**:
   - Modelos de visão costumam dividir imagens em *patches* de $28 \times 28$ pixels:
     $$\text{Tokens visuais} \approx \lceil \text{largura} / 28 \rceil \times \lceil \text{altura} / 28 \rceil$$
   - Reduza imagens de altíssima resolução (ex.: 4K ou screenshots Retina) para a menor resolução que preserve legibilidade (ex.: aresta máxima entre `768px` e `1280px`), cortando facilmente 60% a 80% dos tokens visuais por imagem.
2. **Escolher o canal certo de envio de mídia**:
   - **Inline Base64**: use apenas para uma imagem pequena enviada uma única vez.
   - **URL direta**: prefira quando a imagem/PDF já está hospedada em storage acessível.
   - **Files API (ID persistente)**: faça upload uma única vez e referencie apenas o `file_id` quando o mesmo PDF ou imagem for consultado em vários turnos ou análises.
3. **Migrar cargas offline para `Message Batches API`**:
   - Para avaliações (*evals*), classificação de catálogos, relatórios noturnos ou migração de dados, substitua laços `for`/`Promise.all` síncronos pela **API de Lotes (Batch API)** (que reduz o custo por token em ~50% e evita erros de *rate limit*).
   - Inclua sempre um `custom_id` único em cada item enviado no lote para correlacionar os resultados quando o processamento assíncrono terminar, já que a ordem de retorno não é garantida.

---

## 6. O que o Relatório de Auditoria Entrega

Ao final de cada execução da skill, você recebe um diagnóstico padronizado contendo:

1. **Resumo Executivo**: escopo inspecionado, principais ralos de tokens e potencial global de economia (`Alto`, `Médio`, `Baixo`).
2. **Tabela de Quick Wins**: mudanças rápidas no código (com link direto para `arquivo#linhas`), problema exato, correção recomendada e ganho esperado.
3. **Refatorações Estruturais**: propostas detalhadas para gargalos maiores de arquitetura, memória ou batching, explicando causa raiz, solução técnica e *trade-offs*.
4. **Checklist de Conformidade (Quality Gates)**: verificação final item a item confirmando quais camadas já estão eficientes e quais ainda bloqueiam um deploy econômico em escala.
