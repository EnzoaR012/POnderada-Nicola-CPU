# CPU Simplificada de 8 Bits

## Descrição do projeto

Este projeto consiste na implementação de uma **CPU simplificada de 8 bits**, desenvolvida no simulador **Digital**.  
A proposta principal foi construir uma arquitetura capaz de:

- buscar instruções na memória;
- buscar operandos de forma sequencial;
- controlar automaticamente os ciclos da CPU;
- executar operações aritméticas e lógicas por meio de uma ALU;
- armazenar e apresentar os resultados das operações.

A CPU foi organizada em três blocos principais:

- **Bloco de Fetch**
- **Bloco de Controle**
- **Bloco de Execução**

Essa separação foi feita para deixar o projeto mais organizado, facilitar a montagem no simulador e melhorar a explicação da arquitetura.

---

## Objetivo

O objetivo deste projeto foi montar uma CPU funcional de 8 bits, com:

- memória de instruções;
- registradores para instrução e operando;
- contador de programa;
- máquina de estados para controle;
- ALU com registradores internos;
- execução automática das instruções armazenadas na ROM.

---

## Arquitetura geral

A CPU foi dividida em três partes principais:

### 1. Bloco de Fetch
Responsável por buscar a instrução e o operando na memória.

### 2. Bloco de Controle
Responsável por controlar em que etapa da execução a CPU está.

### 3. Bloco de Execução
Responsável por realizar as operações por meio da ALU.

O fluxo geral da CPU funciona da seguinte forma:

1. O **PC** aponta para um endereço da ROM.
2. A **ROM** fornece o conteúdo desse endereço.
3. O **IR** armazena a instrução.
4. O **registrador N** armazena o operando.
5. A **máquina de estados** controla quando cada parte deve atuar.
6. A **ALU** executa a operação definida pela instrução.
7. O resultado final aparece em **AC_OUT** e, quando necessário, em **MQ_OUT**.

---

## Bloco de Fetch

O bloco de fetch é a parte da CPU responsável por realizar a busca da instrução e do operando na memória.

Ele foi dividido em três partes principais:

### Sequenciamento de endereços
Essa parte é formada por:

- **MUX de reset**
- **PC**
- **somador ADD**

#### Função de cada componente

- **PC (Program Counter):** guarda o endereço atual que será lido na ROM.
- **ADD:** soma `1` ao valor do PC para avançar para o próximo endereço.
- **MUX:** permite escolher entre:
  - o valor `0`, usado durante o reset;
  - o valor `PC + 1`, usado na execução normal.

Essa parte foi chamada de **sequenciamento de endereços** porque ela controla a ordem dos endereços acessados pela CPU.

---

### Memória de instruções
A memória utilizada foi uma **ROM de 8 bits de dados e 4 bits de endereço**, totalizando 16 posições de memória.

A ROM armazena:

- a instrução;
- o operando da instrução seguinte.

A organização da memória foi feita da seguinte forma:

- **endereços pares:** instruções
- **endereços ímpares:** operandos

Exemplo:

- `0x0` → instrução
- `0x1` → operando
- `0x2` → próxima instrução
- `0x3` → próximo operando

---

### Registradores de instrução e operando
Foram utilizados dois registradores principais nessa etapa:

#### IR (Instruction Register)
O IR armazena a instrução atual buscada da ROM.

No projeto, os **3 bits menos significativos** da instrução foram usados como **opcode**, que define a operação da ALU.

#### N (registrador de operando)
O registrador **N** armazena o operando lido da memória.

Assim, na arquitetura da CPU:

- o **IR** informa **qual operação será executada**;
- o **N** informa **qual valor será usado como operando**.

---

## Formato da instrução

A instrução possui **8 bits**, organizados da seguinte forma:

- **bits [2:0]** → opcode
- **bits [7:3]** → não utilizados no projeto

Ou seja, o formato da instrução pode ser representado como:

`xxxxxooo`

Onde:

- `x` = bits não usados
- `o` = opcode

---

## Bloco de Controle

O bloco de controle foi implementado com uma **máquina de estados**.

Essa máquina de estados é responsável por gerar automaticamente os sinais de controle da CPU, evitando que o funcionamento dependa de acionamento manual em cada etapa.

### Sinais gerados pela máquina de estados

- `IR_EN`
- `N_EN / OP_EN`
- `PC_EN`
- `LOAD_result`

### Função desses sinais

- **IR_EN:** habilita o carregamento da instrução no IR
- **N_EN / OP_EN:** habilita o carregamento do operando no registrador N
- **PC_EN:** permite o avanço do contador de programa
- **LOAD_result:** permite gravar o resultado da operação na ALU

---

### Estados da máquina de estados

A sequência da máquina de estados foi organizada em 4 estados:

1. **Busca da instrução**
2. **Busca do operando**
3. **Estado ocioso**
4. **Gravação do resultado**

O estado ocioso existe porque a máquina foi implementada com um contador de 2 bits, gerando naturalmente 4 estados possíveis.

---

## Bloco de Execução

O bloco de execução é a **ALU**.

Ela é responsável por executar as operações da CPU e armazenar internamente os resultados.

### Entradas principais da ALU

- `A`
- `B`
- `OP`
- `INIT`
- `CLK`
- `RESET`
- `GRAVA_SEG / LOAD_result`

### Saídas principais da ALU

- `AC_OUT`
- `MQ_OUT`

---

## Funcionamento da ALU na CPU

A ALU foi montada com dois registradores internos principais:

- **AC** (acumulador)
- **MQ**

### Papel do AC
O **AC** armazena o resultado principal da maior parte das operações.

### Papel do MQ
O **MQ** é usado principalmente nas operações que exigem dois resultados ou armazenamento complementar, como multiplicação e divisão.

### Controle interno
A lógica da ALU foi ajustada para funcionar de forma compatível com a CPU, de modo que o carregamento dos registradores internos aconteça por meio dos sinais:

- `INIT`
- `GRAVA_SEG`

Na versão final da ALU:

- `INIT` é usado para carregar o valor inicial no acumulador;
- `GRAVA_SEG` é usado para gravar o resultado da operação executada.

---

## Operações implementadas na ALU

A ALU foi configurada com os seguintes opcodes:

| Opcode | Operação |
|--------|----------|
| 000 | Soma |
| 001 | Subtração |
| 010 | XOR |
| 011 | NAND |
| 100 | Shift Left |
| 101 | Shift Right |
| 110 | Multiplicação |
| 111 | Divisão |

---

## Processo de execução da CPU

O funcionamento geral da CPU pode ser resumido assim:

1. O reset coloca o **PC** no endereço inicial.
2. O valor de entrada `A` é carregado no acumulador da ALU por meio do `INIT`.
3. A máquina de estados inicia a sequência automática da CPU.
4. A instrução é lida da ROM e armazenada no **IR**.
5. O operando é lido da ROM e armazenado em **N**.
6. O opcode extraído do IR é enviado para a ALU.
7. A ALU executa a operação correspondente.
8. O resultado é gravado e disponibilizado em `AC_OUT` e/ou `MQ_OUT`.

---

## Exemplo de execução

Um exemplo de programa utilizado nos testes foi:

- `0x0 = 0` → soma
- `0x1 = 5`
- `0x2 = 1` → subtração
- `0x3 = 2`
- `0x4 = 4` → shift left
- `0x5 = 0`

Com valor inicial:

- `A = 3`

Resultado esperado:

1. `3 + 5 = 8`
2. `8 - 2 = 6`
3. `6 << 1 = 12`

Em hexadecimal, o valor final em `AC_OUT` é:

- `0xC`

---

## Organização visual do projeto

Para facilitar a leitura e a apresentação, o circuito principal foi dividido visualmente em:

- **Bloco de Fetch**
  - Sequenciamento de endereços
  - Memória de instruções
  - Registradores de instrução e operando

- **Bloco de Controle**
  - Máquina de estados

- **Bloco de Execução**
  - ALU

Essa divisão ajuda a mostrar com clareza o papel de cada parte da CPU.

---

## Tecnologias e ferramenta utilizada

- **Digital** — simulador de circuitos digitais
- Projeto de CPU simplificada de 8 bits
- Implementação manual da arquitetura, da máquina de estados e da ALU

---

## Vídeo de apresentação

Vídeo da explicação e demonstração do projeto:

**Link do vídeo:**  
[COLE_AQUI_O_LINK_DO_VIDEO](https://youtu.be/SzpACwnyr60)

---

## Considerações finais

Este projeto permitiu desenvolver na prática os conceitos fundamentais de arquitetura de computadores, incluindo:

- contador de programa;
- memória de instruções;
- registradores;
- ciclo de busca;
- unidade de controle;
- máquina de estados;
- ALU;
- execução de instruções em uma CPU simplificada.

A principal ideia do projeto foi construir uma CPU funcional e organizada, mostrando claramente a separação entre busca, controle e execução.