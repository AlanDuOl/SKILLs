---
name: ports-and-adapters
description: "Use when: implementar arquitetura hexagonal, definir Ports & Adapters, separar domínio de infraestrutura, criar interfaces de entrada e saída, modelar adaptadores de banco, API, mensageria, IA ou fila em .NET e C#."
---

# Skill: Ports & Adapters (Arquitetura Hexagonal)

## Propósito e quando usar

Use esta skill para implementar ou revisar uma arquitetura hexagonal (Ports and Adapters), mantendo as decisões de negócio definidas no domínio e nos casos de uso independentes de frameworks, bancos, APIs externas, IA e mensageria.

Esta skill não define nem altera regras de negócio. Ela transforma decisões já estabelecidas no domínio e nos casos de uso em limites arquiteturais, portas, adaptadores e componentes de infraestrutura.

Ela se aplica quando for necessário:

- criar ou refatorar uma aplicação em camadas;
- separar regra de negócio de tecnologia;
- definir portas de entrada e saída;
- criar adaptadores para banco de dados, API HTTP, fila, eventos, Semantic Kernel, serviços externos ou autenticação;
- implementar casos de uso com baixo acoplamento;
- preparar testes sem depender de infraestrutura real.

## Fluxo obrigatório de execução

### 1. Definir os limites das camadas

Em aplicações .NET, cada camada deve ser implementada em um projeto (`.csproj`) separado. Pastas e namespaces ajudam a organizar o código, mas não impedem dependências inválidas em tempo de compilação.

Use referências entre projetos para impor esta direção:

```text
Api -> Application -> Domain
Api -> Infrastructure -> Application
```

- `Domain` não referencia nenhum outro projeto da solução;
- `Application` referencia somente `Domain`;
- `Infrastructure` referencia `Application` e, quando necessário, `Domain`;
- `Api` referencia `Application` e `Infrastructure` para compor e iniciar a aplicação;
- projetos de teste referenciam somente os projetos que precisam testar.

Não coloque fontes de camadas diferentes no mesmo projeto nem use referências circulares. Antes de criar ou reorganizar projetos, inspecione os `.csproj` existentes e preserve os limites acima.

Identifique claramente:

- **Domínio:** entidades, agregados, objetos de valor e regras de negócio;
- **Aplicação:** casos de uso, modelos de aplicação e contratos das portas;
- **Infraestrutura:** componentes que traduzem entre as portas da camada de aplicação e as tecnologias externas;
- **Adaptadores:** banco, HTTP, mensageria, autenticação, IA, cache, filas e SDKs;

A direção das dependências deve ser:

- adaptadores de entrada dependem das portas de entrada da aplicação;
- aplicação depende do domínio e de abstrações para suas dependências externas;
- adaptadores de saída implementam as portas de saída da aplicação;
- domínio não depende de nada externo a ele.

Exemplo ilustrativo de organização. Adapte nomes e diretórios às necessidades do projeto:

```text
src/
├── Domain/                  # Projeto DesenvolvimentoIa.Domain
│   ├── DesenvolvimentoIa.Domain.csproj
│   ├── Entities/            # Conceitos de negócio com identidade
│   ├── ValueObjects/        # Valores de negócio imutáveis
│   ├── Aggregates/          # Agrupamento de entidades e objetos de valor
│   ├── Services/            # Serviços de domínio que envolvem múltiplos objetos
├── Application/             # Projeto DesenvolvimentoIa.Application
│   ├── DesenvolvimentoIa.Application.csproj
│   ├── UseCases/            # Casos de uso da aplicação
│   ├── Services/            # Serviços de aplicação e coordenação de fluxos
│   ├── Mappers/             # Mapeamentos entre modelos, quando necessários
│   ├── Models/              # Definição de modelos da aplicação
│   └── Ports/               # Contratos de entrada e saída da aplicação
│       ├── In/              # Portas de entrada
│       └── Out/             # Portas de saída
├── Infrastructure/          # Projeto DesenvolvimentoIa.Infrastructure
│   ├── DesenvolvimentoIa.Infrastructure.csproj
│   ├── Adapters/            # Adaptadores das portas da camada de aplicação
│   ├── Services/            # Serviços técnicos de infraestrutura
│   ├── Mappers/             # Mapeamentos entre modelos externos e da aplicação
│   ├── Models/              # Definição de modelos de infraestrutura
├── Api/                     # Projeto executável DesenvolvimentoIa.Api
│   ├── DesenvolvimentoIa.Api.csproj
│   ├── Program.cs           # Composition root e inicialização do host
│   ├── Controllers/         # Adaptadores de entrada HTTP
│   ├── Middleware/          # Pipeline HTTP
│   └── Models/              # DTOs e modelos de transporte da API
└── Tests/                   # Projetos de teste separados
    ├── Unit/                # Testes unitários das camadas de aplicação e domínio
    └── Integration/         # Testes de integração de infraestrutura
```

Controllers, middleware e DTOs específicos do transporte HTTP pertencem ao projeto `Api`, não a `Infrastructure`. A infraestrutura contém adaptadores de saída e integrações técnicas; o projeto executável referencia Application e Infrastructure e configura a composição da aplicação.

### 2. Definir as portas

As portas de entrada representam operações expostas pelos casos de uso:

- `IChatRequestHandler`
- `IAgentDispatcher`
- `IOrderCreationUseCase`
- `IUserSessionUseCase`

As portas de saída representam dependências externas necessárias aos casos de uso:

- `IMessageRepository`
- `IUserRepository`
- `IVectorSearchService`
- `ILLMProvider`
- `IEventPublisher`

A aplicação define os contratos, e os adaptadores concretos os implementam. Prefira interfaces pequenas e específicas, evitando contratos que misturem responsabilidades.

Exemplo de porta de saída:

```csharp
public interface IVectorSearchService
{
    Task<IReadOnlyList<SearchResult>> SearchAsync(string query, int limit, CancellationToken cancellationToken);
}
```

### 3. Implementar casos de uso e adaptadores

Os casos de uso devem:

- receber modelos de entrada por uma porta de entrada;
- decidir a sequência de ações;
- coordenar o fluxo definido pelas regras de negócio;
- invocar portas de saída;
- manipular objetos do domínio;
- devolver um resultado de aplicação pela porta de entrada.

Os adaptadores devem:

- implementar as interfaces das portas;
- converter dados entre a camada de aplicação e o formato externo;
- só se comunicar com outros componentes por contratos apropriados;
- encapsular frameworks e tecnologias.

Exemplos:

- Web API: controllers, endpoints, DTOs e mapeamentos;
- persistência: EF Core, SQL Server, PostgreSQL, PgVector, Redis ou Qdrant;
- IA: Semantic Kernel, OpenAI, Azure OpenAI ou modelos locais;
- mensageria: Kafka, RabbitMQ ou Service Bus;
- autenticação: middleware de autenticação.

Não permita vazamento de detalhes de infraestrutura:

- não exponha tipos específicos de tecnologia, como EF Core, Dapper ou provedores de IA, na camada de aplicação e domínio;
- faça o mapeamento explicitamente entre as camadas;
- não introduza ou altere regras de negócio ao implementar portas e adaptadores.

### 4. Validar o desenho

Antes de concluir, confirme:

- [ ] O domínio contém somente regras e modelos de negócio e não referencia infraestrutura.
- [ ] A aplicação define casos de uso e portas, dependendo apenas do domínio e de abstrações.
- [ ] As regras de negócio foram definidas previamente no domínio e nos casos de uso, fora do escopo desta skill.
- [ ] Cada camada está em seu próprio projeto .NET, e as referências entre projetos respeitam a direção das dependências.
- [ ] Cada responsabilidade externa necessária possui uma porta apropriada.
- [ ] Os adaptadores implementam contratos e não adicionam regras de negócio indevidas.
- [ ] A infraestrutura está isolada em módulos específicos.
- [ ] A troca de persistência, IA ou mensageria não exige reescrever as regras de negócio.
- [ ] Os testes do domínio e dos casos de uso podem ser executados sem infraestrutura real.

## Exemplos de prompts úteis para ativar esta skill

- "Refatore esta API para arquitetura hexagonal com Ports and Adapters."
- "Separe o domínio da infraestrutura e defina as portas de entrada e saída para este caso de uso."
- "Crie os adaptadores para banco, IA e Web API mantendo o domínio isolado."
- "Aplique arquitetura hexagonal em .NET com interfaces para repositórios e provedores externos."
- "Revise este desenho arquitetural e identifique vazamentos de infraestrutura para o domínio."

## Observações de projeto

Para este projeto, a aplicação deve preservar o alinhamento com as diretrizes do repositório:

- usar camadas bem definidas (Domain, Application, Infrastructure);
- evitar SQL livre em regra de negócio;
- utilizar abstrações e contratos fortes para persistência, IA e integração externa;
- seguir princípios SOLID e manter o domínio imune a detalhes de implementação tecnológica.
