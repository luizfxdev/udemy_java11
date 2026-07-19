# Explicação do Programa: Verificação de Intervalos

## Código atual

```java
import java.util.Scanner;

public class Intervalo {
    
    public static void main(String[] args) {
        
        try (Scanner sc = new Scanner(System.in)) {
            double valor = sc.nextDouble();
            
            if (valor >= 0 && valor <= 25) {
                System.out.println("Intervalo [0,25]");
            }
            else if (valor > 25 && valor <= 50) {
                System.out.println("Intervalo (25,50]");
            }
            else if (valor > 50 && valor <= 75) {
                System.out.println("Intervalo (50,75]");
            }
            else if (valor > 75 && valor <= 100) {
                System.out.println("Intervalo (75,100]");
            }
            else {
                System.out.println("Fora de intervalo");
            }
        }
    }
}
```

---

## Análise linha por linha

### `import java.util.Scanner;`
Importa a classe `Scanner` do pacote `java.util`. Necessária para ler dados da entrada (teclado).

### `public class Intervalo {`
Define a classe `Intervalo`. O arquivo deve se chamar `Intervalo.java`.

### `public static void main(String[] args) {`
Método principal, ponto de entrada da aplicação.

### `try (Scanner sc = new Scanner(System.in)) {`
Cria um Scanner chamado `sc`, apontando para a entrada padrão (teclado).

Usa `try-with-resources` para garantir fechamento automático do Scanner.

### `double valor = sc.nextDouble();`
Lê um **número decimal** da entrada e armazena em `valor`.

**Por que `double`?** O exercício trabalha com valores decimais (25.01, 25.00, etc.)

---

## ?? Conceito: Intervalos Matemáticos

### Notação de intervalos

Em matemática, existem dois tipos de parênteses/colchetes:

| Símbolo | Nome | Significado |
|---------|------|-------------|
| `[` ou `]` | Colchete | **Inclui** o valor (fechado) |
| `(` ou `)` | Parêntese | **Exclui** o valor (aberto) |

### Exemplos de intervalos

| Intervalo | Significado | Operador |
|-----------|-------------|----------|
| `[0,25]` | De 0 até 25, **incluindo ambos** | `0 <= x <= 25` |
| `(25,50]` | Maior que 25 até 50, **incluindo 50** | `25 < x <= 50` |
| `(50,75]` | Maior que 50 até 75, **incluindo 75** | `50 < x <= 75` |
| `(75,100]` | Maior que 75 até 100, **incluindo 100** | `75 < x <= 100` |

### Visualização dos intervalos

```
0 ??????????????????????????????????????????????????? 100
???????????????????????????????????????????????????????????
[0,25]         (25,50]        (50,75]        (75,100]
?               o              o              o
(inclui 0)      (exclui 25)    (exclui 50)   (exclui 75)
                ?              ?              ?
             (inclui 50)    (inclui 75)    (inclui 100)
```

---

## Estrutura condicional com 5 caminhos

Este programa testa **5 condições diferentes**:

```
if (condição 1) { ... }
else if (condição 2) { ... }
else if (condição 3) { ... }
else if (condição 4) { ... }
else { ... }  // padrão
```

Apenas **um bloco** será executado.

---

## Análise de cada intervalo

### Intervalo 1: [0,25]

```java
if (valor >= 0 && valor <= 25) {
    System.out.println("Intervalo [0,25]");
}
```

**Condição:** `valor >= 0 AND valor <= 25`

**Significado:** Valor **maior ou igual a 0 E menor ou igual a 25**

| Operador | Significado |
|----------|-------------|
| `>=` | maior ou igual |
| `<=` | menor ou igual |
| `&&` | AND lógico (ambas verdadeiras) |

**Exemplos:**
- `valor = 0` ? `0 >= 0 && 0 <= 25` ? **true** ?
- `valor = 25` ? `25 >= 0 && 25 <= 25` ? **true** ?
- `valor = 25.01` ? `25.01 >= 0 && 25.01 <= 25` ? **false** (25.01 não é <= 25)
- `valor = -1` ? `-1 >= 0 && -1 <= 25` ? **false** (-1 não é >= 0)

---

### Intervalo 2: (25,50]

```java
else if (valor > 25 && valor <= 50) {
    System.out.println("Intervalo (25,50]");
}
```

**Condição:** `valor > 25 AND valor <= 50`

**Significado:** Valor **maior que 25 (não inclui) E menor ou igual a 50 (inclui)**

| Operador | Significado |
|----------|-------------|
| `>` | maior que (exclui o valor) |
| `<=` | menor ou igual (inclui o valor) |

**Exemplos:**
- `valor = 25` ? `25 > 25 && 25 <= 50` ? **false** (25 não é > 25)
- `valor = 25.01` ? `25.01 > 25 && 25.01 <= 50` ? **true** ?
- `valor = 50` ? `50 > 25 && 50 <= 50` ? **true** ?
- `valor = 50.01` ? `50.01 > 25 && 50.01 <= 50` ? **false** (50.01 não é <= 50)

---

### Intervalo 3: (50,75]

```java
else if (valor > 50 && valor <= 75) {
    System.out.println("Intervalo (50,75]");
}
```

**Condição:** `valor > 50 AND valor <= 75`

**Significado:** Valor **maior que 50 (não inclui) E menor ou igual a 75 (inclui)**

---

### Intervalo 4: (75,100]

```java
else if (valor > 75 && valor <= 100) {
    System.out.println("Intervalo (75,100]");
}
```

**Condição:** `valor > 75 AND valor <= 100`

**Significado:** Valor **maior que 75 (não inclui) E menor ou igual a 100 (inclui)**

---

### Fora de intervalo

```java
else {
    System.out.println("Fora de intervalo");
}
```

**Significado:** Se nenhuma condição anterior foi verdadeira, o valor está fora de todos os intervalos.

**Casos:**
- `valor < 0` ? Menor que 0
- `valor > 100` ? Maior que 100

---

## Operador AND (&&) com múltiplas condições

### Tabela de verdade do AND

| Condição 1 | Condição 2 | Resultado |
|-----------|-----------|-----------|
| true | true | **true** |
| true | false | false |
| false | true | false |
| false | false | false |

**Resumo:** AND retorna `true` apenas quando **ambas são verdadeiras**.

### Exemplo com números

```java
valor = 40
valor > 25 && valor <= 50
true   &&    true
         ?
      true  ?
```

```java
valor = 60
valor > 25 && valor <= 50
true   &&    false
         ?
      false  ?
```

---

## Fluxo de execução

```
???????????????????????????????
? java Intervalo              ?
???????????????????????????????
             ?
???????????????????????????????
? Scanner criado              ?
???????????????????????????????
             ?
???????????????????????????????
? Lê: valor (decimal)         ?
???????????????????????????????
             ?
???????????????????????????????
? Testa: valor >= 0 && valor <= 25? ?
???????????????????????????????
             ?
        ???????????
       SIM       NÃO
        ?         ?
   [Imprime    Testa: valor > 25 && valor <= 50?
    [0,25]]     ?
        ?    ?????????
        ?   SIM     NÃO
        ?    ?       ?
        ? [Imprime  Testa: valor > 50 && valor <= 75?
        ? (25,50]]   ?
        ?    ?   ?????????
        ?    ?  SIM     NÃO
        ?    ?   ?       ?
        ?    ? [Imprime Testa: valor > 75 && valor <= 100?
        ?    ? (50,75]]  ?
        ?    ?   ?   ?????????
        ?    ?   ?  SIM     NÃO
        ?    ?   ?   ?       ?
        ?    ?   ? [Imprime [Imprime
        ?    ?   ? (75,100]] Fora...]
        ??????????????????????
             ?
???????????????????????????????
? Scanner fecha automaticamente?
???????????????????????????????
```

---

## Exemplos de execução

### Exemplo 1: valor = 25.01 (Intervalo (25,50])

```
java Intervalo
25.01
```

**Processamento:**
1. `valor = 25.01`
2. Testa: `25.01 >= 0 && 25.01 <= 25` ? ? **false** (25.01 não é <= 25)
3. Testa: `25.01 > 25 && 25.01 <= 50` ? ? **true** ?
4. Imprime: `Intervalo (25,50]`

**Saída:**
```
Intervalo (25,50]
```

---

### Exemplo 2: valor = 25.00 (Intervalo [0,25])

```
java Intervalo
25.00
```

**Processamento:**
1. `valor = 25.00`
2. Testa: `25.00 >= 0 && 25.00 <= 25` ? ? **true** ?
3. Imprime: `Intervalo [0,25]`

**Saída:**
```
Intervalo [0,25]
```

---

### Exemplo 3: valor = 100.00 (Intervalo (75,100])

```
java Intervalo
100.00
```

**Processamento:**
1. `valor = 100.00`
2. Testa: `100.00 >= 0 && 100.00 <= 25` ? ? **false**
3. Testa: `100.00 > 25 && 100.00 <= 50` ? ? **false**
4. Testa: `100.00 > 50 && 100.00 <= 75` ? ? **false**
5. Testa: `100.00 > 75 && 100.00 <= 100` ? ? **true** ?
6. Imprime: `Intervalo (75,100]`

**Saída:**
```
Intervalo (75,100]
```

---

### Exemplo 4: valor = -25.02 (Fora de intervalo)

```
java Intervalo
-25.02
```

**Processamento:**
1. `valor = -25.02`
2. Testa: `-25.02 >= 0 && -25.02 <= 25` ? ? **false** (-25.02 não é >= 0)
3. Testa: `-25.02 > 25 && -25.02 <= 50` ? ? **false**
4. Testa: `-25.02 > 50 && -25.02 <= 75` ? ? **false**
5. Testa: `-25.02 > 75 && -25.02 <= 100` ? ? **false**
6. Executa `else`: Imprime: `Fora de intervalo`

**Saída:**
```
Fora de intervalo
```

---

## Tabela de análise completa

| Valor | [0,25] | (25,50] | (50,75] | (75,100] | Fora | Saída |
|-------|--------|---------|---------|----------|------|-------|
| -25.02 | ? | ? | ? | ? | ? | Fora de intervalo |
| 0 | ? | ? | ? | ? | ? | Intervalo [0,25] |
| 25 | ? | ? | ? | ? | ? | Intervalo [0,25] |
| 25.01 | ? | ? | ? | ? | ? | Intervalo (25,50] |
| 50 | ? | ? | ? | ? | ? | Intervalo (25,50] |
| 50.01 | ? | ? | ? | ? | ? | Intervalo (50,75] |
| 75 | ? | ? | ? | ? | ? | Intervalo (50,75] |
| 75.01 | ? | ? | ? | ? | ? | Intervalo (75,100] |
| 100 | ? | ? | ? | ? | ? | Intervalo (75,100] |
| 100.01 | ? | ? | ? | ? | ? | Fora de intervalo |

---

## Diferença entre < > <= >=

| Operador | Significado | Exemplo |
|----------|-------------|---------|
| `<` | menor que (exclui) | `x < 10` ? 9.99 sim, 10 não |
| `>` | maior que (exclui) | `x > 10` ? 10.01 sim, 10 não |
| `<=` | menor ou igual (inclui) | `x <= 10` ? 10 sim, 10.01 não |
| `>=` | maior ou igual (inclui) | `x >= 10` ? 10 sim, 9.99 não |

---

## Precedência de operadores

```java
valor >= 0 && valor <= 25
```

**Ordem de execução:**
1. `>=` e `<=` (operadores de comparação)
2. `&&` (AND lógico)

Equivalente a:
```java
(valor >= 0) && (valor <= 25)
```

---

## Resumo dos conceitos

- **Intervalos matemáticos**: `[` inclui, `(` exclui
- **if/else if/else if/else**: estrutura com **5 caminhos**
- **Operador AND (&&)**: ambas condições devem ser verdadeiras
- **Operadores de comparação**: `<`, `>`, `<=`, `>=`
- **double**: tipo para números decimais
- **Try-with-resources**: gerencia fechamento automático

---

## Variações possíveis

### Com mensagem mais descritiva

```java
if (valor >= 0 && valor <= 25) {
    System.out.println("Intervalo [0,25] - Intervalo fechado");
}
else if (valor > 25 && valor <= 50) {
    System.out.println("Intervalo (25,50] - Aberto em 25, fechado em 50");
}
// ... etc
```

### Com validação

```java
if (valor < 0 || valor > 100) {
    System.out.println("Fora de intervalo");
}
else if (valor >= 0 && valor <= 25) {
    System.out.println("Intervalo [0,25]");
}
// ... resto do código
```

### Com switch (menos legível para intervalos)

```java
int faixa = (int)(valor / 25);
switch(faixa) {
    case 0:
        if (valor >= 0) System.out.println("Intervalo [0,25]");
        break;
    case 1:
        if (valor > 25) System.out.println("Intervalo (25,50]");
        break;
    // ... etc
}
```

---

## Diferença com exercícios anteriores

| Exercício | Condições | Tipo |
|-----------|-----------|------|
| 7-8 | 2 caminhos | `if/else` |
| 9 | 2 com OR | `if/else` com `\|\|` |
| 10 | 3 caminhos | `if/else if/else` |
| 11 (este) | **5 caminhos** | **`if/else if/else if/else if/else`** |

---



