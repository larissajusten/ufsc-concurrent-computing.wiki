## Introdução
`Motivação`: Em muitas áreas o **desempenho** é requisito **fundamental** (Meteorologia / Sismologia / Física / Medicina) <br>

![transistoresxdesempenho-no-grafico-de-tempo](https://github.dev/larissajusten/ufsc-concurrent-computing/blob/aadce549b1c6e2b33fd2a0c2ae510a8a02f604bf/wiki-images/semana-01/transistores-x-desempenho.png)

#### Lei de Moore
- O número de _transistores_ em um chip **dobraria a cada 24 meses** aproximadamente **=>** Mais transistores, mais desempenho <br>
- Crescimento insustentável da potência (watts) dissipada pelos processadores 
- P = D^1,74 **==** Power Wall
- Potência dinâmica dissipada por um chip -> P = C.f.V^2

#### Resultado
- Processadores atuais possuem **múltiplos núcleos de processamento**
- + desempenho sem grande impacto no consumo de energia
- **O desempenho agora vem do software**

### Concorrência vs. paralelismo

| Concorrência | Paralelismo |
| --- | --- |
| condição de um sistema no qual **múltiplas tarefas** estão **logicamente ativas** em um determinado momento | condição de um sistema no qual **múltiplas tarefas** estão realmente sendo **executadas** ao mesmo tempo |

![concorrencia-x-paralelismo](https://github.dev/larissajusten/ufsc-concurrent-computing/blob/aadce549b1c6e2b33fd2a0c2ae510a8a02f604bf/wiki-images/semana-01/concorrencia-x-paralelismo.png)

**Paralelismo:** concorrência + hardware paralelo + desempenho

![aplicacoes-paralelas-dentro-de-aplicacoes-concorrentes-grafico](https://github.dev/larissajusten/ufsc-concurrent-computing/blob/aadce549b1c6e2b33fd2a0c2ae510a8a02f604bf/wiki-images/semana-01/aplicacoes-paralelas-dentro-de-aplicacoes-concorrentes.png)

### Vantagens
- Mais fácil para expressar certos problemas
- Melhor uso dos recursos computacionais (processador e memória)
- Executar aplicações em menos tempo

### Dificuldades
- Mais difícil de depurar
- Necessidade de controle de concorrência (garantir ordem de execução de tarefas)
- Corretude (difícil garantir que um programa está correto)
- Exclusão mútua (tarefas não alterem dados ao mesmo tempo | regiões críticas)
- Sincronização (garantir ordem de execução de tarefas)

## Conceitos fundamentais: plataformas de execução, extração de concorrência e análise de desempenho
### Plataformas de execução
#### Multiprocessadores
- Processadores acessam uma memória compartilhada
- Multicores; Máquina com múltiplos processadores;

Organizar a memória: UMA(centralizada) e NUMA(distribuída)
**UMA:** Acessos levam o mesmo tempo (previsibilidade)
**NUMA:** Tempo de acesso depende se memória local ou remota 

#### Aceleradores
- Utilizados em conjunto com CPUs para acelerar determinados tipos de computação
- GPUs; FPGAs; Multicores; Manycores; Xeon Phi;

#### Multicomputadores
- NORMA: NO Remote Memory Access
  - Computadores inteiros replicados: `cada um com sua própria memória` <br>
  - Comunicação via rede
- NOW; COW; Grid/Grade; Cloud/Nuvem;

![multiprocessadores-x-multicomputadores](https://github.dev/larissajusten/ufsc-concurrent-computing/blob/aadce549b1c6e2b33fd2a0c2ae510a8a02f604bf/wiki-images/semana-01/multiprocessadores-x-multicomputadores.png)

---
### Extração de concorrência
- **D**ouble-Precision **A**·**X** **P**lus **Y** (DAXPY)
- Dados dois vetores (_x_ e _y_) de números em precisão dupla e um valor escalar (_a_), calcula: `y = ax + y`

![exec-concorrente-varias-tarefas](https://github.dev/larissajusten/ufsc-concurrent-computing/blob/aadce549b1c6e2b33fd2a0c2ae510a8a02f604bf/wiki-images/semana-01/exec-concorrente-varias-tarefas.png)
![exec-paralela-varias-tarefas](https://github.dev/larissajusten/ufsc-concurrent-computing/blob/aadce549b1c6e2b33fd2a0c2ae510a8a02f604bf/wiki-images/semana-01/exec-paralela-varias-tarefas.png)

---
### Análise de desempenho
- **Tempo(n):** tempo de execução com **n** núcleos de processamento (ex: [https://github.dev/larissajusten/ufsc-concurrent-computing/blob/aadce549b1c6e2b33fd2a0c2ae510a8a02f604bf/semana-01/calc-tempo-de-exec.c#L1](calc-tempo-de-exec))
- **Speedup(n):** ganho de desempenho da execução paralela com **n** núcleos de processamento sobre tempo de execução sequencial
  - `speedup(n) = tempo(1) / tempo(n)`
- **Eficiência(n):** aproveitamento da plataforma
  - `eficiência(n) = speedup(n) / n`

#### Lei de Amdahl
- **Ganho máximo teórico** de desempenho de um programa paralelo
- Divide _algoritmo em duas parcelas_: serial e paralela
  - parcela serial: _f_ ∈ [0;1]
  - parcela paralela: 1 - _f_
  - numero de processadores/núcleos: **n**

![calc-lei-amdahl](https://github.dev/larissajusten/ufsc-concurrent-computing/blob/aadce549b1c6e2b33fd2a0c2ae510a8a02f604bf/wiki-images/semana-01/calc-lei-amdahl.png)

> Escalabilidade depende muito da quantidade do programa que é serial.

`- parcela serial` = `+ tempo ideal` `+ desempenho`
`+ parcela serial` = `eficiência tende a diminuir + rápido`




