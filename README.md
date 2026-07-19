# Exercício JAVA - Udemy 11

## Exercícios sobre Estrutura Condicional (if/else if/else if/else if/else)

## Sobre o Exercício

Faça um programa que leia um valor qualquer e apresente uma mensagem dizendo em qual dos seguintes intervalos este valor se encontra: [0,25], (25,50], (50,75], (75,100]. Obviamente se o valor não estiver em nenhum destes intervalos, deverá ser impressa a mensagem "Fora de intervalo".

| Entrada | Saída |
|---------|-------|
| 25.01 | Intervalo (25,50] |
| 25.00 | Intervalo [0,25] |
| 100.00 | Intervalo (75,100] |
| -25.02 | Fora de intervalo |



## Conceitos Principais

### Imports
- `Scanner`: leitura de dados da entrada (teclado)

### Tipo de Dado
- `double`: números decimais

### Estrutura Condicional
- `if`: testa primeira condição
- `else if`: testa condições seguintes
- `else`: valor padrão se nenhuma for verdadeira

### Notação de Intervalos

| Intervalo | Significado | Condição |
|-----------|-------------|----------|
| `[0,25]` | Inclui 0 e 25 | `valor >= 0 && valor <= 25` |
| `(25,50]` | Exclui 25, inclui 50 | `valor > 25 && valor <= 50` |
| `(50,75]` | Exclui 50, inclui 75 | `valor > 50 && valor <= 75` |
| `(75,100]` | Exclui 75, inclui 100 | `valor > 75 && valor <= 100` |

### Operador AND (&&)

| Condição 1 | Condição 2 | Resultado |
|-----------|-----------|-----------|
| true | true | **true** |
| true | false | false |
| false | true | false |
| false | false | false |

**Resumo:** AND retorna `true` apenas quando ambas são verdadeiras.

### Operadores de Comparação

| Operador | Significado |
|----------|-------------|
| `>=` | maior ou igual (inclui) |
| `<=` | menor ou igual (inclui) |
| `>` | maior que (exclui) |
| `<` | menor que (exclui) |



## Resumo dos Conceitos

- **Intervalos matemáticos**: `[` inclui o valor, `(` exclui o valor
- **5 caminhos diferentes**: if/else if/else if/else if/else
- **Operador AND (&&)**: ambas as condições devem ser verdadeiras
- **Operadores de comparação**: `>=`, `<=`, `>`, `<`
- **double**: tipo para valores decimais
