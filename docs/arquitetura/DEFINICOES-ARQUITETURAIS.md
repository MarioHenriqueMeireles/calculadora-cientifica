# Definições arquiteturais propostas

> v0.4.0 — Pendente de avaliação e aprovação humana. Sem autorização de implementação.

A arquitetura precisa definir fronteiras antes das primeiras implementações. O motor deve ser testável sem interface (RNF-09), o processamento de expressões precisa ficar restrito às operações previstas (RNF-11) e as equipes de cálculo e interface precisam de um contrato comum para trabalhar simultaneamente. Rust, Tauri e React vêm da definição inicial. A organização abaixo é uma proposta para D-09. [Definição inicial](../requisitos/PROJETO.md), [decisões do plano](../decisoes/DECISOES-DO-PLANO.md).

| Fronteira | Responsabilidade proposta | Evidência requerida antes da delegação dependente |
| --- | --- | --- |
| Motor Rust | Analisar e avaliar expressões com gramática fechada e catálogo explícito de operações. Receber unidade angular e valores reutilizáveis por entrada explícita. Manter cálculo independente de janela, arquivos e rede. Aplicar limites de expressão antes ou durante o processamento | Gramática, modelo numérico, regras de domínio e erro, exemplos de referência e limites aprovados |
| Adaptador Tauri | Expor apenas comandos necessários. Validar entradas e traduzir resposta tipada do motor, com categoria e posição de erro quando aplicável. Definir permissões mínimas para ponte, armazenamento e área de transferência | Contrato de chamada com exemplos de sucesso e falha, formatos serializáveis, unidade de posição, limites e permissões |
| Interface React | Controlar edição, seleção, atalhos, acessibilidade e localização. Apresentar e copiar resultados conforme convenções aprovadas. Reutilizar valor canônico sem usar a string visual arredondada | Mapeamento entrada localizada para expressão canônica, contrato para erro e valor reutilizável, fluxos com teclado e recuperação |
| Persistência local | Encapsular armazenamento, separar preferências e histórico, validar versões de dados e tratar registros ausentes ou corrompidos. Definir comportamento de limpeza e escrita interrompida | Aprovação de D-05 e contrato de retenção, recuperação e esquema antes dos incrementos que o usam |
| Distribuição | Executar o cálculo localmente e montar pacotes para os ambientes adotados. Manter o código em repositório autorizado separado | Matriz de plataformas, destino de implementação e critérios de distribuição conforme D-06 |

A separação proposta permite testar o motor em Rust e validar a interface com respostas simuladas antes da integração. Definir primeiro contratos, erros, exemplos e limites compartilhados. A escolha do algoritmo de análise sintática, das bibliotecas e do formato físico de armazenamento pode aguardar a atividade que deles depende, dentro dos limites aprovados. Uma biblioteca nova deve ser avaliada quanto à compatibilidade, funcionamento offline e permissões necessárias. Se mudar um contrato compartilhado, registrar a decisão e revisar os contextos das atividades dependentes.


## Ordem das definições

Em I-00, propor para aprovação uma versão inicial do contrato de avaliação com exemplos suficientes para I-01 e I-02. Registrar o formato canônico da expressão, o significado e mapeamento da posição do erro, os limites, a representação serializável do resultado e a distinção entre falhas de sintaxe, domínio e representação. Incluir os casos aritméticos de divisão por zero e estouro desde a base. I-04 fecha a cobertura científica desses erros. A apresentação arredondada permanece derivada do valor canônico.

Antes de I-06 e I-07, descrever os fluxos de leitura, escrita e limpeza do estado, incluindo o ponto em que uma avaliação bem-sucedida gera histórico. A proposta de memória de sessão e histórico persistente deve ser validada em D-05. A integração com a área de transferência em I-05 depende da ação explícita do usuário e do formato e permissões aprovados. Para I-08, vincular os pacotes às revisões verificadas e às plataformas aprovadas em D-06.

Arquitetura e verificação mantêm exemplos comuns para os testes do motor, do adaptador e da interface. A aprovação humana em D-09 incide sobre fronteiras, formatos compartilhados, permissões e mudanças que afetem consumidores ou dados. Os detalhes internos reversíveis podem ser decididos pelos perfis delegados conforme o [procedimento de contexto](../execucao/CONSTRUCAO-DE-CONTEXTOS.md). [Plano de desenvolvimento](../execucao/PLANO-DE-DESENVOLVIMENTO.md).
