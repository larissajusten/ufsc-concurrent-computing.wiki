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