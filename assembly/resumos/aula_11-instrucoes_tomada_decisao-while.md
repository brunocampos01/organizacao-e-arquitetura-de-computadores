# Aula 11 - Instruções de tomada de decisão: while e repeat
## Qual a diferença entre while, for e repeat?
- `while` e `for`: teste no início
- `repeat`: teste no fim
- `for` define inicialização e iteração
- `while` e `repeat` não definem

## Estrutura do while
<img src="../../img/11.01.png" align="right" height=auto width=50%/>
<img src="../../img/11.02.png" align="center" height=auto width=40%/>


#### Exemplo de `while`
```
while (save[i] == k)
    i+=1
```

| Registradores  | Variáveis  |
|----------------|------------|
| $s3            | i          |
| $s5            | k          |
| $s6            | save[]     |


1. Ler o save[i] num registrador temporário.
- Para isso, temos que multiplicar o índice i por 4, devido ao problema de endereçamento em bytes.

<img src="../../img/11.03.png"  align="center" height=auto width=40%/>

Agora, para obter o endereço de save[i].

<img src="../../img/11.04.png"  align="center" height=auto width=40%/>

Enfim, carregar save[i] da memória para um registrador ($t0).

<img src="../../img/11.05.png"  align="center" height=auto width=40%/>


2. Determinar o desvio - se `$t0 ≠ $s5` sair do laço

<img src="../../img/11.06.png"  align="center" height=auto width=40%/>

3. Fazer o conteúdo interno do while (`addi`)

<img src="../../img/11.07.png"  align="center" height=auto width=40%/>

4. Finalizar o loop com um jump.

<img src="../../img/11.08.png"  align="center" height=auto width=40%/>
<br/>
<br/>
<br/>

## Estrutura: `for`
<img src="../../img/11.09.png"  align="right" height=auto width=50%/>

<img src="../../img/11.10.png"  align="center" height=auto width=42%/>
<br/>
<br/>
<br/>

## `while` X `repeat`
<img src="../../img/11.11.png"  align="center" height=auto width=70%/>
<br/>
<br/>
<br/>

## Estrutura: `if`
<img src="../../img/11.12.png" align="center" height=auto width=40%/>

| Registradores  | Variáveis    |
|----------------|--------------|
| $s0            | maximo       |
| $s1            | n            |
| $s2            | vetor[]      |
| $s3            | i            |
|                |              |
|                | n = 4        |
|                | maximo = -1  |


## Exemplo de `for` + `if`
```
for (i = 0; i < n; i++) {
    if (vetor[i] > maximo)
        maximo = vetor[i];
}
```

- Resolução:
1. defina o i
2. defina o `for`
3. carregue o array
4. conteúdo interno do `for`
5. defina `if`
6. conteúdo interno do `if`


```mips
      addi $s0, $zero, -1      # maximo = -1
      move $s3, $zero          # i = 0

for:  slt  $t0, $s3, $s1       # $t0 = 1 se i < n
      beq  $t0, $zero, exit    # se i >= n, sai do for

      sll  $t1, $s3, 2         # $t1 = i * 4
      add  $t2, $t1, $s2       # $t2 = endereço de vetor[i]
      lw   $t3, 0($t2)         # $t3 = vetor[i]

if:   slt  $t4, $s0, $t3       # $t4 = 1 se maximo < vetor[i]
      beq  $t4, $zero, fimIf   # se $t4 = 0, pula o corpo do if (não sai do for!)
      move $s0, $t3            # maximo = vetor[i]

fimIf:
      addi $s3, $s3, 1         # i++
      j    for
exit:
```

---

### Exercícios
1. Dado que "a" e "b" se encontram nos registradores $a0 e $a1, respectivamente, e que "saida" será armazenada no registrador $v0, escolha o código em linguagem simbólica correto que implementa o seguinte comando em linguagem de alto nível:
> saida = 4*(a + b)
>
> add $t0, $a0, $a1
>
> sll $v0, $t0, 2
>

>saida = a + 4*b
>
> sll $t0, $a1, 2
> add $v0, $t0, $a0

> saida = 4 + a + b
>
> addi $t0, $a0, 4
> add $v0, $t0, $a1

2. Considere que o endereço do array NotasDosAlunos se encontra no registrador $s0 e que a variável nota se encontra no registrador $s7. Escolha a sequência de instruções em linguagem de montagem que melhor representa a tradução do código abaixo feita por um compilador.
<br/>
> NotasDosAlunos[10] = nota
>
> sw $s7, 40($s0)

> nota = NotasDosAlunos[40] + 10
>
> lw $t0, 160($s0)
>
> addi $s7, $t0, 10

> NotasDosAlunos[40] = 0
>
> sw $zero, 160($s0)

> NotasDosAlunos[10] = 10
>
> addi $t0, $zero, 10
>
> sw $t0, 40($s0)


3. Escolha a opção que ilustra uma possível implementação em linguagem de alto nível para o código em linguagem simbólica abaixo.
```
add $s0, $s1, $s2
addi $s1, $s1, 1
```
> saida = a + b
>
> a = a + 1
