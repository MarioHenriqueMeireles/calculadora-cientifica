# Procedimento comum dos runbooks

> Proposta local v0.5.0. Aplicação futura condicionada à avaliação, ao refinamento, às aprovações pertinentes e à delegação explícita.

## Entrada e preparação

Antes de selecionar fontes ou ler conteúdo para contexto, excluir todos os `README.md` da busca. Partir dos caminhos operacionais explícitos e conferir a ausência desses arquivos nos manifestos.

1. O perfil coordenador confirma objetivo, exclusões, resultado, dependências, decisões aplicáveis, recursos, permissões e critérios. Para I-00, a entrada exige delegação de refinamento documental. As aprovações que I-00 prepara constituem saídas, e o acesso a ambientes exige autorização prévia.
2. O coordenador atualiza a ficha de preparação do incremento. Para cada atividade, o perfil responsável seleciona e revisa o recorte pertinente a partir da ficha e da base comum, considerando o entregável concreto, a revisão efetiva, os insumos disponíveis e as condições aprovadas. Registra fontes, seções ou IDs, autoridade, dependências e lacunas no contexto da atividade. O perfil orienta o recorte e a suficiência é conferida conforme a gestão de contexto. A confere contratos compartilhados, V confere critérios e casos, E confere isolamento e revisão da base quando aplicável. Identificar agente, perfil, apoios e revisor. Se execução e revisão coincidirem, registrar o acúmulo e apresentar evidências ao responsável humano.
3. Vincular a revisão do contexto da atividade ao plano de execução e à delegação. Conferir a suficiência antes do início e suspender a parte dependente se faltar insumo ou decisão necessária. O plano fixa área de escrita, casos obrigatórios, limites e ordem de integração. A delegação explicita operações autorizadas. Usar o repositório de implementação separado e aprovado para código e testes da aplicação. [Governança](../../governanca/REGRAS.md), [contextos](../CONSTRUCAO-DE-CONTEXTOS.md), [perfis](../PERFIS-DE-ATUACAO.md).

## Proporcionalidade da prescrição

Calibrar o detalhamento pela natureza da atividade, criticidade do resultado, risco de erro e autonomia explicitamente autorizada. Especificar mais onde uma divergência comprometer contratos ou dados, invalidar evidências, afetar consumidores ou exigir decisão humana. Descrever tarefas reversíveis pelo resultado e pelas verificações aplicáveis.

- **Condições obrigatórias.** Fixar escopo, entregável, dependências, revisões e contratos aplicáveis, permissões, limites de autonomia e recursos, critérios e evidências de verificação, passagens humanas, tratamento de falhas e registro. Confirmar as aprovações exigidas para a etapa e suspender a parte afetada diante de lacuna ou divergência. Quando a atividade preparar uma aprovação, registrá-la como condição de saída.
- **Detalhes delegáveis.** O agente pode escolher técnicas, organização interna, casos adicionais e ordem de passos independentes e reversíveis dentro das condições aprovadas. Aumentar o detalhamento quando necessário para reproduzir um caso, conferir uma fronteira ou executar uma passagem com segurança.

## Dependências e simultaneidade

O núcleo segue I-00 → I-01 e I-02 → I-03 → I-04 → I-08. I-06 e I-07 podem começar após I-03 e coincidir com I-04 e I-05, caso aprovados. I-05 depende de I-04. I-08 aguarda toda ampliação incluída. Registrar adiamentos com RF, justificativa, aprovação e destino. M-04 consolida as ampliações e pode ser dispensado mediante confirmação humana de entrega restrita ao núcleo. [Plano](../PLANO-DE-DESENVOLVIMENTO.md), [roadmap](../ROADMAP.md).

Antes de iniciar trilhas simultâneas, conferir D-08, capacidade, base identificada, revisão comum dos contratos e isolamento por unidade. A e E registram responsável e ordem de escrita para cada contrato, arquivo ou área de estado compartilhada. I-01 e I-02 usam os mesmos exemplos contratuais. I-04 a I-07 coordenam pontos de interface e estado e serializam escritas conflitantes. Sem isolamento ou capacidade, ordenar o trabalho em sequência mantendo as dependências. Mudança de contrato suspende os consumidores afetados até revisão do contexto, dos exemplos, dos simuladores e das evidências. Aplicar regressão após cada integração autorizada.

## Verificação e passagens humanas

V associa cada critério aprovado a caso, revisão, ambiente e resultado real. O coordenador reúne evidências específicas, revisões e pendências. E registra integração e executa as verificações do conjunto quando autorizado. A sequência entre avaliação de componentes, integração e homologação da revisão integrada deve estar definida em D-08 antes do uso. O responsável humano registra as passagens previstas no roadmap. Promoção e publicação exigem autorização aplicável e a homologação da revisão efetivamente empacotada. [Testes e homologação](../../metodo/TESTES-E-HOMOLOGACAO.md), [versionamento e integração](../../metodo/VERSIONAMENTO-E-INTEGRACAO.md).

## Autonomia, falhas e retomada

Os agentes escolhem detalhes locais reversíveis dentro dos critérios, contratos, permissões e recursos aprovados. Questões de escopo, semântica, arquitetura, critérios, governança, risco, operações irreversíveis e homologação exigem decisão humana. Registrar alternativas, impacto e recomendação e suspender a parte dependente. Em falha, preservar a revisão e o estado, registrar categoria, esperado, observado, ambiente, impacto e responsável. Corrigir dentro da delegação e repetir casos afetados e regressão aplicável. Preservar reprovações e critérios originais. Ao atingir limites, interromper de modo controlado e registrar consumo observável. Em incidente de segurança, interromper a atividade afetada e comunicar o responsável humano com evidências protegidas. [Falhas](../../metodo/TRATAMENTO-DE-FALHAS.md), [recursos](../../governanca/GESTAO-DE-RECURSOS.md), [segurança](../../governanca/SEGURANCA.md).

Registrar em destino autorizado o incremento, estado, agente e perfil, revisão de contexto, base e alterações, decisões, casos, resultados, integração e homologação quando aplicáveis. Vincular cada evidência ao requisito e à alteração e registrar impedimentos e próximo passo. Na transferência ou retomada, confrontar o registro com o estado efetivo. Se fonte, contrato, base, permissão ou critério mudou, preservar a ficha anterior, registrar impacto, emitir nova revisão, informar dependentes e revalidar as evidências atingidas. [Rastreabilidade](../../metodo/RASTREABILIDADE-E-CONTINUIDADE.md), [evolução do método](../../metodo/EVOLUCAO-DO-METODO.md).
