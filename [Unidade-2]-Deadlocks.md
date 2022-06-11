# Deadlocks (Impasses)
- Ao bloquear o acesso e colocar tarefas em espera, podemos comprometer a vivacidade (**liveness**) das aplicações
- A **vivacidade** garante que a _execução das aplicações concorrentes será concluída_ em algum momento
  - A vivacidade é comprometida se as tarefas entrarem em impasse (deadlock)

**Exemplo de um impasse:**
- Processos necessitam de acesso exclusivo a dois recursos:
  - **Processo A**: lê dados de um CD e escreve em um arquivo “tmp.data” em disco
  - **Processo B**: grava o conteúdo o arquivo “tmp.data” (disco) no CD
- Execução dos processos A e B: <br/>
  1: A solicita permissão de leitura do gravador de CD e é autorizado <br/>
  2: B solicita permissão de leitura do arquivo “tmp.data” e é autorizado <br/>
**| deadlock** <br/>
**|** 3: A solicita permissão de escrita do arquivo “tmp.data”, mas deve aguardar até que o Processo B o libere <br/>
**|** 4: B solicita permissão de escrita do gravador de CD, mas deve aguardar até que o Processo A o libere <br/>
**| deadlock** <br/>

## Recursos
- É algo que pode ser _adquirido_, _usado_ e _liberado_ por por quem o manipula
- Uma classe importante de impasses envolve recursos (??)
- Exemplos: 
  - Dispositivo de hardware
  - Arquivo
  - Uma variável compartilhada protegida por um mutex
- O **acesso** a recursos pode ser feito de forma **compartilhada** ou **exclusiva**
  - **Compartilhada**:
    - Várias tarefas podem acessá-lo simultaneamente (sem que ocorram falhas no processamento)
    - Exemplo: leitura de arquivo/dado, saída de áudio, microfone
  - **Exclusiva**:
    - Recurso só pode ser acessado por uma tarefa de cada vez
    - O acesso deve ser **controlado** com uso de mecanismos de **exclusão mútua**
    - Exemplo: escrita em um arquivo/dado, scanner, impressora, gravador de CD
- Recursos podem ou não ser **preemptíveis**:
  - **Preemptível**:
    - Pode ser retirado de seu atual “proprietário” sem prejuízo
    - Exemplo: CPU
  - **Não preemptível**:
    - Não pode ser retirado de seu atual “proprietário” sem que ocorram
    - Exemplo: gravador de CD

**`Impasses envolvem geralmente recursos não preemptíveis`**

- Eventos para o uso de um recurso: Requisitar o recurso // Usar o recurso // Liberar o recurso
- Definição formal de um impasse:
  > “Um conjunto de processos está em situação de impasse se cada um dos processos está bloqueado à espera de um evento que somente outro processo desse conjunto poderá fazer acontecer”


## Condições para ocorrência de impasses
- 4 **condições** para ocorrência de impasses de recursos:
  - Exclusão mútua // Posse e espera // Não preempção // Espera circular

**Exclusão mútua**: em um determinado instante, um recurso (R) está em uma das duas situações: ou associado a uma única tarefa (processo ou thread) ou disponível

**Posse e espera**: tarefas (processos ou threads) que retêm recursos concedidos anteriormente podem requisitar novos recursos

**Não preempção**: recursos concedidos a uma tarefa não podem ser tomados dela (serão somente liberados por ela)

**Espera circular**: existe um encadeamento circular de 2 ou mais tarefas (cada uma delas está à espera de um recurso que está sendo usado pela tarefa seguinte da cadeia)

## Modelagem de impasses
- As **quatro condições** para ocorrência de impasses podem ser **modeladas** a partir do uso de **grafos dirigidos**
- Nós do grafo:
  - **Tarefas**: simbolizados como círculos
  - **Recursos**: simbolizados como quadrados
- Arestas direcionadas:
  - `Recurso > Tarefa`: indica que o recurso foi previamente requisitado, alocado e está sendo usado pela tarefa
  - `Tarefa > Recurso`: indica que a tarefa está bloqueada esperando pelo recurso

[img modelagem-impasse.png]

## Estratégias para lidar com impasses
- **Algoritmo do avestruz**: enterre sua cabeça na areia e finja que nada está acontecendo!
- Se _impasses_ acontecerem, em média, _uma vez a cada cinco anos_, mas ocorrerem _problemas de hardware_ no sistema a _cada semana_, talvez seja melhor `não perder desempenho para eliminar impasses`
- **Detecção e recuperação de impasses**:
  - Tenta detectar em tempo de execução
  - Após a detecção do impasse, o sistema é recuperado
  - Exemplo: um impasse pode ser recuperado por meio de preempção temporária de um recurso que pertence a uma outra tarefa
- **Prevenção de impasses**:
  - Garantir que **pelo menos uma das quatro condições** para ocorrência de impasses **nunca ocorra**
  - `Atacando a condição de exclusão mútua:`
    - Impedir que _mais de uma tarefa_ possa _requerer uso exclusivo de um recurso_
  - `Atacando a condição de posse e espera:`
    - Impedir que tarefas que _possuam posse de recursos esperem por mais recursos_
  - `Atacando a condição de não preempção:`
    - _Permitir_ que um processo possa _tomar um recurso de outro processo_
    - Muito difícil de ser implementado sem ocasionar _erros_
  - `Atacando a condição de espera circular:`
    - Exigir que uma tarefa tenha permissão para possuir somente um recurso de cada vez (se necessitar de outro, deve liberar primeiro);
    - Ordem global para requisição de recursos: tarefas podem requisitar mais de um recurso, porém todas as solicitações devem ser feitas considerando-se uma ordem numérica global de recursos
    - 



## Outras questões envolvendo impasses















