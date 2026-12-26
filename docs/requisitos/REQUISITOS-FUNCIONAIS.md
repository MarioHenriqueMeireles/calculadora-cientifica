## 2. Requisitos funcionais

## Sumário

- [2.1. Operações matemáticas](#21-operações-matemáticas)
- [2.2. Manipulação de expressões](#22-manipulação-de-expressões)
- [2.3. Configuração e apresentação](#23-configuração-e-apresentação)
- [2.4. Memória e histórico](#24-memória-e-histórico)
- [2.5. Interação e tratamento de erros](#25-interação-e-tratamento-de-erros)
- [Voltar à delegação](DELEGACAO-02.md)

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
