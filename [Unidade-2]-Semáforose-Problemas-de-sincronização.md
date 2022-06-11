
# Semáforos
- Mecanismo de controle de concorrência
- Projetado nos anos 60 por Dijkstra para permitir a sincronização entre threads
- Tipo abstrato de dados composto de:
  - Um contador inteiro sem sinal
  - Uma fila de threads bloqueadas
- Operações básicas:
  - `P(s)` / `Down(s)`: solicita acesso à região crítica
  - `V(s)` / `Up(s)`: libera a região crítica

[img estados-semaforo.png]

- **Binário**: 
  - Assume somente valores 0 e 1
  - Funciona da _mesma forma que um mutex_
  - Usado para **implementar exclusão mútua**
- **Contador**: 
  - Assume valores n ≥ 0
  - **n** indica a quantidade de threads que podem “passar” pelo semáforo em um dado instante
  - Usado para a _sincronização entre threads_

[img semafoto-vs-mutex.png]

- **Atomicidade**:
  - As funções P() e V() precisam ser atômicas
  - Implementações de semáforos usam spin-locks para garantir a atomicidade na execução dessas funções

- `sem_init(...)`: Inicialização de um semáforo
- `sem_destroy(...)`: Destruição de um semáforo
- `sem_wait(...)`: Decremento de um semáforo
- `sem_post(...)`: Incremento de um semáforo

## Problemas clássicos de sincronização
### Produtor/Consumidor
- Duas ou mais threads compartilham um buffer circular de tamanho fixo
- Threads produtoras: inserem dados no buffer
- Threads consumidoras: retiram dados do buffer
- **Cuidados**: 
  - Produtora quer inserir, mas o buffer está cheio
  - Consumidora quer retirar, mas o buffer está vazio

### Jantar dos Filósofos
- Filósofos em uma mesa redonda
- Um prato de macarrão em frente à cada filósofo
- Um garfo entre dois pratos