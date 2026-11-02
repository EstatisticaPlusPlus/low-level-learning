# Linguagens de Programação

### Introdução 
Uma linguagem de programação é uma linguagem que expressa instruções a serem executadas por um computador ou, de maneira mais geral, um sistema operacional. Como em linguagens humanas, linguagens de proramação devem seguir regras específicas para garantir que a comunicação seja realizada. Nesse sentido, suas aplicações são amplas, variando de processamento de dados a elaborações de serviços de rede. 
Um dos objetivos das linguagens de programação é facilitar a comunicação entre o programador e o computador. Comumente, linguagens de programação trazem abstrações das instruções dadas às maquinas, aproximando as da linguagem humana natural, para facilitar a compreensão e escrita do código por parte do programador. Este capítulo explicará diversos conceitos relacionados às linguagens de programação. 

### Classificações
Toda linguagem de programação possui ao menos três características: Nível de abstração, paradigmas de programação e forma de execução. 

#### Nível de Abstração

Essa classificação se refere a proximidade que a linguagem oferece ao programador com a máquina.

Linguagem de baixo nível: linguagens de baixo nível são mais próximas ao funcionamento das máquinas. Permitem que recursos da máquina (memória, registradores, alocação) sejam acessados diretamento pelo programador. Possuem poucas abstrações e exigem conhecimento acerca do funcionamento do hardware. Como estão associados a um hardware específico, têm pouca portibilidade: um código que funciona numa arquitetura pode não funcionar outra. O principal exepmlo de linguagem de baixo nível é a linguagem Assembly. 

``` 
xor ecx, ecx       ; Zera o registrador ecx (ecx = 0)
loop_inicio:
inc ecx            ; Incrementa ecx em 1 (ecx = ecx + 1)
cmp ecx, 0xa       ; Compara o valor de ecx com 0xA (10 em decimal)
jl loop_inicio     ; Se for menor (Jump Less), volta para 'loop_inicio'

```
O exemplo de linguagem Assembly acima conta de 0 a 10 definindo um loop. Como é possível observar, essa linguagem lida diretamente com a imputação e limpeza de valores em registradores e tem instruções pouco indtuitivas, sendo necessários conhecer bem seus significados e aplicações para utilizá-las. 

Linguagem de médio nível: linguagens de médio nível fornecem mais abstrações, porém ainda assim permitem que o programador tenha acesso a recursos das máquinas. Um exemplo disso são as linguagens C e C++, que têm recursos como ponteiros que permitem armazenar endereços de memórias de outras variáveis. Além disso, como o Assembly, a linguagem C permite a manipulação de registradores e operações bit a bit. Entretanto, diferentemente do Assembly, a linguagem C abstrai funções como laços de repetição e operações aritméticas, não sendo necessário declarar as operações de registrador acima.

Linguagem de alto nível: linguagens de alto nível são totalmente abstratas e tem gerenciamento de memória automático. O programador limita-se a implementação lógica do programa, sem preocupar-se com gereciamento de memória. Linguagens como Java, JavaScript e Python usam o recurso do Garbage Collector, que, de maneira simplificada, identifica recursos na memória que não estão sendo mais usados (sem referência ativa) e os elimina. 

#### Paradigma

Essa classificação se refere à lógica de programação explicada pela sintaxe da linguagem. 

Programação procedural: A lógica de programação se refere ao uso de procedimentos e instruções sequenciais. O computador executa ordens e comandos de maneira sequencial e contém blocos reutilizáveis (funções) que são chamados ao longo do programa para evitar repetições. Permite a definição de variáveis, que podem ser globais ou locais, e a separação do programa em módulos. Linguagens como C, Fortran e Pascal são linguagens procedurais. 

Programação orientada a objetos: Este tópico terá um capítulo separado, mas, de maneira simples, a lógica de programação envolve o uso de objetos e classes. Classes descrevem o tipo de dado e um conjunto de características e comportamentos comuns. Objetos são materializações das classes, e ocupam espaço na memória. Por exemplo, a classe Carro poderia ter os atributos marca, ano, cor, modelo, e o objeto Kombi poderia ser uma instância de classe com os atributos marca = Volkswagen, ano = 1977, cor = azul, modelo = Clipper. Este paradigma de programação foi popularizado pela linguagem C++.

Programação funcional: Este paradigma de programação baseia-se no conceito de função matemática. Na matemática, uma função é uma aplicação que, ao receber um ou mais dados, retorna somente um dado. É baseado na composição de funções, que funcionam como árvores de dados, ligando um dado a outro. A principal característica desse paradigma é sua estacicidade, ou seja, não é possível modificar dados após a sua criação. Abaixo, temos um exemplo em Python que busca calcular o quadrado de cada número par de uma lista. 

```
numeros = [1,2,3,4,5,6,7,8]
pares = filter(lambda x : x % 2 == 0, numeros)
quadrados = map(lambda x: x**2, pares)
print(list(quadrados))

```

A saída é: ``` [4, 16, 36, 64] ```

As funções anônimas lambda forma utilizadas para a aplicação desse paradigma. Filter é uma função que retorna apenas os valores as quais a função lambda definida retorna True. Map é uma função que retorna a imagem da função para os valores recebidos. 

Buscando esse resultado de forma procedural, em Python, teríamos: 

```
numeros = [1, 2, 3, 4, 5, 6, 7, 8]
quadrados = []

for numero in numeros:
    if numero % 2 == 0:
        quadrado = numero ** 2
        quadrados.append(quadrado)

    else:
        continue

print(quadrados)

```
Aqui, observa-se um conceito interessante: a linguagem Python é uma linguagem multiparadigma, ou seja, permite utilizar mais de um paradigma de programação.


Programação lógica: Este paradigma de programação é baseado na linguagem lógica da matemática. Um problema lógico envolve obter conclusões a partir de hipóteses dadas. Nesse sentido, um programa em programação lógica precisa de hipóteses e regras (que irão relacionar os fatos). Por meio de mecanismos de inferências e consultas ao programa, ele é capaz de retornar afirmações baseadas nas hipóteses e na forma como se relacionam. 

Abaixo, observa-se um exemplo clássico na linguagem Prolog: 

``` 
% Hipoteses
pai(joao, maria).
pai(carlos, joao).

% Regra: X eh avo de Y se X eh pai de Z e Z eh pai de Y
avo(X, Y) :- pai(X, Z), pai(Z, Y). 

```


Se for feita a consulta ``` ?- avo(carlos, maria). ```, o programa retornará verdadeiro, pois Carlos é pai de João que é pai de Maria. 

Programação declarativa: Este é um paradigam de programação que desecreve o resultado desejado, sem necessariamente explicar como obtê-lo. O principal exemplo de linguagem declarativa é a Structured Query Language (SQL). Esta linguagem é usada principalmente para visualizar bancos de dados, aplicando filtros para selecionar os dados desejado. 

```
SELECT codigo, nome 
FROM clientes 
WHERE uf = 'SP';

```
O código em SQL acima seleciona as entradas das colunas codigo e nome da tabela clientes, nas linhas onde a coluna uf é igual a SP. 

#### Forma de execução

Essa classificação se refere à forma como o programa é executado pelo computador. 

Linguagens compiladas: o código fonte é transformado num código objeto, o qual é executado pelo computador. Esse processo é feito por outro programa chamado compilador. Caso haja outras bibliotecas sendo importadas no código fonte, o código objeto passa pelo processo de linkagem e então é criado o executável. Linguagens como C e C++ são linguagens compiladas, o que lhes garante muita rapidez. O conceito de compilação será bastante explorado ao longo deste curso. 

Linguagens interpretadas: o código fonte é lido e executado linha por linha por um programa chamado interpretador. A vantagem de linguagens interpretadas é a portabilidade, uma vez que podem ser executados em qualquer máquina onde o interpretador esteja instalado. 

Existem diversas outras variações dos dois métodos descritos acima, como compilação Just-in-Time e em máquinas vituais. 

### Conclusões

Observa-se que as linguagens de programação todas têm a mesma finalidade: possibilitar o programador a interagir com a máquina. Entretanto, existem diversas formas desse objetivo ser alcançado, podendo ser de forma mais próxima à máquina ou à lógica humana, por meio de instruções, características ou métodos matemáticos. Tais características são combinadas a atenderem à finalidade daquela linguagem. A exemplo, linguagens como JavaScript e PHP são linguagens interpretadas multi-paradigma, utilizadas para desenvolvimento web, ao passo que linguagens compiladas como C e Rust são usadas em desenvolvimento de software e de sistemas de alto desempenho. Conhecer as características de uma linguagem de programação permite melhor uso de tais ferramentas.

### Referências
