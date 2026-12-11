# Processadores multicore e multithread

## O que é thread?
Ao efetuar o carregamento de um programa, o sistema operacional trabalha com processos.

<img src="../../img/18.01.png" align="center" height=auto width=70%/>

- Cada software possui um processo (alguns utilizam árvores de processos).
- O processo é uma lista de instruções.
- A lista de instruções executadas são as threads (tarefas).

## Multithread
- Multithreading (em hardware) resulta em CPUs virtuais.
- É a capacidade do processador de manter e executar várias threads ao mesmo tempo, compartilhando os recursos de um mesmo núcleo, sem que uma interfira no estado da outra.
- Instruções concorrem pelos recursos disponíveis:
  - Maior utilização do processador
  - Não aumenta o desempenho sequencial!

Exemplo de um fluxo de instruções executadas: "A" é uma lista de instruções (1 thread).

<img src="../../img/18.02.png" align="center" height=auto width=70%/>

Comparação

<img src="../../img/18.03.png" align="center" height=auto width=70%/>

## Multicores
- CPUs reais e independentes.
- Possuem datapaths e controles separados.
- Por que fazer multicores?
  - O problema: aumentos de frequência não eram mais possíveis (consumo de energia e calor).
  - A solução: múltiplos processadores com menor frequência de relógio.
- Ganho de desempenho paralelo (maior vazão).
- Ganho de desempenho ideal = nº de núcleos.
- Podem compartilhar algum nível de memória cache.

<img src="../../img/18.04.png" align="center" height=auto width=70%/>
<img src="../../img/18.05.png" align="center" height=auto width=70%/>

## Lei de Amdahl
Divide o algoritmo em parte sequencial e parte paralela.

```
Tempo(n) = Tempo(1) * (B + (1/n) * (1 - B))
```

- `n`: número de núcleos (ou quantas vezes a parte melhorada fica mais rápida)
- `B`: fração sequencial (que não melhora)

### Speedup
Ganho de desempenho com paralelismo.

```
Speedup(n) = Tempo(1) / Tempo(n)
```

### Eficiência
O quanto é aproveitado da plataforma paralela. É um número entre 0 e 1.

```
Eficiência(n) = Speedup(n) / n
```

### Exemplos
**Exemplo 1)** Um programa executa em 10 segundos em um único núcleo e em 4 segundos usando quatro núcleos. Qual o speedup obtido?

> Speedup(4) = 10 s / 4 s = 2,5
>
> Eficiência(4) = 2,5 / 4 = 0,625

**Exemplo 2)** O processo de abrir um filme em um computador leva 15 segundos. 70% desse tempo é gasto no disco. Se eu comprar um disco 2 vezes melhor, quanto tempo levará abrir um filme?

> T = 15 s * (0,3 + (1/2) * 0,7) = 15 s * 0,65 = 9,75 s

**Exemplo 3)** Sua empresa desenvolve um simulador de tinta descolando da parede. A simulação sequencial leva 100 segundos. 95% do código é paralelizável. Quanto tempo levaria a aplicação executando em quatro núcleos?

> T(4) = T(1) * (0,05 + 0,95/4)
>
> T(4) = 100 * (0,05 + 0,95/4) = 5 + 23,75
>
> T(4) = 28,75 s

## Compartilhamento de memória
Em multiprocessadores a memória é compartilhada (um único espaço de endereçamento). O tempo de acesso pode ser uniforme (UMA) ou não uniforme (NUMA). Em multicomputadores cada máquina tem sua própria memória, que não é compartilhada (comunicação por troca de mensagens).

### UMA - Uniform Memory Access
- Todos os processadores acessam uma memória compartilhada
- Memória centralizada
- Acessos levam o mesmo tempo

<img src="../../img/18.06.png" align="center" height=auto width=70%/>

### NUMA - Nonuniform Memory Access
- Cada processador tem uma memória local, mas pode acessar a memória dos outros (remota)
- Memória distribuída
- Tempo de acesso depende se a memória é local ou remota

<img src="../../img/18.07.png" align="center" height=auto width=70%/>

**Exemplo 01)** Duas opções de máquina para a empresa:
- Máquina UMA com 4 núcleos: T(UMA) = 28,75 s
- Máquina NUMA com 4 núcleos
  - Acesso à memória 3x mais rápido
  - Metade dos acessos à memória são remotos e têm latência 4x maior do que os acessos locais.

40% do tempo de simulação é passado em acessos à memória. Qual a melhor opção?

> T(NUMA) = 28,75 * (0,6 + 0,4 * (local + remoto) / 3)
>
> local = 0,5 (50%), remoto = 0,5 * 4 (latência)
>
> T(NUMA) = 28,75 * (0,6 + 0,4 * 2,5 / 3) = 28,75 * 0,93 = 26,83 s
>
> A máquina NUMA é a melhor opção (26,83 s < 28,75 s).

## Multiprocessadores
Máquina com múltiplos processadores, mas também podem ser os multicores.

<img src="../../img/18.08.png" align="center" height=auto width=70%/>
