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
## Recursos
## Recursos














