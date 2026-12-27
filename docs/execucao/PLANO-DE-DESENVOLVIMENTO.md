# Plano de desenvolvimento

> v0.4.0 — Proposta para avaliação e refinamento. Todos os incrementos estão pendentes e sem autorização de execução.

O plano parte da [definição inicial](../requisitos/PROJETO.md) e das [regras vigentes](../governanca/REGRAS.md). Usa como referências de planejamento o [mapeamento v0.2.0](../requisitos/DELEGACAO-02.md), a [priorização inicial](../requisitos/PRIORIZACAO.md) e o [método proposto v0.3.0](../metodo/METODO-DE-TRABALHO.md), sujeitos a aprovação humana. A ordem dos marcos e suas condições de passagem constam no [roadmap](ROADMAP.md). O código ficará em repositório separado, em destino e ambiente autorizados.

## Incrementos e critérios específicos

A coluna RF atribui cada requisito a um incremento responsável por sua conclusão. Um intervalo inclui as duas extremidades. I-01 e I-02 produzem evidências parciais dos contratos usados em I-03. O primeiro código em cada linha identifica o perfil que coordena o incremento. Os demais indicam apoio técnico ou verificação. Os códigos de perfil remetem aos [perfis de atuação](PERFIS-DE-ATUACAO.md). Os itens D remetem às [decisões do plano](../decisoes/DECISOES-DO-PLANO.md).

| Incremento e prioridade | Finalidade e RF | Dependências | Perfis de agentes | Atribuições humanas | Evidências de conclusão |
| --- | --- | --- | --- | --- | --- |
| I-00 · preparação documental | Refinar baselines, contratos, escopo, matriz de testes e ambiente | Delegação de refinamento. D-01, D-06, D-08 e parcelas do núcleo de D-02 a D-05, D-07 e D-09 condicionam o fechamento | P, A, N, U, V, E | Aprovar baselines, contratos, critérios, ambiente e limites do núcleo | Registrar os requisitos e casos de aceitação do núcleo, contratos iniciais, destinos e limites aprovados. Registrar decisões posteriores com prazo e responsável |
| I-01 · essencial | Motor aritmético, gramática inicial, agrupamento, constantes, notação científica e validação. RF-01, RF-12, RF-14, RF-15, RF-20, RF-34 | I-00, D-02, D-03, D-07, D-09 | N, A, V | Aprovar critérios numéricos e de gramática e avaliar evidências do motor | Testes Rust isolados de operações, precedência, associatividade, agrupamento aninhado, literais, ambiguidades e expressões inválidas e acima dos limites |
| I-02 · essencial | Editor da expressão e entrada por controles e teclado. RF-16, RF-17, RF-32, RF-33 | I-00, D-04 e D-05 para configurações iniciais, D-07, D-09. Contrato compartilhado com I-01 | U, A, V | Aprovar convenções de interação e avaliar evidências do editor | Fluxos com adaptador simulado comprovam entrada equivalente por teclado e controles, edição, limpeza, foco e navegação. I-03 repete os fluxos com motor real |
| I-03 · essencial | Integrar composição, avaliação, reutilização, apresentação decimal/científica e recuperação. RF-13, RF-18, RF-19, RF-22, RF-37, RF-38 | I-01 e I-02, D-07 e contrato de integração de D-09 | A, U, N, V, E | Avaliar evidências do fluxo integrado | Fluxos ponta a ponta executam expressão composta, alternam apresentação, reutilizam valor canônico e corrigem erro preservando a edição. Verificar divisão por zero e estouro no contrato inicial, além do cálculo offline |
| I-04 · essencial | Operações científicas e limites. RF-02 a RF-07, RF-09, RF-10, RF-21, RF-35, RF-36 | I-03, D-02 a D-05 nas parcelas científicas, D-07 | N, U, V | Aprovar critérios científicos e avaliar evidências do núcleo | Casos de referência para cada função e variante, graus e radianos em funções diretas e inversas, fronteiras de domínio e de representação, mensagens e recuperação via interface |
| I-05 · complementar | Hiperbólicas, combinatória, casas decimais e cópia. RF-08, RF-11, RF-23, RF-24 | I-04, D-02 a D-04 nas parcelas complementares, D-07 e permissões de cópia de D-09 | N, U, V | Aprovar inclusão e critérios e avaliar evidências da ampliação | Casos de referência e fronteiras de hiperbólicas e combinatória. Testar arredondamento visual, limites de casas e cópia conforme política aprovada |
| I-06 · complementar | Registrador de memória. RF-25 a RF-28 | I-03, D-05, D-07 | U, N, V | Aprovar inclusão e política de memória e avaliar evidências | Sequência armazena, recupera, soma, subtrai e limpa, com cobertura de memória vazia, limites e reinício segundo política aprovada |
| I-07 · conveniência | Histórico local. RF-29 a RF-31 | I-03, D-05, D-07 e contrato de persistência de D-09 | U, A, V | Aprovar inclusão e política de histórico e avaliar evidências | Registrar e recuperar expressão e resultado, reutilizar e excluir. Testar reinício, retenção, dados inválidos, escrita interrompida e limpeza persistente conforme contrato |
| I-08 · entrega | Integrar, empacotar e homologar o escopo aprovado. Revalidação transversal dos RF incluídos e dos 14 RNF | I-04 e todos os opcionais incluídos (I-05 a I-07), D-06 para distribuição, D-07 e D-08 | E, V, P | Homologar a revisão empacotada e autorizar promoção ou publicação quando cabível | Matrizes de aceitação e plataforma concluídas, regressão integrada aprovada, instalação ou execução portátil, conforme o pacote aprovado, e cálculo offline verificados, pendências tratadas e homologação registrada para a versão entregue |

## Dependências e simultaneidade

Sequência do núcleo: I-00 → I-01 e I-02 → I-03 → I-04 → I-08. Depois de I-03, I-06 e I-07 podem avançar durante I-04. I-05 começa após I-04 e pode coincidir com o trabalho remanescente de memória e histórico. Confirmar a prioridade e a capacidade antes de comprometer execução complementar. Se a revisão adiar algum incremento, registrar o adiamento com os respectivos RF e confirmar quais dependências e evidências passam a compor I-08.

Condicionar o paralelismo a permissões, recursos, base comum identificada, contratos versionados, áreas de escrita isoladas e ordem de integração definida. I-01 e I-02 podem evoluir com testes isolados e respostas simuladas. I-04 a I-07 compartilham pontos de integração na interface e no estado. Designar um responsável por cada arquivo ou contrato compartilhado, serializar mudanças conflitantes e executar regressão após cada integração. Mudança de contrato invalida os contextos e simulações afetados até sua atualização. [Planejamento proposto](../metodo/PLANEJAMENTO.md), [versionamento e integração propostos](../metodo/VERSIONAMENTO-E-INTEGRACAO.md).

## Matriz dos RNF

I-08 consolida as evidências dos marcos abaixo na versão integrada. Aplicar os critérios às novas funcionalidades de cada incremento e usar as metas aprovadas em D-07.

| RNF | Primeiras verificações e incrementos | Evidência |
| --- | --- | --- |
| RNF-01 | I-01, I-04 a I-06 | Comparação com valores de referência, tolerâncias por família e fronteiras numéricas |
| RNF-02 | I-01, I-04 e I-05 | Expressões equivalentes, casos com conversão angular e comparação dentro da tolerância |
| RNF-03 | I-01, I-03 a I-05 | Medições do motor e do fluxo integrado com carga, ambiente e orçamento de latência registrados |
| RNF-04 | I-01, I-03 a I-07 | Entradas inválidas, operações fora do domínio, falhas de estado e recuperação sem encerramento |
| RNF-05 | I-02 a I-07 | Roteiro de tarefas de uso geral, incluindo recuperação de erro |
| RNF-06 | I-02 a I-07 | Percurso por teclado, ordem e visibilidade de foco, nomes acessíveis e anúncio de resultado e erro |
| RNF-07 | I-03 e I-08 | Execução nas plataformas adotadas e instalação ou execução portátil do pacote final |
| RNF-08 | I-00 e I-01 a I-07 | Revisão de fronteiras, contratos, dependências e registros de alteração |
| RNF-09 | I-01, I-04 a I-06 | Suíte do motor executável independentemente de Tauri e React |
| RNF-10 | I-03 e I-08 | Avaliar expressões com conexão indisponível em execução normal e no pacote final |
| RNF-11 | I-01 e I-03 a I-07 | Revisão do catálogo de operações e permissões. Entradas externas à gramática são rejeitadas sem execução de código ou comandos |
| RNF-12 | I-03, I-05 a I-08 | Inspeção dos destinos de dados e verificação de que expressões, resultados e preferências permanecem locais, exceto ações explicitamente autorizadas |
| RNF-13 | I-02 a I-07 | Entrada, mensagens, saída e recuperação com idiomas e convenções regionais aprovados |
| RNF-14 | I-01, I-04, I-05 e I-07 | Medir memória e processamento sob carga típica e nos limites de expressão e histórico |

## Entrada, conclusão e retomada

Para cada delegação futura, confirmar autorização explícita, dependências satisfeitas, critérios aprovados, plano de execução, contexto suficiente e revisão da base real conforme o [procedimento de construção de contextos](CONSTRUCAO-DE-CONTEXTOS.md). A ficha do incremento deve registrar estado e evidências. A entrega exige critérios específicos atendidos, testes unitários, funcionais, de integração e regressão aplicáveis, revisão, resolução de impedimentos relevantes, integração e verificações do conjunto. O responsável humano homologa no marco aprovado e autoriza promoção ou publicação quando cabível. Em falha, preservar o estado e registrar causa, impacto, responsável e próximo passo. Corrigir dentro da delegação ou escalar para decisão humana. [Testes e homologação](../metodo/TESTES-E-HOMOLOGACAO.md), [tratamento de falhas](../metodo/TRATAMENTO-DE-FALHAS.md).


A matriz de aceitação a completar em I-00 deve identificar, por RF e RNF incluído, condição inicial, entrada ou tarefa, resultado esperado, tolerância ou limite aplicável, ambiente, método de verificação, responsável e vínculo para a evidência. Atribuir identificadores aos casos e registrar na execução resultado real, versão, data e variáveis relevantes. Resultados dependentes de plataforma devem indicar a plataforma verificada. Critérios das ampliações devem ser fechados antes das respectivas delegações.

Como RNF transversal, a privacidade também se aplica a logs e diagnósticos. Repetir em I-08 as verificações afetadas pela integração e registrar justificativa e aprovação para qualquer adiamento de RF. Homologar a revisão efetivamente empacotada. Reabrir a verificação da parte afetada se houver alteração entre homologação e entrega.
