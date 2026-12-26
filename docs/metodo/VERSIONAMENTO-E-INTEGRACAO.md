# Versionamento e integração

> v0.3.0 — Proposta pendente de avaliação e aprovação humana. Não autoriza implementação.

## Estratégia proposta para o repositório de implementação
| Branch | Finalidade |
|---|---|
| main | Versão estável |
| develop | Integração |
| feature/* | Desenvolvimento isolado |

Não alterar a branch master do repositório pedagógico em razão desta proposta.

## Procedimentos
Criar branch própria por funcionalidade a partir da versão de integração pertinente. Identificar incrementos ou requisitos nos commits. Integrar após testes e revisões previstos; executar testes do conjunto integrado. Atualizar a versão estável somente após os critérios de homologação e publicação. Considerar dependências, conflitos e isolamento antes de execuções simultâneas.
