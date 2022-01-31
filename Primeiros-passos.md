# Instalação
Você pode adicionar o Hangfire ao seu projeto instalando os seguintes pacotes:
```bash
dotnet add package Hangfire.Core
dotnet add package Hangfire.AspNetCore
```
Para o job storage você deve adicionar o pacote de acordo com o SGBD que for utilizar (veja a lista dos que são suportados [aqui](https://www.hangfire.io/extensions.html#storages)). Exemplo para SqlServer:
```bash
dotnet add package Hangfire.SqlServer
```

# Configuração
