# Componentes de um computador
<img src="../../img/processador.png" align="right" height=auto width=20%/>

Todos os computadores realizam as mesmas funções básicas:
- Processar
- Armazenamento de dados
- Entrada/Saída de dados


Isto é baseado no modelo Von Neumann.

#### Os 5 componentes básicos
- Input
- Output
- Memória
- DataPath
- Controle

<img src="../../img/componentes_cpu.png" align="center" height=auto width=50%/>


## Processadores
<img src="../../img/pc.png" align="right" height=auto width=30%/>

2 componentes principais:
- **Datapath**
  - Realiza operações sobre os dados
- **Control**
  - Informa ao datapath, memória e dispositivos de I/O o que deve ser feito em função das instruções do programa.

### Tipos de Processador
- GPP: General purpose processor
- GPU: Graphics processing unit
- DSP: Digital signal processor
- ASIC: Application-specific integrated circuit (circuito feito para uma única aplicação)

#### ISA
- Inclui tudo que um programador precisa saber para gerar um binário que funcione
- Intel x86-64, ARMv7-A
- ARM não é um tipo de processador e sim uma ISA.


## Barramentos
É o canal pelo qual o processador se comunica

<img src="../../img/barramento.png"  align="center" height=auto width=40%/>


## Memórias
- Memória armazena dados
- Identificados por **endereços**
- Endereços apontam **words**
- Words possuem múltiplos **bytes**
  - 4 bytes para 32 bits, 8 bytes para 64 bits
- Words são agrupadas em **blocos**
  - Importante para caches


### Hierarquia de memória
<img src="../../img/hierarquia_de_memoria.png" align="center" height=auto width=70%/>


### Static RAM (SRAM)
- SRAM (Static Random Access Memory) é uma memória volátil.
- Usada nas memórias cache.
- Não precisa que as células que armazenam os bits sejam atualizadas (de tempos em tempos) usualmente chamada de refreshing, como é o caso das memórias DRAM.

<img src="../../img/sram_dram.png" align="center" height=auto width=70%/>

#### Vantagens
- A SRAM é mais rápida que a DRAM e não precisa de refresh.

#### Desvantagens
- É mais cara e menos densa (mais transistores por bit), por isso tem capacidade menor.

### Dynamic RAM (DRAM)
<img src="../../img/dram.png" align="center" height=auto width=70%/>
