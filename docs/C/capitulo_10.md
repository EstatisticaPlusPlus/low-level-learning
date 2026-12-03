---
title: "10. Alocação de Blocos na Gsl"
---

# 10. Alocação de blocos na GSL (GNU Scientific Library)


## 1. Visão geral
O objetivo desta sessão é mostrar uma aplicação prática de ponteiros e mostrar uma biblioteca que automatiza o uso de funções de alocação no contexto das estruturas de dados.

Na GSL, um **bloco** (`gsl_block`) é a estrutura mais básica de armazenamento de dados: um array contíguo de elementos com o seu tamanho. Vetores (`gsl_vector`) e matrizes (`gsl_matrix`) são construídos *em cima* de blocos, funcionando como "visões" sobre a memória que o bloco possui. 

A biblioteca precisa oferecer blocos para vários tipos numéricos (`char`, `int`, `float`, `double`, `complex` etc.). Em vez de escrever o mesmo código dezenas de vezes, a GSL usa um **sistema de templates baseado no pré-processador C**.

---

## 2. A estrutura de dados

O arquivo `gsl_block_char.h` mostra a implementação de um bloco que armazena dados do tipo `char`:

```c
struct gsl_block_char_struct
{
  size_t size;   // número de elementos
  char  *data;   // ponteiro para o array de elementos
};

typedef struct gsl_block_char_struct gsl_block_char;
```

| Campo  | Função                                                      |
|--------|-------------------------------------------------------------|
| `size` | Quantidade de elementos (não de bytes) armazenados no bloco |
| `data` | Ponteiro para a memória contígua que guarda os elementos    |

O bloco é, portanto, o **dono da memória**, ou seja, alocamos e liberamos memória através do bloco.

---

## 3. Funções para os blocos

Cada tipo de bloco possui o mesmo conjunto de funções de alocação, mudando apenas o prefixo/sufixo:

```c
gsl_block_char *gsl_block_char_alloc  (const size_t n);    // aloca sem inicializar
gsl_block_char *gsl_block_char_calloc (const size_t n);    // aloca e zera
void            gsl_block_char_free   (gsl_block_char *b); // libera
```

### Funções de E/S

```c
// Binário (usa o bloco)
int gsl_block_char_fread  (FILE *stream, gsl_block_char *b);
int gsl_block_char_fwrite (FILE *stream, const gsl_block_char *b);

// Texto (usa o bloco)
int gsl_block_char_fscanf  (FILE *stream, gsl_block_char *b);
int gsl_block_char_fprintf (FILE *stream, const gsl_block_char *b, const char *format);

// Versões "raw": operam em arrays crus, com stride
int gsl_block_char_raw_fread  (FILE *stream, char *b, const size_t n, const size_t stride);
// ... (fwrite, fscanf, fprintf análogas)
```

### Acessores

```c
size_t gsl_block_char_size (const gsl_block_char *b); -- devolve o número de elementos alocados
char  *gsl_block_char_data (const gsl_block_char *b); -- retorna o ponteiro para o início da estrutura
```

---

## 4. Como funciona a alocação

O código-fonte de `block_source.c` implementa a lógica genérica. Em essência, o `alloc` faz **duas alocações** na estrutura:

```c
TYPE(gsl_block) *
FUNCTION(gsl_block, alloc) (const size_t n)
{
  TYPE(gsl_block) *b;

  if (n == 0)
    {
      GSL_ERROR_VAL ("block length n must be positive integer",
                     GSL_EINVAL, 0);
    }

  b = (TYPE(gsl_block) *) malloc (sizeof (TYPE(gsl_block)));   // 1) a struct

  if (b == 0)
    {
      GSL_ERROR_VAL ("failed to allocate space for block struct",
                     GSL_ENOMEM, 0);
    }

  b->data = (ATOMIC *) malloc (MULTIPLICITY * n * sizeof (ATOMIC)); // 2) os dados

  if (b->data == 0)
    {
      free (b);   // desfaz a primeira alocação em caso de falha
      GSL_ERROR_VAL ("failed to allocate space for block data",
                     GSL_ENOMEM, 0);
    }

  b->size = n;
  return b;
}
```

1. Alocação da estrutura de controle (metadados)

```C
b = (TYPE(gsl_block) *) malloc (sizeof (TYPE(gsl_block)));
```

Reserva espaço apenas para a struct do bloco (gsl_block_<tipo>), que contém dois campos internos: o inteiro size e o ponteiro data (em sistemas de 64 bits, isso ocupa normalmente 16 bytes — 8 bytes para size_t e 8 bytes para o endereço de memória). Se essa primeira chamada falhar (b == 0), a função aciona o erro GSL_ENOMEM e retorna 0 (NULL).

2. Alocação do buffer contíguo de dados (os elementos em si)

```C
b->data = (ATOMIC *) malloc (MULTIPLICITY * n * sizeof (ATOMIC));
```

Reserva o bloco contínuo de memória onde os valores serão realmente armazenados e grava o endereço inicial desse espaço dentro de b->data. O tamanho total em bytes é calculado multiplicando três fatores definidos pelas macros de template (templates_on.h):

- n: a quantidade de elementos solicitada.

- sizeof(ATOMIC): o tamanho do tipo primitivo base em C (por exemplo, sizeof(double), sizeof(int) ou sizeof(char)).

- MULTIPLICITY: um fator multiplicador que vale 1 para tipos escalares comuns (inteiros, reais, caracteres) e 2 para tipos complexos (gsl_complex, gsl_complex_float, gsl_complex_long_double), já que cada número complexo exige dois valores primitivos contíguos (parte real e parte imaginária).

Pontos importantes:

1. **Duas alocações separadas**: uma para a struct de controle (`size` + `data`) e outra para o array de elementos.
2. **Tratamento de erro em cascata**: se a segunda `malloc` falhar, a primeira é liberada antes de retornar, evitando vazamento de memória.
3. **Erros via GSL**: as falhas são reportadas com `GSL_ERROR_VAL`, que chama o *error handler* da GSL (por padrão, aborta o programa) e retorna `NULL` se o handler for desativado.
4. **`n == 0` é inválido**: não se pode criar um bloco vazio.
5. **`MULTIPLICITY`**: vale 1 para tipos reais e 2 para tipos complexos (parte real e imaginária), de modo que `n` sempre conta *elementos lógicos*, não valores escalares.

### `calloc` e `free`

- `calloc` faz o mesmo que `alloc`, mas depois zera a memória dos dados.
- `free` libera primeiro `b->data` e depois o próprio `b`:

```c
void FUNCTION(gsl_block, free) (TYPE(gsl_block) *b)
{
  if (!b) return;       // seguro para NULL
  free (b->data);
  free (b);
}
```

---

## 5. O mecanismo de templates (`block.c`)

O arquivo `block.c` é o que gera o código para **todos os tipos** de blocos. O padrão se repete para cada tipo:

```c
#define BASE_DOUBLE
#include "templates_on.h"
#include "block_source.c"
#include "templates_off.h"
#undef  BASE_DOUBLE
```

Cada diretiva tem um papel:

| diretiva                     | O que faz                                                                                                   |
|------------------------------|-------------------------------------------------------------------------------------------------------------|
| `#define BASE_DOUBLE`        | Escolhe o tipo base a ser instanciado                                                                       |
| `#include "templates_on.h"`  | Define macros (`TYPE`, `FUNCTION`, `ATOMIC`, `MULTIPLICITY`, `BASE`, `SHORT`…) conforme o `BASE_*` escolhido |
| `#include "block_source.c"`  | Inclui o código genérico, escrito com essas macros; o pré-processador o expande para o tipo escolhido       |
| `#include "templates_off.h"` | Remove (`#undef`) todas as macros, deixando o ambiente limpo                                                |
| `#undef BASE_DOUBLE`         | Libera a escolha para a próxima iteração                                                                    |

### Exemplo de expansão

Com `BASE_DOUBLE`:

```c
TYPE(gsl_block)            →  gsl_block
FUNCTION(gsl_block, alloc) →  gsl_block_alloc
ATOMIC                     →  double
MULTIPLICITY               →  1
```

Com `BASE_CHAR`:

```c
TYPE(gsl_block)            →  gsl_block_char
FUNCTION(gsl_block, alloc) →  gsl_block_char_alloc
ATOMIC                     →  char
MULTIPLICITY               →  1
```

Com `BASE_GSL_COMPLEX`:

```c
TYPE(gsl_block)            →  gsl_block_complex
FUNCTION(gsl_block, alloc) →  gsl_block_complex_alloc
ATOMIC                     →  double
MULTIPLICITY               →  2
```

### Tipos instanciados em `block.c`

| Macro `BASE_*`               | Tipo C                    | Sufixo gerado          |
|------------------------------|---------------------------|------------------------|
| `BASE_DOUBLE`                | `double`                  | *(nenhum)*             |
| `BASE_FLOAT`                 | `float`                   | `_float`               |
| `BASE_LONG_DOUBLE`           | `long double`             | `_long_double`         |
| `BASE_INT` / `BASE_UINT`     | `int` / `unsigned`        | `_int` / `_uint`       |
| `BASE_LONG` / `BASE_ULONG`   | `long` / `unsigned long`  | `_long` / `_ulong`     |
| `BASE_SHORT` / `BASE_USHORT` | `short` / `unsigned short`| `_short` / `_ushort`   |
| `BASE_CHAR` / `BASE_UCHAR`   | `char` / `unsigned char`  | `_char` / `_uchar`     |
| `BASE_GSL_COMPLEX`           | `gsl_complex`             | `_complex`             |
| `BASE_GSL_COMPLEX_FLOAT`     | `gsl_complex_float`       | `_complex_float`       |
| `BASE_GSL_COMPLEX_LONG`      | `gsl_complex_long_double` | `_complex_long_double` |

> Observação: para `double`, o nome é simplesmente `gsl_block` (sem sufixo), por ser o tipo padrão.

---

## 6. Os headers por tipo

O header `gsl_block_char.h` (e seus equivalentes `gsl_block_double.h`, `gsl_block_int.h` etc.) é **gerado pelo mesmo princípio**, a partir de um template. Por isso todos têm exatamente a mesma estrutura, mudando só o tipo.

O header `gsl/gsl_block.h`, incluído em `block.c`, é um *agregador*: inclui todos os headers específicos por tipo.

Detalhes do header:

- `__BEGIN_DECLS` / `__END_DECLS`: envolvem as declarações em `extern "C" { ... }` quando compilado em C++, garantindo compatibilidade de *linkagem*.
- *Include guard* `__GSL_BLOCK_CHAR_H__`: evita inclusão múltipla.

---

## 7. Exemplo de uso

```c
#include <stdio.h>
#include <gsl/gsl_block.h>

int main(void)
{
    gsl_block *b = gsl_block_alloc(5);   // bloco de 5 doubles

    for (size_t i = 0; i < b->size; i++)
        b->data[i] = i * 1.5;

    gsl_block_fprintf(stdout, b, "%g");

    gsl_block_free(b);
    return 0;
}
```

Para `char`:
o ponteiro "b" armazena o endereço inicial da estrutura. `gsl_block *b = gsl_block_alloc(5);` 

Para percorrer e ler os elementos de um gsl_block manualmente, utiliza-se um laço for com um índice `size_t i` variando de 0 até `b->size - 1` (condição i < b->size), acessando cada valor do array contíguo na memória por meio de `b->data[i]` — usando a mesma indexação da escrita mostrada no código, mas lendo o conteúdo em variáveis, cálculos ou chamadas como printf (ou empregando as funções acessoras `gsl_block_size(b)` e `gsl_block_data(b)[i]`). Alternativamente, quando o objetivo é apenas ler e exibir todos os dados sequencialmente em um fluxo de saída como o terminal, a própria biblioteca oferece a função `gsl_block_fprintf(stdout, b, "%g")`, que percorre internamente o bloco inteiro e imprime cada elemento de acordo com o formato especificado.

```c
gsl_block_char *bc = gsl_block_char_calloc(10);  // 10 chars zerados
/* ... */
gsl_block_char_free(bc);
```

Compilação:

```bash
gcc exemplo.c -o exemplo -lgsl -lgslcblas -lm
```

---

## 8. Relação com vetores e matrizes

Na arquitetura da GSL, o `gsl_block` representa apenas a **camada física** de armazenamento (um *buffer* linear e contíguo de bytes na *heap*), enquanto `gsl_vector` e `gsl_matrix` atuam como **camadas lógicas** que interpretam esses dados e disponibilizam funções para a manipulação desses dados dos blocos. Essa separação permite que múltiplas estruturas compartilhem o mesmo bloco de memória sem duplicação de dados.

```
gsl_vector (owner = 1) ──┐
                         ├──► gsl_block ──► [ d0 | d1 | d2 | d3 | d4 | d5 ]
gsl_vector_view (owner = 0) ─┘                   ▲         ▲
                                                 └─────────┘ (acesso via offset/stride)
```

### Vetores (`gsl_vector`)

A estrutura `gsl_vector` encapsula um ponteiro para o bloco subjacente e os metadados necessários para percorrer os elementos em uma dimensão:

* **`size`:** número de elementos lógicos do vetor.
* **`stride`:** o salto (passo) na memória entre um elemento e o próximo. Em um vetor recém-alocado, `stride = 1` (elementos adjacentes).
* **`data`:** ponteiro para o primeiro elemento lógico do vetor.
* **`block` e `owner`:** ponteiro para o `gsl_block` associado e a *flag* de propriedade.

Quando `gsl_vector_alloc(n)` é chamada, ela invoca `gsl_block_alloc(n)` internamente, aponta `data` para `block->data`, define `stride = 1` e marca **`owner = 1`**, indicando que esse vetor é o responsável por aquela memória. O elemento de índice `i` é sempre localizado em `data[i * stride]`.

### Matrizes (`gsl_matrix`)

A GSL armazena matrizes em ordem *row-major* (linha por linha, seguindo o padrão da linguagem C) dentro de um **único `gsl_block` unidimensional** de tamanho `size1 * size2`:

* **`size1` e `size2`:** número de linhas e de colunas, respectivamente.
* **`tda` (*Trailing Dimension*):** largura física de uma linha completa na memória. Em uma matriz independente criada via `gsl_matrix_alloc(n1, n2)`, tem-se `tda = size2` e `owner = 1`.
* **Mapeamento 2D → 1D:** o acesso ao elemento da linha `i` e coluna `j` é traduzido para o deslocamento linear `data[i * tda + j]`.

```c
#include <stdio.h>
#include <gsl/gsl_matrix.h>

int main(void)
{
    gsl_matrix *m = gsl_matrix_alloc(2, 3);

    // Preenchendo via API da GSL
    double valores[2][3] = {{10, 20, 30}, {40, 50, 60}};
    for (size_t i = 0; i < m->size1; i++)
        for (size_t j = 0; j < m->size2; j++)
            gsl_matrix_set(m, i, j, valores[i][j]);

    // Acesso equivalente feito diretamente no buffer 1D:
    size_t i = 1, j = 2;
    double elem = m->data[i * m->tda + j]; // m->data[1 * 3 + 2] -> m->data[5]

    printf("Elemento (%zu, %zu) = %g\n", i, j, elem); // Imprime 60

    gsl_matrix_free(m);
    return 0;
}
```

### Subvetores, submatrizes e *Views* (`owner = 0`)

Na GSL, uma *view* é uma estrutura leve criada na *stack* que permite manipular fatias (*slices*) de memória já existente como se fossem vetores ou matrizes independentes, sem alocar novos `gsl_block` na *heap* e **com custo zero de cópia**:

* **Propriedade e ciclo de vida (`owner = 0`):** A *view* aponta diretamente para o interior do *buffer* `data` de um bloco já existente e recebe `owner = 0`. Por não ser dona da memória, nunca deve ser passada para `gsl_vector_free` ou `gsl_matrix_free`, e qualquer alteração feita nela modifica imediatamente os dados originais.

```c
gsl_vector *v = gsl_vector_alloc(4);
    gsl_vector_set_all(v, 10.0); // [10, 10, 10, 10]

    // Cria uma view: aponta para o bloco de 'v', mas com owner = 0
    gsl_vector_view view = gsl_vector_subvector(v, 1, 2);

    printf("Owner original: %d | Owner view: %d\n", v->owner, view.vector.owner);

    // Alterar a view modifica diretamente o vetor original
    gsl_vector_set(&view.vector, 0, 99.0);
    printf("v[1] após alterar view[0]: %g\n", gsl_vector_get(v, 1)); // Imprime 99

    // Apenas o vetor dono (owner = 1) deve ser liberado; nunca libere a view
    gsl_vector_free(v);
    return 0;
```

* **Subvetores e `stride`:** Funções como `gsl_vector_subvector` deslocam o ponteiro `data` para o início do recorte e definem o passo (`stride`) entre elementos, acessando cada posição lógica via `data[k * stride]`.

```c
    gsl_vector *v = gsl_vector_alloc(6);
    for (size_t i = 0; i < 6; i++)
        gsl_vector_set(v, i, (i + 1) * 10.0); // [10, 20, 30, 40, 50, 60]

    // Subvetor começando no índice 0, com passo (stride) = 2 e 3 elementos
    gsl_vector_view pares = gsl_vector_subvector_with_stride(v, 0, 2, 3);

    printf("Stride da view: %zu\n", pares.vector.stride); // 2
    for (size_t k = 0; k < pares.vector.size; k++)
    {
        // Internamente acessa pares.vector.data[k * 2] -> 10, 30, 50
        printf("pares[%zu] = %g\n", k, gsl_vector_get(&pares.vector, k));
    }

    gsl_vector_free(v);
    return 0;
```

* **Colunas de matrizes (`gsl_matrix_column`):** Como matrizes em C seguem o layout *row-major* (linha por linha), extrair uma coluna sem cópia é feito criando uma *view* de vetor com `size = m->size1` e **`stride = m->tda`**, fazendo cada avanço saltar uma linha inteira na memória física.

```c
// Matriz 3x4 (size1 = 3, size2 = 4, tda = 4)
    gsl_matrix *m = gsl_matrix_alloc(3, 4);
    for (size_t i = 0; i < 3; i++)
        for (size_t j = 0; j < 4; j++)
            gsl_matrix_set(m, i, j, i * 4 + j);
    /* Matriz:
       [ 0  1  2  3 ]
       [ 4  5  6  7 ]
       [ 8  9 10 11 ] */

    // Extrai a coluna 1 como vetor sem copiar memória
    gsl_vector_view col = gsl_matrix_column(m, 1);

    printf("size = %zu | stride = %zu (igual a m->tda)\n",
           col.vector.size, col.vector.stride);

    for (size_t k = 0; k < col.vector.size; k++)
        printf("col[%zu] = %g\n", k, gsl_vector_get(&col.vector, k)); // 1, 5, 9

    gsl_matrix_free(m);
```

* **Submatrizes e preservação do `tda`:** Ao recortar uma submatriz via `gsl_matrix_submatrix` a partir de `(i, j)`, o ponteiro `data` é deslocado para `&m->data[i * m->tda + j]` e `size1`/`size2` assumem as dimensões do recorte, mas **`tda` permanece igual ao da matriz original** para manter o alinhamento correto entre as linhas.

```c
gsl_matrix *m = gsl_matrix_alloc(3, 4);
    for (size_t i = 0; i < 3; i++)
        for (size_t j = 0; j < 4; j++)
            gsl_matrix_set(m, i, j, i * 4 + j);

    // Recorta submatriz 2x2 a partir da posição (1, 1):
    // [ 5  6 ]
    // [ 9 10 ]
    gsl_matrix_view sub = gsl_matrix_submatrix(m, 1, 1, 2, 2);

    printf("Submatriz: size1 = %zu, size2 = %zu, tda = %zu\n",
           sub.matrix.size1, sub.matrix.size2, sub.matrix.tda);

    // Lê elemento (1, 0) da submatriz -> sub.matrix.data[1 * 4 + 0] = 9
    printf("sub(1, 0) = %g\n", gsl_matrix_get(&sub.matrix, 1, 0));

    gsl_matrix_free(m);
```

* ***Views* sobre arrays nativos em C (`gsl_vector_view_array`):** Encapsula um *array* comum da linguagem C dentro de uma interface compatível com a GSL, mantendo `block = NULL` e `owner = 0`.

```c
// Array nativo comum em C
    double arr[4] = {2.0, 4.0, 6.0, 8.0};

    // Encapsula o array C em uma interface gsl_vector sem alocar gsl_block
    gsl_vector_view v = gsl_vector_view_array(arr, 4);

    printf("block = %p | owner = %d\n", (void *)v.vector.block, v.vector.owner);

    // Aplica operação da GSL diretamente sobre o array C
    gsl_vector_scale(&v.vector, 0.5); // Multiplica todos os elementos por 0.5

    printf("Array C modificado: ");
    for (size_t i = 0; i < 4; i++)
        printf("%g ", arr[i]); // 1 2 3 4
    printf("\n");

    // Não há gsl_vector_free: a memória pertence ao array C 'arr'
```

| Operação | Função | Configuração interna da *View* | `block` / `owner` |
| :--- | :--- | :--- | :--- |
| **Subvetor** | `gsl_vector_subvector` | `data` deslocado; `stride` mantido | Bloco original / `0` |
| **Coluna de matriz** | `gsl_matrix_column` | `size = size1`; `stride = tda` | Bloco original / `0` |
| **Submatriz** | `gsl_matrix_submatrix` | `data` em `(i, j)`; `tda` original mantido | Bloco original / `0` |
| **Array C nativo** | `gsl_vector_view_array` | `data` aponta para o *array* C | `NULL` / `0` |
### Ciclo de vida e liberação de memória

Como várias *views* podem apontar simultaneamente para o mesmo `gsl_block`, a destruição é controlada estritamente pelo campo `owner`:

* Ao chamar `gsl_vector_free(v)` ou `gsl_matrix_free(m)`, a biblioteca verifica se `owner == 1`. Apenas nesse caso ela executa `gsl_block_free` para devolver o *buffer* de dados e a estrutura do bloco ao sistema operacional.
* Se `owner == 0`, o bloco é preservado intacto, garantindo que a liberação de uma *view* nunca invalide a memória do vetor ou da matriz principal.

---



> **Nota:** Essa seção é baseada na biblioteca `gsl-2.8`.
