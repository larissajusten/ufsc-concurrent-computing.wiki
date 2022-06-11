## Mutexes
- Muito utilizado para proteger regiões críticas
- **Evita** espera ocupada (**busy waiting**)
- **Threads** ficam **bloqueadas** aguardando sua vez
- Tipo abstrato de dados composto de:
  - Um valor lógico (livre ou ocupado)
  - Uma fila de threads bloqueadas
- Operações básicas:
  - `lock(m)`: solicita acesso à região crítica
  - `unlock(m)`: libera a região crítica

[img estados-mutex.png]

- **Atomicidade**:
  - Funções lock() e unlock() precisam ser atômicas
  - Implementações de mutex usam spin-locks
- Diferentemente da solução “pura” com spin-locks, **o “problema” da espera ocupada não existe no mutex**
-`pthread_mutex_init(...)`: Inicialização de um mutex
-`pthread_mutex_destroy(...)`: Destruição de um mutex
-`pthread_mutex_lock(...)`: Travar um mutex
-`pthread_mutex_unlock(...)`: Destravar um mutex
-`pthread_mutex_lock(...)`:
