# Roadmap de desenvolvimento

> v0.4.0 — Proposta para avaliação e refinamento. A execução depende de aprovação e delegação explícita.

Os marcos ordenam entregas verificáveis do [plano de desenvolvimento](PLANO-DE-DESENVOLVIMENTO.md). A ordem decorre das dependências e da capacidade a aprovar em D-08. Estimativas e datas poderão ser estabelecidas após o refinamento de I-00. [Decisões do plano](../decisoes/DECISOES-DO-PLANO.md).

| Marco | Objetivo | Incrementos e relação | Resultado esperado e condição de passagem |
| --- | --- | --- | --- |
| M-00 · Base para delegação | Tornar o núcleo delegável | I-00 | Escopo, método aplicável, destino, critérios do núcleo e contratos iniciais aprovados. Responsáveis, dependências, limites e decisões posteriores registrados. A execução técnica requer delegação explícita |
| M-01 · Componentes verificáveis | Validar o motor inicial e a interação separadamente | I-01 e I-02 após M-00 | Suíte do motor e fluxos da interface com adaptador simulado aprovados contra o mesmo contrato. Evidências de ambos disponíveis para I-03 |
| M-02 · Cálculo básico integrado | Validar o fluxo real de edição, avaliação, apresentação e recuperação | I-03 após M-01 | Fluxo integrado verificável offline. Os contratos de cálculo e estado permitem iniciar I-04, I-06 e I-07 conforme as respectivas decisões |
| M-03 · Núcleo científico | Consolidar as funções essenciais e os respectivos domínios numéricos | I-04 após M-02 | Todos os 27 RF essenciais com evidências acumuladas. Casos científicos e tratamento integrado de erros aprovados para revisão. Libera I-05 |
| M-04 · Ampliações selecionadas | Incorporar capacidades complementares e de conveniência | I-05 após I-04. I-06 e I-07 podem começar após M-02 | Evidências dos incrementos escolhidos para a entrega. Adiamentos formalizados com RF, motivação e destino no planejamento |
| M-05 · Entrega homologada | Verificar e homologar o pacote correspondente ao escopo aprovado | I-08 após M-03 e conclusão de cada ampliação incluída | Versão integrada identificada, regressão e critérios de plataforma e qualidade verificados, homologação humana registrada e promoção condicionada à autorização aplicável |

M-04 é um ponto de consolidação das ampliações incluídas. Uma entrega restrita ao núcleo segue de M-03 para M-05 mediante confirmação humana do escopo e registro dos adiamentos. Quando houver ampliações, a conclusão antecipada de I-06 ou I-07 pode ser registrada enquanto M-03 ainda está em andamento.

O perfil de produto e planejamento mantém o estado dos marcos com apoio de integração e verificação. O responsável humano avalia as evidências e registra a homologação exigida para a passagem. Cada registro de passagem identifica a revisão integrada ou os resultados de componentes aplicáveis, os incrementos concluídos, as decisões, as evidências e os impedimentos. Alterações de escopo ou dependência exigem revisão do plano, dos marcos e dos contextos afetados antes de retomar a parte dependente. [Perfis de atuação](PERFIS-DE-ATUACAO.md), [construção de contextos](CONSTRUCAO-DE-CONTEXTOS.md).
