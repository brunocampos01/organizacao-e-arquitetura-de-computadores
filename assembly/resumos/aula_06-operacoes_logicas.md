# Aula 06 - Operações lógicas

<img src="../../img/06.01.png" />

#### Shifts (deslocamentos)
Eles movem todos os bits de um word para a direita ou esquerda.

Ex)
<br/>
<img src="../../img/ex1.png"/>

```
sll - shift left logical
sll $t2, $s0, 4
```
<br/>
OBS: o 4 representa quantos bits deslocados, neste caso 9 x 2^4 = 144 .

<img src="../../img/ex2.png"/>

Caso fosse feito `srl` (shift right logical) seria o mesmo que dividir por 2^4 (para números sem sinal).


#### AND
- Só dá 1 se todos os bits são 1.
- Ele compara bit-a-bit

<img src="../../img/ex3.png"/>

Ele pode ser usado para mascarar alguns bits, pois ele força 0s.

#### OR
- Só é falso se todos são falsos.
- Ele compara bit-a-bit

#### NOR
- O MIPS não tem instrução NOT: usa-se `nor $t0, $s0, $zero` (NOT $s0).
- NOR= NOT + OR
- É 1 somente se ambos os bits forem 0.
- `a = ¬ (b|c)`

Exemplos:
```mips
and $s4, $s1, $s0

nor $t0, $s0, $zero

and $s5, $s1, $t0
```

Aplicação: `subrede = ip & submascara` e `hospedeiro = ip & ~submascara`.


### Bizus!
Se a questão der o código em assembly e pedir para converter em linguagem de alto nível.

<img src="../../img/op.png"/>

Sabendo que os registradores $s0, $s1, $s2 e $s3 correspondem às variáveis x, y, z e resposta.
1 .Escreva como comentário (#) do lado de cada linha uma forma de mais fácil compreensão.

<img src="../../img/op2.png"/>

2 .Substitua a última linha pelas variáveis dadas na questão.

<img src="../../img/op3.png"/>

Quando temos array com constantes `Array_A[ 5 ]` pode ser transformado em lw simples, mas quando há  array com variáveis `Array_B[ Array_A[ 5 ] + 17 ]` será preciso determinar o endereço.

Para isso, será preciso executar 4 passos.

1. Fazer a operação que há dentro do array

<img src="../../img/temp1.png"  align="center" height=auto width=30%/>

|   |   |   |   |   |   |   | Última posição |
|---|---|---|---|---|---|---|----------------|
|   |   |   |   |   |   |   | Temp_2         |


`$a1 = Array_B`

Depois

|   |   |   |   |   |   |   |  Última posição   |
|---|---|---|---|---|---|---|-------------------|
|   |   |   |   |   |   |  Temp_2 |             |


2. Deslocar o índice 2 bits para a esquerda (`sll ..., 2`), ou seja, multiplicar por 4 (1 word = 4 bytes).

<img src="../../img/aula06-1.png"  align="center" height=auto width=30%/>


3. Somar o deslocamento do conteúdo interno desse array ao próprio array.

<img src="../../img/aula06.png"  align="center" height=auto width=30% />

Desta forma este array_B está pronto para ser trabalhado como um array simples.

4. Agora carregue o endereço dele (do array) no registrador, da mesma forma q um array simples.

<img src="../../img/op111.png"  align="center" height=auto width=30%/>


---

#### Exercícios
Considere que o endereço do array NotasDosAlunos se encontra no registrador $s0 e que a variável nota se encontra no registrador $s7.

Escolha a sequência de instruções em linguagem de montagem que melhor representa a tradução do código abaixo feita por um compilador.

nota = NotasDosAlunos[40] + 10

```mips
lw   $t0, 160($s0)    # $t0 = NotasDosAlunos[40]  (40 * 4 = 160)
addi $s7, $t0, 10     # nota = $t0 + 10
```

Outro exemplo: `filho_direita = pai*2 + 1`, com `pai` em $s0 e `filho_direita` em $s1:

```mips
sll  $t0, $s0, 1      # $t0 = pai * 2
addi $s1, $t0, 1      # filho_direita = $t0 + 1
```
