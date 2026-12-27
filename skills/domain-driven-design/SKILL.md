---
name: domain-driven-design
description: "Use when: modelar ou revisar a camada de domínio e os casos de uso da aplicação com Domain-Driven Design (DDD), definir entidades, agregados, value objects, serviços de domínio e eventos, ou validar invariantes e orquestração"
---

# Skill: Domain-Driven Design (DDD)

## Propósito e quando usar

Use esta skill para modelar regras de negócio na camada `Domain` e coordenar casos de uso na camada `Application`, mantendo o domínio independente de detalhes técnicos.

Ela se aplica quando for necessário:

- identificar entidades, agregados e objetos de valor;
- decidir onde uma regra de negócio deve ser implementada;
- criar serviços de domínio ou eventos de domínio;
- modelar casos de uso que coordenam o domínio;
- definir a responsabilidade dos casos de uso e sua relação com o domínio;
- preparar testes unitários para o domínio e os casos de uso.

## Limites das camadas

Mantenha o seguinte limite entre as duas camadas:

- **Domain:** modelo e regras de negócio puros;
- **Application:** casos de uso, orquestração e modelos de entrada e saída necessários ao fluxo da aplicação.

A camada `Domain` não deve depender de `Application` nem de detalhes técnicos externos.

A camada `Application` pode depender do domínio. Seus casos de uso devem coordenar o fluxo da aplicação sem assumir invariantes que pertencem ao domínio ou acoplar o domínio a detalhes técnicos.

## Fluxo de modelagem

### 1. Entender o negócio

Antes de criar classes, identifique:

- termos usados pelo negócio e seu significado;
- regras, invariantes e condições de validade;
- comandos, consultas e resultados esperados;
- ciclo de vida dos objetos;
- eventos relevantes para o negócio;
- limites entre contextos ou responsabilidades diferentes.
- diferenças entre validações de entrada, invariantes do domínio e falhas esperadas do negócio;
- limites de consistência e transação necessários para cada operação.

Use o vocabulário do negócio nos nomes do código. Quando um termo for ambíguo, registre a decisão ou esclareça o significado antes de modelar.

### 2. Definir o agregado e suas invariantes

Use um agregado para agrupar objetos que precisam permanecer consistentes dentro da mesma transação de negócio.

Ao definir um agregado:

- escolha uma entidade raiz com identidade e ciclo de vida próprios;
- mantenha as invariantes dentro do agregado;
- exponha operações que expressem intenções de negócio;
- proteja o estado interno contra alterações inválidas;
- referencie outros agregados por identidade, e não por navegação direta;
- mantenha o agregado pequeno o suficiente para preservar consistência e desempenho.
- trate o agregado como o principal limite de consistência da operação de negócio;
- evite exigir consistência transacional entre agregados sem uma justificativa clara da regra.

Não transforme tabelas ou relacionamentos de banco automaticamente em agregados. O limite deve ser definido pelas regras e pela consistência exigida pelo negócio.

### 3. Escolher o tipo de objeto

Use a abstração que melhor representa a regra:

- **Entidade:** possui identidade e continuidade ao longo do tempo;
- **Value Object:** é definido por seus valores, não possui identidade própria e deve ser imutável;
- **Agregado:** conjunto de objetos protegido por uma entidade raiz;
- **Serviço de domínio:** regra significativa que não pertence naturalmente a uma única entidade ou value object;
- **Evento de domínio:** fato de negócio ocorrido, expresso no passado e independente de mecanismos externos;
- **Regra ou policy:** decisão de negócio reutilizável que pode ser isolada quando isso melhorar a clareza.

Evite criar serviços de domínio apenas para agrupar métodos utilitários. A regra deve permanecer na entidade ou value object sempre que houver um comportamento claramente associado a ele.

### 4. Implementar o comportamento

Modele comportamento, não apenas dados:

- valide invariantes nas operações do domínio;
- use métodos com intenção de negócio, como `Approve`, `Cancel` ou `AddItem`, em vez de setters públicos genéricos;
- mantenha construtores e fábricas incapazes de criar estados inválidos;
- retorne resultados explícitos para falhas esperadas de negócio;
- não coloque preocupações técnicas no domínio.

O caso de uso deve:

- validar formato, presença e autorização da entrada sem duplicar invariantes do domínio;
- obter os dados necessários e coordenar os objetos do domínio;
- delimitar a unidade de transação definida pelo fluxo de negócio;
- retornar um resultado de aplicação que represente sucesso ou falha esperada.

Ele não deve duplicar invariantes que pertencem ao modelo de domínio nem transformar regras de negócio em validações genéricas.

### 5. Publicar eventos de domínio

Use eventos de domínio para representar fatos relevantes entre partes do modelo sem acoplá-lo a mecanismos externos.

Um evento de domínio deve:

- representar um fato que já ocorreu;
- conter somente dados do negócio;
- ser imutável depois de criado;
- ser criado pelo agregado ou pelo domínio;
- ser tratado pela aplicação ou por um componente apropriado.

Não confunda evento de domínio com evento de integração. O domínio apenas registra o fato de negócio; integração e transporte ficam fora do escopo desta skill.

## Regras de teste

Teste o domínio sem dependências externas reais.

Priorize testes para:

- criação válida e rejeição de estados inválidos;
- transições de estado do agregado;
- invariantes e regras de negócio;
- igualdade e imutabilidade de value objects;
- eventos gerados por operações relevantes;
- cenários de fronteira e falhas esperadas.

Teste casos de uso separadamente, usando stubs ou mocks para suas dependências externas. O foco deve ser verificar a coordenação do fluxo e sua interação com o domínio, sem substituir os testes das regras de negócio.

## Anti-padrões

Evite:

- entidades anêmicas com toda a regra em services de aplicação;
- classes de domínio acopladas a tecnologias externas;
- agregados que representam o banco em vez de invariantes de negócio;
- value objects mutáveis ou sem validação;
- consultas e persistência dentro de entidades;
- eventos de domínio acoplados a mecanismos de integração ou formatos externos;
- validações duplicadas em controller, caso de uso e domínio sem uma fonte clara da regra.

## Checklist de validação

Antes de concluir, confirme:

- [ ] O modelo usa o vocabulário do negócio e possui limites compreensíveis.
- [ ] Cada agregado tem uma raiz e protege suas invariantes.
- [ ] As entidades expõem comportamento, não apenas setters e propriedades públicas.
- [ ] Value objects são imutáveis e validam seus próprios valores.
- [ ] Regras que pertencem ao domínio não foram duplicadas na aplicação ou na API.
- [ ] O domínio não referencia detalhes técnicos externos.
- [ ] Eventos de domínio não dependem de mecanismos externos.
- [ ] A validação de entrada não duplica invariantes do domínio.
- [ ] Os limites de consistência e transação estão explícitos para o caso de uso.
- [ ] Os testes do domínio executam sem dependências externas reais.
- [ ] Os casos de uso coordenam o fluxo sem absorver invariantes do domínio.
