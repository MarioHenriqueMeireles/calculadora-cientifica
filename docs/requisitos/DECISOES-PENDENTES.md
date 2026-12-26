## 6. Decisões a serem tomadas

## Sumário

- [Conteúdo](#6-decisões-a-serem-tomadas)
- [Voltar à delegação](DELEGACAO-02.md)

As decisões abaixo deverão ser avaliadas durante o refinamento dos requisitos.

| ID    | Objeto da decisão            | Alternativas                                | Proposta inicial                                    |
| ----- | ---------------------------- | ------------------------------------------- | --------------------------------------------------- |
| DE-01 | Domínio numérico             | Reais ou reais e complexos                  | Números reais                                       |
| DE-02 | Precisão                     | Precisão convencional ou arbitrária         | Precisão convencional, com tolerâncias definidas    |
| DE-03 | Avaliação das expressões     | Imediata ou avaliação da expressão completa | Expressão completa                                  |
| DE-04 | Multiplicação implícita      | Admitir ou não admitir                      | Admitir, com regras explícitas                      |
| DE-05 | Unidades angulares           | Graus, radianos e grados                    | Graus e radianos                                    |
| DE-06 | Memória                      | Um ou múltiplos registradores               | Um registrador                                      |
| DE-07 | Histórico                    | Temporário ou persistente                   | Persistente                                         |
| DE-08 | Configurações                | Temporárias ou persistentes                 | Persistentes                                        |
| DE-09 | Apresentação numérica        | Decimal, científica ou fracionária          | Decimal e científica                                |
| DE-10 | Sistemas operacionais        | Linux, Windows e macOS                      | Linux e Windows inicialmente                        |
| DE-11 | Idiomas                      | Um ou múltiplos idiomas                     | Português e inglês                                  |
| DE-12 | Funções estatísticas         | Incluir ou excluir                          | Excluir inicialmente                                |
| DE-13 | Resolução de equações        | Incluir ou excluir                          | Excluir inicialmente                                |
| DE-14 | Comportamento da porcentagem | Matemático ou contextual                    | Matemático, com semântica explícita                 |
| DE-15 | Arredondamento               | Diferentes políticas de arredondamento      | Definir durante o refinamento numérico              |
| DE-16 | Distribuição                 | Executável portátil ou instalador           | Definir conforme os sistemas operacionais aprovados |
