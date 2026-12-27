# Perfis de atuação dos agentes

> v0.4.0 — Proposta para avaliação e refinamento, sem autorização de implementação.

## Perfis

Um perfil descreve competências, responsabilidades e limites para uma atividade delegada. Codex e Claude são exemplos de agentes que podem assumir esses perfis. Um mesmo agente pode assumir perfis diferentes conforme a atividade. Registrar por atividade o perfil e o agente designado, o perfil responsável pelo resultado, os apoios e o revisor. Quando viável, designar outro agente para revisar. Se houver acúmulo de execução e verificação, registrar a sobreposição e apresentar as evidências para avaliação humana.

| Perfil | Competências e responsabilidade | Decisões e recorte de fontes |
| --- | --- | --- |
| P · Produto e planejamento | Refinamento, priorização e critérios de aceitação. Mantém plano e decisões | Recomenda escopo e ordem. Seleciona requisitos, prioridades, lacunas, decisões e evidências de uso que afetem a atividade |
| A · Arquitetura | Rust, Tauri, React, interfaces, persistência e permissões. Mantém contratos coerentes | Decide detalhes reversíveis delegados. Submete mudança de fronteira. Seleciona RNF arquiteturais, decisões vigentes, contratos, consumidores e dependências afetados |
| N · Domínio numérico | Análise de expressões, métodos numéricos e testes de fronteira. Mantém cálculo, gramática e erros | Escolhe detalhes internos compatíveis com contrato. Escala mudanças semânticas ou de precisão. Recorta regras matemáticas, vetores de referência, código e testes do motor |
| U · Interface | React, interação, acessibilidade e localização. Mantém fluxos de edição, apresentação e estado | Decide detalhes de composição dentro dos fluxos aprovados. Escala mudanças nas convenções. Recorta cenários, contrato da ponte, regras regionais, componentes e testes afetados |
| V · Verificação | Testes automatizados, avaliação de qualidade e diagnóstico. Registra evidências e reprovações | Seleciona técnicas e casos. Escala alterações em limiares ou aceitação. Recorta requisitos e critérios, amostras de referência, matriz de ambientes e resultados prévios |
| E · Integração e distribuição | Versionamento, empacotamento, observabilidade de recursos e integração. Preserva a base e executa verificações integradas | Ordena integrações autorizadas. Escala conflitos de contrato, riscos e publicação. Recorta bases, diferenças, permissões, roteiro de entrega e resultados de execução |

## Atribuições humanas

O responsável humano avalia a adequação dos resultados, aprova requisitos, escopo, arquitetura, método, governança, critérios, recursos e riscos e autoriza as delegações aplicáveis. Homologa a revisão identificada com base nos critérios e nas evidências. Quando cabível, autoriza promoção ou publicação. Recebe alternativas, impacto, evidências e pendências e registra decisão, fundamento e versão afetada.

## Aplicação

A delegação define as decisões locais e reversíveis que o agente pode tomar dentro dos contratos, critérios e recursos aprovados. O perfil comunica divergências e recomenda opções quando a decisão afetar comportamento, custo autorizado ou interoperabilidade. A parte afetada aguarda a decisão aplicável. O plano associa os perfis aos incrementos. O procedimento de contexto usa as orientações de recorte da tabela para selecionar fontes conforme o estado de cada atividade.

- [Plano de desenvolvimento](PLANO-DE-DESENVOLVIMENTO.md)
- [Construção de contextos](CONSTRUCAO-DE-CONTEXTOS.md)
- [Decisões do plano](../decisoes/DECISOES-DO-PLANO.md)
