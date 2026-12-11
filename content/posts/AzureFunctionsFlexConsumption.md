---
title: 'Azure Functions no plano Flex Consumption com .NET isolado'
date: 2026-12-10
author: carloscds
layout: post
categories:
  - C Sharp
  - Azure
  - DotNet
---
Em 2022 eu escrevi aqui no blog sobre [como uma Function acessa segredos no Key Vault](https://carloscds.net/2022/03/conectando-uma-function-ao-keyvault/). Se você olhar o código daquele post, vai ver um `[FunctionName]` e um `ILogger` recebido como parâmetro. Esse é o **modelo in-process**, e o suporte a ele **terminou em 10 de novembro de 2026**.

E não foi a única mudança. O plano **Consumption no Linux** não recebe mais novas versões de linguagem (o .NET 10 e o .NET 11 não são suportados nele) e será aposentado em **30 de setembro de 2028**. Para quem quer rodar Functions em .NET moderno, no Linux e pagando só pelo uso, o caminho agora é o **Flex Consumption** com o **modelo isolado**.

Neste post vamos criar duas Functions em .NET 11, uma HTTP e outra acionada por fila, publicá-las no Flex Consumption sem nenhuma connection string e ver como medir o cold start e o que muda no custo.

### O que o Flex Consumption traz

O Flex Consumption continua sendo serverless: escala até zero e você paga pelo tempo de execução. A diferença está no controle que ele oferece:

| | Consumption | Flex Consumption |
|---|---|---|
| Sistema operacional | Windows e Linux (Linux sendo aposentado) | Somente Linux |
| .NET suportado | No Linux, até o .NET 9 | .NET 8, 9, 10 e 11 (modelo isolado) |
| Escala máxima | 200 instâncias | Até 1.000 instâncias (padrão de 100) |
| Memória por instância | Fixa | 512 MB, 2.048 MB ou 4.096 MB |
| Instâncias sempre prontas | Não existe | Opcional, por função ou grupo |
| Integração com VNet | Não | Sim |
| Cold start | Esperado, sem mitigação | Pode ser eliminado com instâncias sempre prontas |
| Deployment slots | Sim (Windows) | Não |

Dois conceitos são novos para quem vem do Consumption:

- **Escala por função.** As Functions HTTP escalam juntas em um grupo (`http`), as acionadas por Blob via Event Grid em outro (`blob`) e as do Durable em outro (`durable`). Todas as demais escalam **individualmente**. No nosso exemplo, a Function de fila pode ter 20 instâncias processando mensagens enquanto a API HTTP continua com uma só.
- **Instâncias sempre prontas (*always ready*).** Você define quantas instâncias ficam ligadas para cada grupo ou função. Elas não têm cold start, mas são cobradas mesmo quando estão paradas. O padrão é zero.

Antes de migrar, confira também algumas limitações: é **uma aplicação por plano**, não há **deployment slots**, a inicialização tem **limite de 30 segundos** e as configurações `WEBSITE_TIME_ZONE` e `TZ` não são suportadas. Se a sua aplicação depende do fuso horário do servidor, como no post sobre o [horário de um App Service em Linux](https://carloscds.net/2021/06/app-services-horario/), trate o fuso no código.

### Pré-requisitos

- SDK do .NET 11 (usei a versão 11.0.100);
- [Azure Functions Core Tools](https://learn.microsoft.com/azure/azure-functions/functions-run-local) na versão 4 mais recente;
- [Azurite](https://learn.microsoft.com/azure/storage/common/storage-use-azurite), o emulador de Storage, para rodar localmente;
- Azure CLI 2.60.0 ou superior.

### O projeto: um novo SDK

A primeira novidade aparece no `.csproj`. Projetos que usam o .NET 11 precisam do novo SDK **`Azure.Functions.Sdk`**, informado no atributo `Sdk` do projeto. Ele substitui o pacote `Microsoft.Azure.Functions.Worker.Sdk`:

```xml
<Project Sdk="Azure.Functions.Sdk/1.1.0">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.Azure.Functions.Worker" Version="2.52.0" />
    <PackageReference Include="Microsoft.Azure.Functions.Worker.Extensions.Http.AspNetCore" Version="2.1.1" />
    <PackageReference Include="Microsoft.Azure.Functions.Worker.Extensions.Storage.Queues" Version="5.5.6" />
  </ItemGroup>
</Project>
```

O SDK já define `AzureFunctionsVersion` como `v4` e `OutputType` como `Exe`, e gera os metadados das funções com source generators. A referência ao `Microsoft.Azure.Functions.Worker` precisa ser explícita. Se você estiver migrando um projeto do .NET 8, 9 ou 10, só o `.csproj` muda; o código C# continua igual.

O `Program.cs` é o de qualquer aplicação isolada:

```csharp
using Microsoft.Azure.Functions.Worker.Builder;
using Microsoft.Extensions.Hosting;

var builder = FunctionsApplication.CreateBuilder(args);

builder.ConfigureFunctionsWebApplication();

builder.Build().Run();
```

O `ConfigureFunctionsWebApplication` ativa a integração com o ASP.NET Core, e por isso podemos usar `HttpRequest` e `IActionResult` nas Functions HTTP.

### As Functions

A ideia é simples: um endpoint recebe um pedido e o coloca em uma fila, e outra Function processa a fila. Há ainda um endpoint `ping`, que vamos usar para medir o cold start:

```csharp
using System.Diagnostics;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Extensions.Logging;
using FromBodyAttribute = Microsoft.Azure.Functions.Worker.Http.FromBodyAttribute;

namespace FunctionsFlex;

public record Pedido(string Cliente, decimal Valor);
public record PedidoNaFila(Guid Id, string Cliente, decimal Valor);

public class RespostaPedido
{
    [HttpResult]
    public required IActionResult Resultado { get; init; }

    [QueueOutput("pedidos", Connection = "Fila")]
    public PedidoNaFila? Mensagem { get; init; }
}

public class PedidosFunctions(ILogger<PedidosFunctions> logger)
{
    [Function("CriarPedido")]
    public RespostaPedido CriarPedido(
        [HttpTrigger(AuthorizationLevel.Function, "post", Route = "pedidos")] HttpRequest req,
        [FromBody] Pedido pedido)
    {
        var id = Guid.NewGuid();
        return new RespostaPedido
        {
            Resultado = new AcceptedResult($"/api/pedidos/{id}", new { id }),
            Mensagem = new PedidoNaFila(id, pedido.Cliente, pedido.Valor)
        };
    }

    [Function("ProcessarPedido")]
    public void ProcessarPedido([QueueTrigger("pedidos", Connection = "Fila")] PedidoNaFila pedido)
    {
        logger.LogInformation("Pedido {Id} de {Cliente} processado: {Valor:C}",
            pedido.Id, pedido.Cliente, pedido.Valor);
    }

    [Function("Ping")]
    public IActionResult Ping(
        [HttpTrigger(AuthorizationLevel.Anonymous, "get", Route = "ping")] HttpRequest req)
    {
        var inicio = Process.GetCurrentProcess().StartTime.ToUniversalTime();
        return new OkObjectResult(new
        {
            instancia = Environment.GetEnvironmentVariable("WEBSITE_INSTANCE_ID")?[..8] ?? Environment.MachineName,
            processoIniciadoHaSegundos = Math.Round((DateTime.UtcNow - inicio).TotalSeconds, 1)
        });
    }
}
```

Alguns pontos para quem vem do modelo in-process:

- **Saídas múltiplas.** No modelo isolado não existe mais o parâmetro `out` ou o `IAsyncCollector`. Quando a Function devolve uma resposta HTTP e escreve na fila, usamos uma classe de retorno: a propriedade com `[HttpResult]` vira a resposta e a propriedade com `[QueueOutput]` vira a mensagem. Se `Mensagem` for `null`, nada é enviado à fila.
- **`[FromBody]`** desserializa o corpo da requisição direto para o `record`.
- **`Connection = "Fila"`** é só um **prefixo de configuração**. Localmente ele aponta para o Azurite e, no Azure, para uma identidade gerenciada, sem mudar uma linha do código.
- **O logger vem por injeção de dependência** no construtor, e não mais como parâmetro da Function.

### Rodando localmente

Crie o `local.settings.json`. Ele não vai para o Git nem para a publicação:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "Fila": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated"
  }
}
```

`UseDevelopmentStorage=true` aponta para o Azurite. Com ele rodando, inicie as Functions com `func start`. Com o novo SDK, `dotnet run` também funciona, desde que o Core Tools esteja instalado, porque é ele que sobe o host. Depois teste:

```bash
curl -X POST http://localhost:7071/api/pedidos -H "Content-Type: application/json" -d '{"cliente":"Carlos","valor":150.90}'
```

A resposta deve ser um `202 Accepted` com o `id` do pedido. Em seguida, o log do host deve mostrar a `ProcessarPedido` consumindo a mensagem da fila.

### Criando os recursos no Azure sem connection strings

No [post sobre Managed Identity](https://carloscds.net/2026/11/azuremanagedidentity/) removemos os segredos de uma API. Aqui vamos fazer o mesmo com a Function: o Storage usado pelo host, o container de deploy e a fila serão acessados por uma **identidade gerenciada atribuída pelo usuário**.

```bash
az login

RG=rg-funcflex
LOCAL=eastus2
SUFIXO=$RANDOM
ST=stfuncflex$SUFIXO
APP=func-flex-$SUFIXO

az group create -n $RG -l $LOCAL
```

Nem toda região tem Flex Consumption. Confira as disponíveis com `az functionapp list-flexconsumption-locations -o table` e ajuste a variável `LOCAL`.

**Storage e identidade.** Criamos a conta, a identidade e damos a ela os papéis necessários. `Storage Blob Data Owner` é o mínimo para o host e para o container de deploy, e `Storage Queue Data Contributor` permite ler e escrever na fila:

```bash
az storage account create -n $ST -g $RG -l $LOCAL --sku Standard_LRS --allow-blob-public-access false
ST_ID=$(az storage account show -n $ST -g $RG --query id -o tsv)

az identity create -n id-funcflex -g $RG
ID_ID=$(az identity show -n id-funcflex -g $RG --query id -o tsv)
ID_CLIENT=$(az identity show -n id-funcflex -g $RG --query clientId -o tsv)
ID_PRINCIPAL=$(az identity show -n id-funcflex -g $RG --query principalId -o tsv)

for PAPEL in "Storage Blob Data Owner" "Storage Queue Data Contributor" "Storage Table Data Contributor"; do
  az role assignment create --assignee-object-id $ID_PRINCIPAL --assignee-principal-type ServicePrincipal \
    --role "$PAPEL" --scope $ST_ID
done
```

**A Function App.** O parâmetro `--flexconsumption-location` é o que cria a aplicação no Flex. Os parâmetros `--deployment-storage-*` fazem o deploy ser gravado em um container do Storage usando a identidade, e não uma chave:

```bash
az functionapp create -g $RG -n $APP --storage-account $ST \
  --flexconsumption-location $LOCAL \
  --runtime dotnet-isolated --runtime-version 11.0 \
  --instance-memory 2048 \
  --deployment-storage-name $ST --deployment-storage-container-name deploy \
  --deployment-storage-auth-type UserAssignedIdentity --deployment-storage-auth-value $ID_ID

az functionapp identity assign -g $RG -n $APP --identities $ID_ID
```

O `--instance-memory 2048` é o tamanho recomendado pela documentação para a maioria dos cenários. Para Functions leves como as deste exemplo, 512 MB também atendem e custam menos.

**Trocando as connection strings por identidade.** O `az functionapp create` ainda grava o `AzureWebJobsStorage` como connection string. Vamos substituí-lo pela versão baseada em identidade e configurar a conexão `Fila` da mesma forma:

```bash
az functionapp config appsettings set -g $RG -n $APP --settings \
  AzureWebJobsStorage__accountName=$ST \
  AzureWebJobsStorage__credential=managedidentity \
  AzureWebJobsStorage__clientId=$ID_CLIENT \
  Fila__queueServiceUri=https://$ST.queue.core.windows.net \
  Fila__credential=managedidentity \
  Fila__clientId=$ID_CLIENT

az functionapp config appsettings delete -g $RG -n $APP --setting-names AzureWebJobsStorage
```

Repare que o prefixo `Fila` é o mesmo do `Connection = "Fila"` no código. Com nada mais dependendo da chave, podemos desligá-la na conta:

```bash
az storage account update -n $ST -g $RG --allow-shared-key-access false
```

A partir daqui, nenhuma chave do Storage funciona, nem a sua nem a de ninguém. As atribuições de papel podem levar até 10 minutos para valer; se a Function não iniciar logo, espere um pouco.

### Publicando

Com o Core Tools:

```bash
func azure functionapp publish $APP
```

O deploy é gravado no container `deploy` do Storage, usando a identidade. Para chamar a `CriarPedido`, que exige chave, busque a chave da Function e faça a requisição:

```bash
CHAVE=$(az functionapp function keys list -g $RG -n $APP --function-name CriarPedido --query default -o tsv)

curl -X POST "https://$APP.azurewebsites.net/api/pedidos?code=$CHAVE" \
  -H "Content-Type: application/json" -d '{"cliente":"Carlos","valor":150.90}'
```

Os logs da `ProcessarPedido` aparecem no Application Insights ou no *Log stream* do portal.

### Medindo o cold start

O endpoint `ping` devolve há quantos segundos o processo da Function está rodando. Quando o valor é próximo de zero, a requisição pegou um cold start. Combinando com o tempo total do `curl`, dá para medir quanto ele custa:

```bash
curl -s -o resposta.json -w "tempo total: %{time_total}s\n" https://$APP.azurewebsites.net/api/ping
cat resposta.json
```

Faça o teste assim:

1. Deixe a aplicação alguns minutos sem receber requisições, até ela escalar para zero.
2. Chame o `ping` e anote o tempo total e o `processoIniciadoHaSegundos`. Essa é a chamada com cold start.
3. Chame de novo em seguida. Essa é a chamada "quente", para comparar.

Agora ative uma instância sempre pronta para o grupo HTTP:

```bash
az functionapp scale config always-ready set -g $RG -n $APP --settings http=1
```

Repita o teste depois do mesmo tempo ocioso. Com a instância sempre pronta, o `processoIniciadoHaSegundos` continua crescendo entre as chamadas, porque o processo nunca foi desligado, e o tempo da primeira chamada fica igual ao das demais. Como a configuração é por grupo, `http=1` vale para a `CriarPedido` e para o `Ping`, mas não para a `ProcessarPedido`, que continua escalando a partir de zero. Para ela, a configuração seria `function:ProcessarPedido=1`.

Para voltar ao comportamento puramente sob demanda:

```bash
az functionapp scale config always-ready delete -g $RG -n $APP --setting-names http
```

Também é possível limitar a escala máxima, o que funciona como uma proteção de custo:

```bash
az functionapp scale config set -g $RG -n $APP --maximum-instance-count 10
```

### E o custo?

O modelo de cobrança mudou, e vale entender antes de migrar:

- **Sob demanda.** Você paga pelo tempo de execução em GB-s, calculado com base no tamanho de memória da instância escolhido, e pelo número de execuções. A franquia gratuita mensal é de **100.000 GB-s e 250.000 execuções** por assinatura. No Consumption tradicional, ela é de 400.000 GB-s e 1 milhão de execuções.
- **Execução mínima de 1 segundo.** No Flex, cada execução é cobrada por no mínimo 1.000 ms, arredondados para cima a cada 100 ms. Para Functions muito curtas e muito frequentes, isso pesa, e escolher 512 MB de memória ajuda.
- **Instâncias sempre prontas** têm uma cobrança base contínua, mesmo paradas, mais o tempo de execução, e **não entram na franquia gratuita**. Use-as só onde o cold start realmente incomoda, como em uma API chamada por usuários.

Os valores por GB-s e por milhão de execuções variam por região e mudam com o tempo. Por isso, consulte a [página de preços do Azure Functions](https://azure.microsoft.com/pricing/details/functions/) e simule o seu volume na [calculadora](https://azure.microsoft.com/pricing/calculator/?service=functions). Para o teste deste post, sem instâncias sempre prontas, o uso fica dentro da franquia gratuita. Se você ativou o `http=1`, lembre-se de desativá-lo.

### Limpeza

```bash
az group delete -n $RG --yes
```

### Conclusão

O Flex Consumption não é só "o Consumption com outro nome". Ele traz escala por função, controle de memória, VNet e, principalmente, a opção de **eliminar o cold start** onde ele importa, pagando só por isso. Junto com o modelo isolado e o novo `Azure.Functions.Sdk`, é o caminho para quem tem Functions em .NET, especialmente agora que o modelo in-process chegou ao fim do suporte.

Se você ainda tem Functions no modelo in-process, a migração tem duas etapas: primeiro para o modelo isolado, depois para o Flex Consumption. Como não existe migração automática entre planos, você cria uma nova Function App no Flex e publica o código nela.

O código fonte deste exemplo está no meu GitHub: https://github.com/carloscds/CSharpSamples/tree/master/FunctionsFlex

Referências:
- [Hospedagem no plano Flex Consumption](https://learn.microsoft.com/azure/azure-functions/flex-consumption-plan)
- [Criar e gerenciar aplicativos no Flex Consumption](https://learn.microsoft.com/azure/azure-functions/flex-consumption-how-to)
- [Guia do modelo isolado do .NET](https://learn.microsoft.com/azure/azure-functions/dotnet-isolated-process-guide)
- [Migrar do modelo in-process para o modelo isolado](https://learn.microsoft.com/azure/azure-functions/migrate-dotnet-to-isolated-model)
- [Conexões baseadas em identidade](https://learn.microsoft.com/azure/azure-functions/manage-connections?pivots=functions-auth-identity)

Abraços e até a próxima!
