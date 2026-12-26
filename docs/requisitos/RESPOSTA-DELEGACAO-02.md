# Delegação 02 — Resposta integral (pontos 2 a 8)

## Instrução

Mapeie os requisitos funcionais necessários e suficientes para o desenvolvimento de uma calculadora científica para uso geral. Descreva os requisitos não funcionais e identifique possíveis lacunas e decisões a serem tomadas.

## Sumário

- [2. Requisitos funcionais](#2-requisitos-funcionais)
- [3. Requisitos não funcionais](#3-requisitos-não-funcionais)
- [4. Delimitação inicial do escopo](#4-delimitação-inicial-do-escopo)
- [5. Lacunas identificadas](#5-lacunas-identificadas)
- [6. Decisões a serem tomadas](#6-decisões-a-serem-tomadas)
- [7. Priorização inicial dos requisitos](#7-priorização-inicial-dos-requisitos)
- [8. Resultado do mapeamento](#8-resultado-do-mapeamento)

## 2. Requisitos funcionais

### 2.1. Operações matemáticas

| ID    | Requisito                        | Descrição                                                                                    |
| ----- | -------------------------------- | -------------------------------------------------------------------------------------------- |
| RF-01 | Operações aritméticas            | Realizar adição, subtração, multiplicação e divisão.                                         |
| RF-02 | Potenciação                      | Calcular potências com expoentes inteiros e reais, respeitando o domínio matemático.         |
| RF-03 | Radiciação                       | Calcular raízes quadradas, cúbicas e de índice arbitrário, respeitando o domínio matemático. |
| RF-04 | Funções logarítmicas             | Calcular logaritmos naturais, decimais e de base arbitrária.                                 |
| RF-05 | Funções exponenciais             | Calcular funções exponenciais, incluindo a exponencial natural.                              |
| RF-06 | Funções trigonométricas          | Calcular seno, cosseno e tangente.                                                           |
| RF-07 | Funções trigonométricas inversas | Calcular arco seno, arco cosseno e arco tangente.                                            |
| RF-08 | Funções hiperbólicas             | Calcular seno, cosseno e tangente hiperbólicos e suas inversas.                              |
| RF-09 | Operações complementares         | Calcular valor absoluto, inverso multiplicativo, resto da divisão e porcentagem.             |
| RF-10 | Fatorial                         | Calcular o fatorial de números inteiros não negativos.                                       |
| RF-11 | Análise combinatória             | Calcular permutações, arranjos e combinações.                                                |
| RF-12 | Constantes matemáticas           | Disponibilizar as constantes π e e para utilização nas expressões.                           |

### 2.2. Manipulação de expressões

| ID    | Requisito                  | Descrição                                                                              |
| ----- | -------------------------- | -------------------------------------------------------------------------------------- |
| RF-13 | Composição de expressões   | Permitir a composição de expressões com múltiplas operações e funções.                 |
| RF-14 | Precedência de operadores  | Avaliar expressões respeitando a precedência e a associatividade dos operadores.       |
| RF-15 | Agrupamento                | Permitir a utilização de parênteses, inclusive aninhados.                              |
| RF-16 | Edição de expressões       | Permitir inserir, alterar e excluir elementos de uma expressão antes de sua avaliação. |
| RF-17 | Limpeza                    | Permitir limpar a expressão atual e reiniciar uma operação.                            |
| RF-18 | Avaliação                  | Processar uma expressão matemática e apresentar seu resultado.                         |
| RF-19 | Reutilização de resultados | Permitir utilizar o resultado de uma operação anterior em uma nova expressão.          |
| RF-20 | Notação científica         | Permitir a entrada de números em notação científica.                                   |

### 2.3. Configuração e apresentação

| ID    | Requisito           | Descrição                                                                                       |
| ----- | ------------------- | ----------------------------------------------------------------------------------------------- |
| RF-21 | Unidades angulares  | Permitir selecionar graus ou radianos para operações trigonométricas.                           |
| RF-22 | Formatação numérica | Apresentar resultados em notação decimal ou científica.                                         |
| RF-23 | Casas decimais      | Permitir configurar a quantidade de casas decimais apresentadas, dentro dos limites suportados. |
| RF-24 | Cópia de resultados | Permitir copiar resultados para utilização em outras aplicações.                                |

### 2.4. Memória e histórico

| ID    | Requisito                 | Descrição                                                          |
| ----- | ------------------------- | ------------------------------------------------------------------ |
| RF-25 | Armazenamento em memória  | Permitir armazenar um valor numérico.                              |
| RF-26 | Recuperação de memória    | Permitir recuperar um valor armazenado.                            |
| RF-27 | Manipulação de memória    | Permitir adicionar e subtrair valores do conteúdo da memória.      |
| RF-28 | Limpeza de memória        | Permitir excluir o conteúdo armazenado.                            |
| RF-29 | Histórico de operações    | Manter um histórico das expressões avaliadas e de seus resultados. |
| RF-30 | Reutilização do histórico | Permitir recuperar expressões e resultados anteriores.             |
| RF-31 | Limpeza do histórico      | Permitir excluir os registros do histórico.                        |

### 2.5. Interação e tratamento de erros

| ID    | Requisito                       | Descrição                                                                                   |
| ----- | ------------------------------- | ------------------------------------------------------------------------------------------- |
| RF-32 | Entrada pela interface          | Permitir inserir números, operadores e funções por meio dos controles da aplicação.         |
| RF-33 | Entrada pelo teclado            | Permitir utilizar o teclado físico para inserir e editar expressões.                        |
| RF-34 | Validação sintática             | Identificar expressões matematicamente malformadas.                                         |
| RF-35 | Validação de domínio            | Identificar operações não definidas no domínio numérico suportado.                          |
| RF-36 | Tratamento de limites numéricos | Identificar resultados que excedam os limites da representação numérica adotada.            |
| RF-37 | Comunicação de erros            | Apresentar mensagens que permitam ao usuário compreender e corrigir os erros identificados. |
| RF-38 | Recuperação de erros            | Permitir corrigir uma expressão inválida sem reiniciar a aplicação.                         |



## 3. Requisitos não funcionais

Os requisitos não funcionais estabelecem condições de qualidade e restrições que deverão orientar o desenvolvimento e a avaliação da aplicação.

Os critérios quantitativos ainda não definidos deverão ser estabelecidos durante o refinamento.

| ID     | Requisito               | Descrição                                                                                                                       |
| ------ | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| RNF-01 | Precisão numérica       | Os resultados deverão respeitar limites de precisão e tolerâncias de erro previamente estabelecidos.                            |
| RNF-02 | Consistência matemática | Expressões equivalentes deverão produzir resultados compatíveis com as tolerâncias numéricas adotadas.                          |
| RNF-03 | Desempenho              | A avaliação das expressões deverá ocorrer em tempo compatível com a interação do usuário.                                       |
| RNF-04 | Confiabilidade          | Erros de entrada e operações inválidas não deverão provocar encerramento inesperado da aplicação.                               |
| RNF-05 | Usabilidade             | A interface deverá favorecer a identificação, a seleção e a utilização das operações matemáticas.                               |
| RNF-06 | Acessibilidade          | A aplicação deverá permitir navegação por teclado, identificação dos controles e leitura adequada das informações apresentadas. |
| RNF-07 | Portabilidade           | A aplicação deverá funcionar nos sistemas operacionais definidos para o projeto.                                                |
| RNF-08 | Manutenibilidade        | A organização da aplicação deverá favorecer sua correção, manutenção e evolução.                                                |
| RNF-09 | Testabilidade           | As operações matemáticas deverão poder ser verificadas independentemente da interface gráfica.                                  |
| RNF-10 | Funcionamento offline   | As funcionalidades de cálculo deverão estar disponíveis sem conexão com a internet.                                             |
| RNF-11 | Segurança               | Expressões fornecidas pelo usuário deverão ser processadas sem permitir a execução arbitrária de código ou comandos.            |
| RNF-12 | Privacidade             | Expressões, resultados e demais informações do usuário não deverão ser transmitidos externamente sem sua autorização.           |
| RNF-13 | Internacionalização     | A aplicação deverá considerar as convenções regionais de representação numérica definidas para o produto.                       |
| RNF-14 | Eficiência de recursos  | A aplicação deverá operar dentro de limites aceitáveis de consumo de memória e processamento.                                   |



## 4. Delimitação inicial do escopo

As funcionalidades seguintes podem estar presentes em calculadoras científicas, mas proponho que não sejam consideradas obrigatórias na definição inicial.

| ID    | Funcionalidade                          | Justificativa                                                          |
| ----- | --------------------------------------- | ---------------------------------------------------------------------- |
| FE-01 | Representação gráfica de funções        | Amplia o produto para uma calculadora gráfica.                         |
| FE-02 | Cálculo simbólico                       | Introduz requisitos de manipulação algébrica.                          |
| FE-03 | Resolução de equações                   | Demanda funcionalidades adicionais de resolução numérica ou simbólica. |
| FE-04 | Derivação e integração                  | Amplia o conjunto de operações matemáticas.                            |
| FE-05 | Operações matriciais                    | Introduz novas estruturas e operações matemáticas.                     |
| FE-06 | Operações vetoriais                     | Amplia o domínio das operações suportadas.                             |
| FE-07 | Números complexos                       | Amplia o domínio numérico e os requisitos de apresentação.             |
| FE-08 | Funções estatísticas                    | Introduz operações sobre conjuntos de dados.                           |
| FE-09 | Conversão de unidades                   | Introduz um domínio adicional de funcionalidades.                      |
| FE-10 | Operações em diferentes bases numéricas | Aproxima o produto de uma calculadora para programação.                |

Essas exclusões são propostas de delimitação do escopo, não decisões definitivas. Algumas delas, especialmente as funções estatísticas e a resolução de equações, são comuns em determinadas calculadoras científicas.



## 5. Lacunas identificadas

O mapeamento permite identificar aspectos que ainda não estão suficientemente definidos.

| ID    | Lacuna                   | Consequência                                                                                                |
| ----- | ------------------------ | ----------------------------------------------------------------------------------------------------------- |
| LC-01 | Público-alvo             | Não estão definidos os perfis de usuários e suas necessidades específicas.                                  |
| LC-02 | Domínio numérico         | Não está estabelecido se a aplicação trabalhará exclusivamente com números reais.                           |
| LC-03 | Precisão matemática      | Não foram estabelecidas as tolerâncias de erro aceitáveis.                                                  |
| LC-04 | Limites numéricos        | Não estão definidos os menores e maiores valores suportados.                                                |
| LC-05 | Semântica das expressões | Não estão completamente definidas as regras de precedência, associatividade e interpretação dos operadores. |
| LC-06 | Semântica da porcentagem | Não está estabelecido se a porcentagem terá comportamento estritamente matemático ou contextual.            |
| LC-07 | Multiplicação implícita  | Não está definido se expressões como `2π` e `2(3+4)` serão aceitas.                                         |
| LC-08 | Persistência             | Não está definido se histórico, memória e configurações serão preservados entre sessões.                    |
| LC-09 | Interface                | Não estão estabelecidos os requisitos específicos de organização visual e interação.                        |
| LC-10 | Sistemas operacionais    | Não estão definidos os ambientes nos quais a aplicação deverá funcionar.                                    |
| LC-11 | Convenções regionais     | Não estão definidos os idiomas e separadores numéricos suportados.                                          |
| LC-12 | Critérios de aceitação   | Ainda não foram estabelecidas as condições específicas para aprovação de cada requisito.                    |
| LC-13 | Limites das expressões   | Não estão definidos o tamanho máximo das expressões e a complexidade de cálculo admitida.                   |
| LC-14 | Escopo matemático        | Não está estabelecido se funções estatísticas, números complexos e resolução de equações serão necessários. |



## 6. Decisões a serem tomadas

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



## 7. Priorização inicial dos requisitos

Para evitar que todas as funcionalidades sejam consideradas igualmente necessárias, proponho três níveis de prioridade.

| Prioridade   | Finalidade                                                   | Requisitos                                                |
| ------------ | ------------------------------------------------------------ | --------------------------------------------------------- |
| Essencial    | Constituir o núcleo matemático e operacional da calculadora. | RF-01 a RF-07, RF-09, RF-10, RF-12 a RF-22, RF-32 a RF-38 |
| Complementar | Ampliar as capacidades matemáticas e a utilização cotidiana. | RF-08, RF-11, RF-23 a RF-28                               |
| Conveniência | Facilitar a recuperação e a reutilização de operações.       | RF-29 a RF-31                                             |

A classificação deverá ser avaliada em função das necessidades do produto.



## 8. Resultado do mapeamento

| Elemento | Quantidade |
|---|---:|
| Requisitos funcionais | 38 |
| Requisitos não funcionais | 14 |
| Lacunas identificadas | 14 |
| Decisões pendentes | 16 |

### Distribuição dos requisitos funcionais por prioridade

| Prioridade | Quantidade |
|---|---:|
| Essenciais | 27 |
| Complementares | 8 |
| Conveniência | 3 |
| Total | 38 |

Nota: contagem corrigida conforme a classificação do ponto 7, com autorização humana.

