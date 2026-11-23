# Checklist Técnico de Auditoria para Economia de Tokens

Use este guia durante a inspeção do código-fonte para identificar anti-padrões que consomem tokens desnecessariamente e validar as correções adequadas.

---

## 0. Arquitetura: Workflow vs. Agente e Carregamento Sob Demanda

| Anti-padrão (Desperdício) | Como Detectar no Código | Correção para Economizar Tokens |
| :--- | :--- | :--- |
| **Agente autônomo para fluxo previsível** | Loop de LLM (`while`/recursão) executando passos fixos que poderiam ser orquestrados em código. | Substituir por **Workflow determinístico** em código; restringir loops agênticos apenas a caminhos dinâmicos. |
| **Injeção estática de instruções** | Prompts de sistema gigantes com regras de todos os cenários carregadas em toda requisição. | Adotar **carregamento sob demanda** (Skills, roteamento de prompt por intenção ou contexto progressivo). |
| **Contexto monolítico em tarefas compostas** | Um único agente acumulando pesquisa, planejamento e execução no mesmo histórico. | Delegar subtarefas pesadas a **subagentes com contexto limpo**, retornando apenas o resumo necessário. |

---

## 1. Camada 1: Schemas de Ferramentas e Catálogo Ativo

O modelo decide e formata chamadas com base nas definições enviadas em **todo turno**. Excesso ou ambiguidade aqui multiplica o custo fixo de entrada e gera retentativas.

- **Curadoria de Ferramentas Ativas**: Verificar se todos os servidores MCP e ferramentas do projeto são injetados em toda requisição. Restringir o catálogo ao escopo imediato da tarefa.
- **Critério de Descrição Bipolar**: Descrições vagas induzem chamadas erradas (desperdiçando um turno inteiro de entrada + saída + execução). Toda ferramenta crítica deve explicitar o que faz, quando usar e **quando NÃO usar**.
- **Tipagem Rigorosa e Obrigatoriedade Formal**: Verificar se parâmetros no JSON Schema possuem `type`, `description`, exemplos de padrão e array `required` completo, reduzindo chamadas malformadas.
- **Saída Estruturada Compulsória**: Em pipelines que extraem JSON, verificar se há uso de JSON Schema estrito / Structured Outputs na API em vez de depender apenas de instruções textuais que falham e exigem retries.

---

## 2. Camada 2: Engenharia de Contexto e Ciclo de Ferramentas

Em produção, retornos reais de ferramentas costumam ser **3x a 5x maiores** do que em testes sintéticos, esgotando rapidamente a janela de contexto.

- **Mitigação Ativa de Inchaço (*Pruning* e Compactação)**:
  - O código injeta respostas brutas de APIs, bancos de dados ou arquivos inteiros no histórico?
  - **Ação**: Filtrar campos irrelevantes, truncar ou resumir saídas grandes antes de anexar ao histórico de mensagens, ou delegar a leitura pesada para subagentes (*handoffs*).
- **Agrupamento de Resultados do Mesmo Turno**:
  - Quando o modelo solicita múltiplas ferramentas em uma iteração, os resultados estão consolidados em uma **única mensagem de usuário subsequente** com os respectivos IDs? Enviar mensagens separadas quebra o protocolo e infla a estrutura de turnos.
- **Diagnóstico de Degradação**:
  - Se a precisão cai após vários turnos, investigar saturação da janela de contexto antes de aumentar instruções no prompt (o que pioraria o consumo).

---

## 3. Camada 3: Streaming e Calibração de Raciocínio (*Extended Thinking*)

- **Calibração de Esforço Cognitivo**:
  - `Extended Thinking` / `reasoning` está habilitado globalmente ou com `budget_tokens` alto para tarefas simples (classificação, extração direta, roteamento)?
  - **Ação**: Acionar raciocínio deliberado apenas em tarefas complexas e ajustar o orçamento de tokens à complexidade real.
- **Preservação de Blocos de Raciocínio**:
  - Em modelos com pensamento estendido, remover blocos de `thinking` antes de turnos subsequentes de ferramentas provoca erros de validação de API e falhas de coerência (gerando retentativas caras). Preservar integralmente no histórico do assistente quando exigido pelo provedor.
- **Tratamento de Quedas de Stream**:
  - Turnos interrompidos antes do sinal formal de término devem ser descartados do histórico em vez de persistidos parcialmente.

---

## 4. Camada 4: Arquitetura de Memória Entre Sessões

Concatenar histórico irrestrito entre sessões pode fazer o contexto inicial ultrapassar **40.000 tokens** antes mesmo da primeira ferramenta (passando de **45.000 tokens** com prompt de sistema e schemas).

| Escopo de Memória | Mecanismo | Impacto em Tokens | Quando Recomendar |
| :--- | :--- | :--- | :--- |
| **Stateless** | Sem retenção entre execuções. | **Mínimo (zero histórico)** | Classificações pontuais, análises fechadas e jobs batch. |
| **Summarized Memory** | Resumo condensado ao fim de cada ciclo. | **Baixo** | Conversas longas onde o histórico integral estouraria o orçamento. |
| **External Storage** | Banco de dados / storage persistente + consulta sob demanda. | **Controlado** | Retenção de perfil, estado e variáveis entre múltiplos acessos. |
| **In-context Memory** | Histórico integral na lista de mensagens. | **Crescente por turno** | Apenas sessões curtas e pontuais sem necessidade de retenção. |

- **Regra Crítica**: Proibir concatenação bruta de transcrições de sessões anteriores no contexto ativo; usar horizonte delimitado de turnos recentes ou carregar apenas variáveis de estado consolidadas.

---

## 5. Camada 5: Ingestão Multimodal e Processamento em Lote (*Batch*)

### Imagens e PDFs
- **Dimensionamento Prévio de Tokens Visuais**:
  - Verificar se imagens são redimensionadas antes do envio. Em modelos com blocos (*patches*) de $28 \times 28$ px, o custo aproximado é:
    $$\lceil \text{largura} / 28 \rceil \times \lceil \text{altura} / 28 \rceil$$
  - Exemplo: uma imagem $1000 \times 1000$ consome ~1.296 tokens visuais ($36 \times 36$). Redimensionar capturas de tela ou documentos para a resolução mínima legível economiza centenas/milhares de tokens por imagem.
- **Modalidade de Transmissão**:
  - `Inline Base64` repetido em múltiplos turnos ou requisições reenvia bytes e infla payload/latência.
  - Recomendar **Referência por URL** (quando já hospedado) ou **Files API / IDs Persistentes** para ativos consultados em múltiplos turnos ou pipelines.

### Processamento em Lote (*Batch*)
- **Eliminação de Loops Síncronos Falsos**:
  - Procurar laços `for`/`while` disparando requisições síncronas sequenciais ou concorrentes para listas de dados, rotinas noturnas ou *evals*.
  - **Ação**: Migrar cargas offline de alto volume para **Message Batches API** (menor custo financeiro por token e ausência de retries por *rate limit*), garantindo `custom_id` em cada item para correlação assíncrona.

