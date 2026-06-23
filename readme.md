# Atividade 6 — Estrutura de Dados I: Pilhas

## Estrutura do Projeto

```
Atividade6/
├── readme.md
└── src/
    ├── Main.java
    ├── blocoa/
    │   ├── Questao1_StackComDuasFilas/
    │   │   └── QueueBasedStack.java
    │   ├── Questao2_EnsureCapacity/
    │   │   └── ArrayStack.java
    │   └── Questao3_DualStack/
    │       └── DualStack.java
    └── blocob/
        ├── Questao4_LinkedStackPush/
        │   ├── Node.java
        │   └── LinkedStack.java
        ├── Questao5_RemoveElement/
        │   └── StackOperations.java
        └── Questao6_Palindromo/
            └── PalindromeChecker.java
```

## Questões Implementadas

### Bloco A — Abordagens Estáticas

| # | Questão | Classe | Descrição |
|---|---------|--------|-----------|
| 1 | Pilha com Duas Filas | `QueueBasedStack<T>` | Simula uma pilha LIFO usando exclusivamente duas instâncias de `Queue`. O `push` transfere todos os elementos para a fila auxiliar, garantindo `pop` e `top` em O(1). |
| 2 | ensureCapacity | `ArrayStack<T>` | Pilha baseada em array com redimensionamento automático. Quando o vetor atinge o limite, `ensureCapacity()` dobra a capacidade e copia os elementos via `System.arraycopy`. |
| 3 | DualStack | `DualStack` | Duas pilhas coexistindo em um único vetor de tamanho fixo V. Pilha A cresce da esquerda para a direita; Pilha B cresce da direita para a esquerda. Overflow ocorre apenas quando as pilhas se chocam. |

### Bloco B — Abordagens Dinâmicas

| # | Questão | Classe | Descrição |
|---|---------|--------|-----------|
| 4 | LinkedStack Push O(1) | `LinkedStack<T>` + `Node<T>` | Pilha encadeada com inserção na cabeça da lista. O novo nó aponta para o topo antigo, garantindo custo estritamente constante O(1) em todas as operações. |
| 5 | removeElement | `StackOperations` | Remove a primeira ocorrência de um elemento usando apenas `push()`, `pop()` e `isEmpty()`. Utiliza uma pilha auxiliar como buffer para preservar a ordem relativa dos demais elementos. |
| 6 | Palíndromo | `PalindromeChecker` | Verifica se uma string é palíndromo utilizando uma `LinkedQueue` para leitura na ordem original e uma `LinkedStack` para leitura invertida, esvaziando ambas de forma coordenada. |

## Complexidade das Operações

| Estrutura | push | pop | top | Espaço |
|-----------|------|-----|-----|--------|
| QueueBasedStack | O(n) | O(1) | O(1) | O(n) |
| ArrayStack | O(1) amortizado | O(1) | O(1) | O(n) |
| DualStack | O(1) | O(1) | O(1) | O(V) fixo |
| LinkedStack | O(1) | O(1) | O(1) | O(n) |

| Operação Avulsa | Tempo | Espaço |
|-----------------|-------|--------|
| removeElement | O(n) | O(n) |
| isPalindrome | O(n) | O(n) |

## Como Compilar e Executar

### Compilação

```bash
javac -d out src/blocoa/Questao1_StackComDuasFilas/QueueBasedStack.java \
             src/blocoa/Questao2_EnsureCapacity/ArrayStack.java \
             src/blocoa/Questao3_DualStack/DualStack.java \
             src/blocob/Questao4_LinkedStackPush/Node.java \
             src/blocob/Questao4_LinkedStackPush/LinkedStack.java \
             src/blocob/Questao5_RemoveElement/StackOperations.java \
             src/blocob/Questao6_Palindromo/PalindromeChecker.java \
             src/Main.java
```

### Execução

```bash
java -cp out Main
```

### Saída Esperada

```
=== QUESTAO 1: Pilha com Duas Filas ===
Topo: 30
Pop: 30
Pop: 20
Vazia? false
Pop: 10
Vazia? true

=== QUESTAO 2: ArrayStack com ensureCapacity ===
Capacidade inicial: 3
Capacidade antes do 4o push: 3
Capacidade apos redimensionamento: 6
Topo: D
Tamanho: 4

=== QUESTAO 3: DualStack ===
Topo A: 3
Topo B: 7
Tamanho A: 3
Tamanho B: 3
Overflow detectado: Estouro: as pilhas se chocaram

=== QUESTAO 4: LinkedStack Push O(1) ===
Topo: Topo
Pop: Topo
Novo Topo: Meio
Tamanho: 2

=== QUESTAO 5: removeElement ===
Topo antes: 40
Removeu 20? true
Topo depois: 40
Ordem apos remocao: 40 30 10

=== QUESTAO 6: Palindromo ===
"arara" -> true
"Java" -> false
"A man a plan a canal Panama" -> true
"OpenAI" -> false
```
