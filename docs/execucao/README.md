# Execução

Esta pasta reúne planos e registros de execução das atividades.

No passo 1, ainda não há artefatos operacionais nesta pasta.

Este README é exclusivamente pedagógico e fica excluído da seleção de fontes e da construção dos contextos operacionais, assim como os demais READMEs do projeto.

## Passo 4 — proposta v0.4.0

A proposta local v0.4.0 está pendente de avaliação e refinamento humanos, sem autorização de implementação. O mapeamento v0.2.0 e as propostas de método e governança v0.3.0 também aguardam aprovação. Uma eventual execução depende de aprovação e delegação explícita.

### Sumário

- [Instrução da delegação 04](DELEGACAO-04.md)
- [Resposta à delegação 04](RESPOSTA-DELEGACAO-04.md)
- [Roadmap de desenvolvimento](ROADMAP.md)
- [Plano de desenvolvimento](PLANO-DE-DESENVOLVIMENTO.md)
- [Perfis de atuação](PERFIS-DE-ATUACAO.md)
- [Construção e gestão dos contextos](CONSTRUCAO-DE-CONTEXTOS.md)
- [Definições arquiteturais propostas](../arquitetura/DEFINICOES-ARQUITETURAIS.md)
- [Decisões para o plano de desenvolvimento](../decisoes/DECISOES-DO-PLANO.md)

### Instrução da delegação 04

Registra o pedido original e suas condições operacionais. Delimita o que a quarta delegação deveria produzir, da identificação de lacunas à separação dos perfis e do procedimento de contextos. Na revisão da proposta, serve de referência para comparar o pedido com as entregas registradas na resposta. [Instrução da delegação 04](DELEGACAO-04.md).

### Resposta à delegação 04

Registra os resultados, identifica os artefatos entregues e sintetiza a sequência do desenvolvimento, as dependências e os pontos que requerem avaliação humana. É a leitura inicial para localizar as entregas e conferir como respondem à instrução antes de examinar cada proposta em detalhe. Também registra esta complementação pedagógica. [Resposta à delegação 04](RESPOSTA-DELEGACAO-04.md).

### Roadmap de desenvolvimento

Mostra a progressão das entregas em seis marcos, da preparação para delegar à homologação do pacote. Cada marco associa objetivo, resultado esperado, incrementos do plano e condições de passagem. Na revisão, ajuda a avaliar a sequência, o ponto em que as ampliações podem avançar e as condições para fechar a entrega com o escopo selecionado. Após aprovação, orientaria a avaliação das evidências de passagem entre marcos. [Roadmap](ROADMAP.md), [plano de desenvolvimento](PLANO-DE-DESENVOLVIMENTO.md).

### Plano de desenvolvimento

Detalha nove incrementos, com finalidade, requisitos, dependências, perfis, atribuições humanas e evidências de conclusão. Atribui a conclusão dos 38 requisitos funcionais e prevê verificações para os 14 requisitos não funcionais. Explica as condições para atividades simultâneas e para a entrada, conclusão e retomada de um incremento. Na revisão, permite conferir se os incrementos sustentam os marcos e se as decisões chegam a tempo. Em futuras delegações aprovadas, serviria de base para definir o trabalho, preparar seu contexto e verificar a entrega. [Plano de desenvolvimento](PLANO-DE-DESENVOLVIMENTO.md), [decisões do plano](../decisoes/DECISOES-DO-PLANO.md), [construção de contextos](CONSTRUCAO-DE-CONTEXTOS.md).

### Perfis de atuação

Descreve seis papéis reutilizáveis, com competências, responsabilidades, limites de autonomia e orientações para selecionar fontes. Um agente, como Codex ou Claude, pode assumir perfis distintos conforme a atividade. O plano associa os perfis aos incrementos, e o procedimento de contextos usa suas orientações para definir o recorte das fontes. Na revisão, o documento ajuda a avaliar a distribuição do trabalho. Na preparação de uma futura delegação autorizada, orientaria a designação do agente, dos apoios e da revisão. Avaliar, aprovar, autorizar e homologar são atribuições do responsável humano. [Perfis de atuação](PERFIS-DE-ATUACAO.md), [plano de desenvolvimento](PLANO-DE-DESENVOLVIMENTO.md), [construção de contextos](CONSTRUCAO-DE-CONTEXTOS.md).

### Construção e gestão dos contextos

A gestão metodológica proposta na v0.3.0 estabelece os princípios de pertinência das fontes, atualização diante de mudanças e conferência do estado efetivo na retomada. O procedimento operacional proposto na v0.4.0 detalha como aplicar esses princípios a uma atividade, considerando o perfil, o incremento e o estado do desenvolvimento. Explica como selecionar e recortar fontes, conferir a suficiência, atualizar o contexto e registrar sua revisão em uma ficha rastreável. O exemplo do editor mostra como o contexto de I-02, com respostas simuladas do motor, se relaciona ao contexto de I-03, com o motor real. Se aprovado, o procedimento seria usado na preparação da delegação, na conferência antes do início e em mudanças, retomadas ou transferências. [Gestão metodológica de contextos](../metodo/GESTAO-DE-CONTEXTOS.md), [procedimento de construção de contextos](CONSTRUCAO-DE-CONTEXTOS.md).

### Definições arquiteturais propostas

Descreve as fronteiras do motor Rust, do adaptador Tauri, da interface React, da persistência local e da distribuição. Identifica os contratos, limites, permissões e evidências que os incrementos dependentes precisam. Na revisão, fundamenta a avaliação de D-09 e do contrato inicial de cálculo, que permite verificar o motor e a interface separadamente antes da integração. O plano propõe preparar esse contrato em I-00 para I-01 e I-02, detalhar o estado antes dos incrementos que o usam e vincular os pacotes às plataformas aprovadas na entrega. [Definições arquiteturais](../arquitetura/DEFINICOES-ARQUITETURAIS.md), [decisões do plano](../decisoes/DECISOES-DO-PLANO.md), [plano de desenvolvimento](PLANO-DE-DESENVOLVIMENTO.md).

### Decisões para o plano de desenvolvimento

Organiza em nove grupos, de D-01 a D-09, as questões que condicionam o plano. Relaciona lacunas e decisões de requisitos da v0.2.0 a propostas de solução e inclui questões de método, qualidade e arquitetura. Cada grupo identifica a origem, o impacto, os perfis que preparam a recomendação, a atribuição humana e o prazo previsto. Na revisão, ajuda a identificar quais decisões precisam ser avaliadas para concluir I-00 e quais podem ser tratadas antes dos incrementos dependentes. Uma mudança nas premissas pode exigir revisão do plano, do roadmap e dos contextos afetados. [Decisões do plano](../decisoes/DECISOES-DO-PLANO.md), [lacunas de requisitos](../requisitos/LACUNAS.md), [decisões pendentes de requisitos](../requisitos/DECISOES-PENDENTES.md), [roadmap](ROADMAP.md).

## Passo 5 — proposta local v0.5.0

A proposta aplica o plano aos nove incrementos. Cada runbook descreve a atividade e aponta para a ficha que identifica as fontes pertinentes e os insumos futuros. A avaliação humana precede as futuras delegações.

- [Instrução da quinta delegação](DELEGACAO-05.md)
- [Resposta e verificação documental](RESPOSTA-DELEGACAO-05.md)
- [Sumário dos runbooks](runbooks/README.md)
- [Sumário dos contextos](contextos/README.md)
- [Pendências para avaliação](PENDENCIAS-DOS-RUNBOOKS.md)
