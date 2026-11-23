# Especificação de Skill: Validador de Agentes e Aplicações de IA em Produção

A transição de protótipos experimentais para sistemas agênticos em produção expõe vulnerabilidades estruturais que permanecem invisíveis durante testes sintéticos. Em sessões curtas de desenvolvimento, o acúmulo de contexto é mínimo, os retornos de ferramentas são controlados e as chamadas síncronas sequenciais parecem suficientes. Contudo, em escala operacional, ferramentas reais retornam volumes substancialmente maiores de dados, o histórico acumulado esgota a janela de contexto em poucas sessões, fluxos interrompidos corrompem o estado da aplicação e ações irreversíveis executadas sem travas provocam danos operacionais.

Este documento estabelece a especificação completa para a criação de uma Skill reutilizável e agnóstica de provedor de modelo, destinada a validar, auditar e certificar aplicações agênticas antes do deploy em ambientes produtivos.

---

## 1. Arquitetura da Skill e Metadados Operacionais

Instruções especializadas de validação não devem ser injetadas estaticamente no prompt de sistema de todas as conversas, pois aumentam o custo fixo de tokens e sobrecarregam a atenção do modelo. Seguindo as melhores práticas de modularização de instruções, esta Skill adota o padrão de carregamento sob demanda, sendo indexada apenas por seu nome e descrição resumida, e carregada integralmente apenas quando houver correspondência com o pedido do usuário.

```markdown
---
name: production-agent-validator
description: Valida arquiteturas agênticas, contratos de ferramentas, camadas de streaming e raciocínio, consumo de contexto, persistência de memória e pipelines multimodais e batch contra falhas críticas de produção. Deve ser invocada antes de deploys, em revisões de código de agentes ou na auditoria de orquestrações com LLMs. Não deve ser usada para geração de código genérico ou tarefas sem componentes de IA.
---
```

Ao projetar fluxos compostos por múltiplos agentes, a arquitetura deve respeitar o princípio de isolamento contextual. Subagentes especializados inicializados para auditar subsistemas iniciam com contexto limpo e não herdam automaticamente as definições de Skills nem o histórico da sessão pai, embora possam compartilhar o escopo de permissões concedido pelo orquestrador. Quando uma etapa de auditoria for delegada a um subagente, suas ferramentas e instruções devem ser declaradas explicitamente na sua configuração de inicialização.

---

## 2. Protocolo de Auditoria em Cinco Estágios

A avaliação da maturidade de uma aplicação de IA deve seguir uma rotina sequencial e investigativa, impedindo que aspectos superficiais mascarem falhas estruturais profundas:

1. **Classificação Arquitetural (Workflow vs. Agente)**:
   Avaliar a real necessidade de autonomia. Quando os passos da tarefa forem previsíveis e a sequência puder ser definida programaticamente em código, a aplicação deve ser estruturada como um fluxo determinístico (*Workflow*). O loop autônomo (*Agent*) deve ser restrito a cenários em que o objetivo final e o conjunto de ferramentas são pré-determinados, mas o caminho exato de resolução varia dinamicamente conforme os dados de entrada.

2. **Auditoria de Schemas e Segurança de Ferramentas**:
   Inspecionar a clareza semântica das definições de ferramentas e verificar a presença de mecanismos de contenção de ações irreversíveis.

3. **Verificação de Contexto, Streaming e Integridade de Chamadas**:
   Analisar o ciclo de vida das requisições, o agrupamento de respostas e a preservação de blocos de raciocínio contínuo.

4. **Dimensionamento de Memória e Gestão de Estado**:
   Examinar a taxa de crescimento de tokens entre sessões e a política de persistência de dados.

5. **Otimização Multimodal e Ingestão em Lote**:
   Auditar a transmissão de arquivos de mídia, custos visuais e a arquitetura de processamento assíncrono.

---

## 3. Matrizes de Validação por Camada Técnica

### Camada 1: Schemas de Ferramentas e Portões de Segurança Humana (HITL)

O modelo de linguagem toma decisões de roteamento primariamente com base no texto descritivo associado a cada ferramenta. Descrições vagas ou excessivamente genéricas, como declarações sucintas de recuperação de dados, induzem invocações ambíguas e argumentos malformados. Além disso, a adição desenfreada de servidores externos ou protocolos de contexto expande a quantidade de ferramentas no contexto ativo, aumentando o custo de entrada e o ruído cognitivo.

Para que um contrato de ferramenta seja aprovado, ele deve atender aos seguintes critérios de projeto:

* **Critério de Descrição Bipolar**: A descrição deve explicitar claramente o que a ferramenta realiza, em quais cenários deve ser invocada e, crucialmente, quando **não** deve ser chamada (por exemplo, orientando explicitamente a não selecionar uma ferramenta de atualização quando o usuário solicitar apenas operações de leitura).
* **Tipagem Rigorosa de Parâmetros**: Todos os parâmetros no schema JSON devem conter tipos definidos, descrições do significado do dado e exemplos de padrões esperados (como formatos de identificadores específicos, a exemplo de sequências alfanuméricas prefixadas).
* **Obrigatoriedade Formal**: Propriedades mandatórias para a execução da ferramenta devem estar listadas explicitamente no array de campos obrigatórios do schema.
* **Saída Estruturada Compulsória**: Quando as instruções de texto falharem em conter desvios de formato em entradas de cauda longa, o sistema deve adotar restrições rígidas no nível da API, como esquemas estritos de ferramentas ou formatos JSON forçados.
* **Curadoria de Ferramentas Ativas**: O catálogo de ferramentas carregado em cada requisição deve ser restrito ao escopo imediato da tarefa, mitigando o overhead gerado por conexões externas desnecessárias.

#### Checkpoints de Human-in-the-Loop (HITL)

Aplicações agênticas conectadas a sistemas corporativos oferecem riscos graves caso executem operações destrutivas ou de escrita sem validação prévia.

* **Ponto de Interceptação Obrigatório**: Toda ferramenta classificada como geradora de efeitos colaterais de escrita, modificação ou exclusão deve ser interceptada por uma barreira de aprovação humana antes de sua execução real no ambiente.
* **Preservação do Pareamento do Protocolo**: Caso o operador humano rejeite ou cancele a execução, a aplicação não deve encerrar o fluxo de forma abrupta nem omitir o retorno. O loop do agente exige que um resultado formal de ferramenta seja gerado, vinculado ao identificador original da solicitação, informando explicitamente que a operação foi cancelada por falta de autorização. Isso garante a consistência do histórico de mensagens e previne erros de protocolo na API.

---

### Camada 2: Engenharia de Contexto e Ciclo de Execução de Ferramentas

Uma das discrepâncias mais frequentes entre desenvolvimento e produção reside no tamanho dos retornos das ferramentas: em dados reais, essas saídas costumam ser de 3 a 5 vezes maiores do que os dados simulados em testes. Esse aumento expressivo no volume de tokens esgota rapidamente o orçamento da janela de contexto.

A integridade do loop de execução e do histórico da sessão deve obedecer às seguintes diretrizes operacionais:

* **Agrupamento de Resultados do Mesmo Turno**: Quando o modelo emite múltiplas chamadas de ferramentas em uma única iteração, a aplicação deve coletar todos os resultados dessas execuções e consolidá-los em uma **única mensagem de usuário subsequente**. O envio de mensagens de usuário separadas para cada resultado de ferramenta dentro de um loop iterativo quebra a alternância correta de turnos e corrompe o pareamento esperado pela maioria dos provedores.
* **Correspondência Estrita de Identificadores**: Todo bloco de resultado deve transportar de forma idêntica o identificador único fornecido pelo assistente no momento da solicitação da ferramenta.
* **Mitigação Ativa de Inchaço de Contexto**: A aplicação deve incorporar mecanismos proativos de compactação de histórico, descarte de dados supérfluos (*pruning*) ou transferência controlada de estado para subagentes (*handoffs*).
* **Diagnóstico Correto de Degradação**: Quando o desempenho do agente ou a precisão na escolha de ferramentas começar a declinar após vários turnos consecutivos, a causa raiz deve ser investigada primariamente na saturação da janela de contexto, e não como uma deficiência nas definições dos schemas.

---

### Camada 3: Streaming e Preservação de Blocos de Raciocínio (Extended Thinking)

O consumo de saídas em tempo real expõe o sistema ao risco de processar dados incompletos. Eventos parciais recebidos durante o fluxo de saída não representam a conclusão da mensagem, e agir sobre blocos parciais de chamadas de ferramentas introduz falhas graves no ambiente.

A camada de comunicação em tempo real deve validar os seguintes pontos críticos:

* **Validação de Fechamento Formal**: A aplicação só deve registrar o turno como concluído e despachar chamadas de ferramentas após a detecção do evento de término formal da mensagem (como o recebimento do sinal de parada ou encerramento do bloco).
* **Tratamento de Quedas de Conexão**: Caso a transmissão seja interrompida antes do evento de conclusão, o turno parcial gerado deve ser completamente descartado do histórico, reiniciando-se a requisição para evitar estados corrompidos.
* **Preservação de Blocos de Raciocínio (Thinking)**: Em modelos que utilizam capacidades de pensamento adaptativo ou raciocínio estendido, os blocos de raciocínio intermediários montados pelo assistente não podem ser filtrados ou eliminados ao consolidar a mensagem no histórico. A remoção desses blocos antes de enviar turnos subsequentes de ferramentas provoca erros imediatos de validação de API ou perda de coerência analítica.
* **Calibração de Esforço Cognitivo**: O raciocínio deliberado e aprofundado deve ser acionado apenas em tarefas complexas onde a deliberação passo a passo altera comprovadamente a qualidade da resposta, ajustando o orçamento de tokens à complexidade real do problema para evitar latência e custos excessivos.

---

### Camada 4: Arquitetura de Memória e Gestão de Estado Entre Sessões

A estratégia de persistência de informações deve ser estabelecida logo na fase de concepção da arquitetura. Um agente construído com base em memória no próprio contexto funciona de maneira estável em testes contínuos de 10 a 15 turnos na mesma sessão. Entretanto, em produção, o padrão de uso se fragmenta em múltiplos acessos curtos ao longo dos dias, onde o histórico acumulado cresce rapidamente. Em casos reais de produção, acumular histórico irrestrito pode fazer com que o contexto inicial ultrapasse 40.000 tokens de histórico antes mesmo da primeira chamada de ferramenta, superando 45.000 tokens ao se somar o prompt de sistema e os schemas, provocando respostas incompletas e exaustão prematura da janela.

A tabela a seguir orienta a escolha do modelo de memória adequado aos requisitos operacionais da aplicação:

| Escopo de Memória | Mecanismo de Persistência | Trade-offs Operacionais | Cenário Adequado de Uso |
| :--- | :--- | :--- | :--- |
| **In-context Memory** | Estado retido exclusivamente na lista ativa de mensagens da conversa. | Elimina latência de consulta externa, mas infla os custos a cada turno e é totalmente perdido ao fechar a sessão. | Sessões curtas e pontuais, onde todo o conteúdo cabe com folga na janela e não há necessidade de retenção. |
| **External Storage** | Informações armazenadas em banco de dados ou armazenamento persistente. | Introduz latência de leitura e escrita e exige lógica de consulta, mas preserva dados entre diferentes sessões e usuários. | Aplicações que necessitam reter perfil, histórico e variáveis operacionais entre múltiplos acessos. |
| **Summarized Memory** | Sumarização condensada gerada ao fim de cada ciclo e injetada na sessão seguinte. | Reduz drasticamente a taxa de consumo de tokens, com o risco de perder nuances que o prompt do sumarizador não capturou. | Conversas longas e contínuas onde o histórico integral estouraria o teto orçamentário da aplicação. |
| **Stateless** | Inexistência de qualquer retenção de estado entre execuções. | Custo zero de armazenamento e infraestrutura, mas sem memória de qualquer evento prévio. | Pipelines de classificação pontual, tarefas analíticas fechadas e rotinas batch independentes. |

A aplicação deve proibir expressamente a concatenação bruta de transcrições de sessões anteriores no contexto ativo. Em vez disso, o sistema deve adotar um horizonte delimitado de mensagens recentes ou carregar estritamente as variáveis de estado consolidadas externamente.

---

### Camada 5: Ingestão Multimodal e Processamento em Lote (Batch)

O processamento de imagens e documentos em formato PDF impõe custos volumosos de tokens que reduzem o espaço utilizável para o raciocínio do modelo antes da interpretação do prompt. Além disso, o processamento de grandes massas de dados requer a escolha correta dos canais de ingestão da API.

A arquitetura multimodal e de processamento massivo deve ser validada a partir das seguintes regras técnicas:

* **Dimensionamento Prévio de Tokens Visuais**: A aplicação deve orçar o impacto visual de imagens antes de integrá-las aos prompts. Modelos de visão operam dividindo imagens em blocos (*patches*) padronizados (comumente blocos de 28×28 pixels equivalendo a aproximadamente 1 token visual), seguindo a relação de cálculo:

$$\lceil \text{largura} / 28 \rceil \times \lceil \text{altura} / 28 \rceil$$

Uma única imagem com dimensões de 1.000×1.000 pixels consome cerca de 1.296 tokens visuais ($36 \times 36$). O envio de múltiplas capturas de tela ou imagens de alta resolução pode esgotar o orçamento de contexto tão rapidamente quanto um prompt de sistema extenso.

* **Modalidade de Transmissão de Ativos**:
  * *Inline Base64*: Indicado exclusivamente para imagens avulsas e pontuais, pois o reenvio de bytes a cada requisição infla excessivamente o payload e a latência.
  * *Referência por URL*: Recomendada quando as imagens e documentos já se encontram hospedados em servidores externos confiáveis.
  * *Files API / Identificadores Persistentes*: Essencial para pipelines em que o mesmo documento ou imagem deve ser consultado em múltiplos turnos ou requisições independentes, evitando o reenvio contínuo do arquivo.

* **Tratamento de Ambiguidades Visuais nos Prompts**: Imagens trazem desafios que não existem no processamento de texto puro. O prompt deve instruir formalmente o modelo sobre como lidar com objetos sobrepostos, variações de profundidade e oclusões parciais, solicitando a descrição estruturada de cada elemento antes de conclusões finais.

* **Diferenciação Entre Chamadas Síncronas e APIs em Lote**:
  * *API Síncrona*: Obrigatória para fluxos em tempo real com usuários aguardando resposta direta na interface.
  * *Message Batches API*: Indicada para cargas de trabalho offline, rotinas de avaliação de modelos (*evals*) e processamento noturno de alto volume (com suporte a dezenas de milhares de requisições ou centenas de megabytes em um único lote). Apresenta menor custo financeiro por token em troca de latência não determinística de até 24 horas.

* **Eliminação de Loops Síncronos Falsos**: A aplicação nunca deve simular processamento em lote particionando listas de dados e disparando requisições síncronas sequenciais em um laço de repetição. Essa prática gera concorrência desnecessária, atinge rapidamente as cotas de taxa de requisição (*rate limits*) e colapsa a infraestrutura sob volume elevado.

* **Correlação Assíncrona Obrigatória**: Como as respostas da infraestrutura em lote retornam em ordem não determinística, cada item enviado deve obrigatoriamente conter um identificador customizado (*custom_id*) para permitir a correlação precisa entre a entrada e o resultado correspondente.

---

## 4. Matriz de Diagnóstico e Resolução de Falhas em Produção

O diagnóstico de incidentes operacionais deve correlacionar os sintomas observados com as camadas de engenharia correspondentes, aplicando a correção adequada conforme a tabela abaixo:

| Sintoma Observado | Causa Raiz Estrutural | Ação de Correção Recomendada |
| :--- | :--- | :--- |
| Formato de resposta quebrado ou sintaxe JSON inválida em produção. | Ausência de restrição contratual rígida para casos de cauda longa. | Implementar Saída Estruturada formal (JSON Schema estrito) na chamada da API. |
| Desvio de diretrizes ou perda de regras operacionais entre os turnos. | Regras dispersas no contexto ou falta de convenções de projeto. | Consolidar diretrizes no prompt de sistema ou fornecer exemplos demonstrativos (*few-shot*). |
| Seleção incorreta ou ambígua de ferramenta na primeira interação. | Descrições vagas no schema sem critérios de exclusão claros. | Incluir regras negativas explícitas no campo de descrição indicando quando não usar a ferramenta. |
| Degradação progressiva na precisão das ferramentas após múltiplos turnos. | Inchaço da janela de contexto provocado pelo acúmulo de dados reais. | Implementar poda (*pruning*), compactação de saídas ou delegação para subagentes; não alterar o schema. |
| Falha de validação da API no turno seguinte à execução de ferramentas. | Remoção de blocos de raciocínio (*thinking*) ou transmissão de stream quebrado. | Preservar integralmente os blocos de raciocínio no histórico do assistente e validar o sinal de parada do fluxo. |
| Respostas incompletas ou truncadas a partir da terceira ou quarta sessão. | Esgotamento do orçamento de tokens por concatenação do histórico de sessões anteriores. | Migrar a arquitetura para armazenamento externo (*external storage*) com janela delimitada de turnos. |
| Interrupção de rotinas noturnas de processamento por estouro de *rate limit*. | Simulação indevida de batching através de chamadas síncronas iterativas em loop. | Migrar a ingestão massiva para a infraestrutura de Message Batches API assíncrona com IDs de correlação. |

---

## 5. Critérios de Liberação para Deploy (Quality Gate)

A aprovação de qualquer sistema agêntico para operação em ambiente de produção requer a conformidade estrita com os cinco portões de qualidade listados a seguir:

1. **Portão de Segurança e Interceptação**: Toda ferramenta que altera estado, atualiza bancos de dados ou executa ações externas irreversíveis possui um ponto de validação humana prévia. Cancelamentos geram retornos formais pareados ao identificador da solicitação, mantendo o histórico de execução consistente.
2. **Portão de Pareamento e Integridade de Mensagens**: Múltiplos resultados de ferramentas originados em um mesmo turno são unificados em uma única mensagem de usuário subsequente. Nenhuma mensagem é persistida no histórico sem a verificação prévia do sinal de término da transmissão.
3. **Portão de Preservação de Raciocínio**: Blocos de pensamento ou raciocínio contínuo gerados pelo assistente permanecem intactos na mensagem do assistente para subsidiar as rodadas seguintes de chamada de ferramentas.
4. **Portão de Limitação de Memória**: O dimensionamento do estado inicial por sessão é mensurado formalmente antes do lançamento. É vedada a concatenação direta e ilimitada de transcrições de sessões anteriores no contexto ativo.
5. **Portão de Ingestão e Volume**: Rotinas assíncronas de processamento massivo utilizam APIs de lote dedicadas com identificadores de rastreamento, eliminando laços iterativos síncronos sujeitos a bloqueios de taxa de serviço.

A aderência rigorosa a esta especificação assegura que a aplicação agêntica mantenha estabilidade operacional, previsibilidade financeira e segurança de dados sob condições reais de tráfego.
