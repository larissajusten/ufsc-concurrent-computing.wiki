# Processos
- Instâncias de **programas diferentes**
- Diferentes instâncias de um **mesmo programa**
- São criados/destruídos através de chamadas de sistema
- **Tipos** de processo
  - De sistema (daemons)
  - De usuário
- **Perfis** de processos
  - CPU-bound: tempo de execução é definido pelo _tempo dos ciclos de processador_
  - Memory-bound: tempo de execução é definido pelo _tempo de acesso à memória_
  - I/O-bound: tempo de execução é definido _pela duração das operações de E/S_
- **Estados** de um processo
  - Criação // Pronto // Em execução // Bloqueado // Término

[img estado-processos.png]

- SO mantém uma `tabela de processos`:
  - entrada na tabela é Process Control Block (**PCB**) que contém **informações sobre contexto do processo**

[img pcb.png]

| Programa             | Processo                         |
| -------------------- | ------------------------------- |
| Entidade estática e permanente | Entidade dinâmica |
| Não altera o próprio estado | Altera seu estado durante a execução do programa |
| Sequência de instruções | Instância do programa em execução |
| Passivo sob o ponto de vista do S.O | Elemento ativo |
| | Composto pelo programa (código), dados e contexto (valores) |

## Processos no Linux
- `fork()` cria processos
  - `fork()` com retorno > 0 **=** pid do processo pai
  - `fork()` com retorno 0 **=** processo filho
- O processo filho é uma cópia do processo pai (pai e filho executarão o código que estiver após o fork)
- `wait(NULL)` aguarda termino dos processos filhos
  - `wait(NULL)` com retorno >= 0 **=** pid do processo filho que terminou
  - `wait(NULL)` com retorno -1 **=** não há mais processos filhos
  - `while(wait(NULL) >= 0);` **=** término de todos os seus processos filhos
- Processos **não compartilham o mesmo espaço de endereçamento**
- Não há compartilhamento de variáveis globais entre processos pai/filho
- **Modos de execução** de processos:
  - Foreground // Background

### Administração de processos no Linux
- `top`: lista os processos em execução
- `htop`: simular ao top porém visualmente mais completo
- `ps`: lista os processos ativos
- `kill`: mata um processo
- `pstree`: visualizar a hierarquia de processos

# Threads
- São linhas de execução independentes de um processo
  - Por padrão, um processo possui apenas uma thread
- Threads de um mesmo processo **compartilham memória** e alguns recursos do SO
- Permitem execução de tarefas concorrentes
- Menos onerosas do que os processos

[img comparacao-threads-vs-processos.png]
[img informacoes-mantidas-threads-vs-processos.png]

## POSIX Threads
- Portable Operating System Interface
- Define uma Application Programming Interface (API) para compatibilidade de software com variantes de Unix e outros SOs
- **Funcionamento**:
  _>_ O SO cria um processo quando um programa é iniciado 
  _>_ processo conterá uma thread principal
  _>_ a thread principal poderá criar threads trabalhadoras
- **Escalonamento**:
  - Utiliza threads em espaço de núcleo
  - Escalonadas individualmente
- `pthread_create(...)`: Criação e execução de uma thread
- `pthread_exit(...)`: Finalização da execução de uma thread
- `pthread_join(...)`: Sincronização entre threads pai/filhas
- `pthread_join(...)`: Sincronização entre threads pai/filhas

## Compartilhamento de dados
- Threads de um processo podem compartilhar dados em memória
- **Condição de corrida**:
  - Causado pelo compartilhamento de variáveis/dados entre threads
- **Regiões críticas (seções críticas)**:
  - Partes do programa concorrente em que há **acesso à memória compartilhada**
  - Protegidas por algum mecanismo de **exclusão mútua** evitando **condições de corrida**
- **Exclusão mútua**:
  - Mecanismo de controle de concorrência
  - Permite somente uma thread ser executada em uma região crítica por vez
  - Threads que tentam acessar uma **região crítica já ocupada** são bloqueadas e _aguardam sua vez_
  - **Requisitos** de um mecanismo que implemente exclusão mútua:
    - Duas ou mais threads nunca podem estar _simultaneamente dentro de uma mesma região crítica_
    - Deve funcionar para um número _qualquer de processadores/cores_
    - As threads só são bloqueadas se estiverem tentando _acessar uma mesma região crítica ao mesmo tempo_
    - Nenhuma thread pode _esperar eternamente_ para entrar em uma região crítica
  - **Mecanismos**:
    - Algoritmo de Peterson (exclusão mútua)
    - Spin-locks (exclusão mútua)
    - Mutexes (exclusão mútua)
    - Semáforos (exclusão mútua e sincronização)

# Exclusão mútua


# Semáforos


# Deadlocks