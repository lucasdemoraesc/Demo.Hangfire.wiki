O Hangfire é uma biblioteca de [código aberto](https://github.com/HangfireIO) que possibilita e facilita, a criação, execução e gerenciamento de jobs em segundo plano com o Dotnet. Com ele você consegue adicionar chamadas à métodos fora do pipeline de processamento de requisições de sua aplicação.

> A biblioteca é gratuita, inclusive para uso comercial. Mas vale destacar que existem planos [premium](https://www.hangfire.io/pricing/) com recursos extras.

## Arquitetura

De maneira simplificada, o Hangfire consiste em três componentes principais que trabalham em conjunto para definir, armazenar e executar as jobs, são eles:

![Componentes Hangfire](https://docs.hangfire.io/en/latest/_images/hangfire-workflow.png)

_Fonte: https://docs.hangfire.io/en/latest/_

- **Hangfire Server:** É onde os jobs que devem ser executados são implementados, através deste server também podemos disponibilizar uma interface para monitoramento.
- **Hangfire Client:** Onde são definidas as estratégias para a execução das jobs. Através do cliente podemos definir se uma job será executada de forma recorrente, agendada ou imediatamente.
- **Job Storage:** Este componente irá armazenar os jobs e possibilitar a comunicação entre o client e o server. Você pode usar armazenamento em memória ou um dos [bancos de dados suportados](https://www.hangfire.io/extensions.html#storages).