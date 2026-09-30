# Atividade 02 - Exemplos práticos de DDD

## Enunciado

1. Estudar os exemplos apresentados e fazer um breve resumo do entendimento dos casos.
2. Identificar conceitos e elementos de DDD citados nos exemplos.
3. Pesquisar e citar outros dois casos de sucesso e aplicação de DDD em sistemas conhecidos.

## Resposta

### 1. Entendimento dos exemplos apresentados

| Caso | Síntese do caso |
|---|---|
| Uber | A Uber organizou milhares de microsserviços em domínios e camadas na arquitetura DOMA (*Domain-Oriented Microservice Architecture*). Gateways se tornam pontos de entrada para cada domínio, reduzindo o número de integrações que uma equipe precisa conhecer para evoluir uma funcionalidade. |
| Netflix | O caso mostra o uso de arquitetura hexagonal para manter a lógica principal isolada das fontes de dados e integrações. A separação por portas e adaptadores torna mudanças de infraestrutura menos invasivas para o comportamento de negócio. |
| Spotify | A Spotify criou um modelo compartilhado para visualizar seu ecossistema de software: APIs, componentes e recursos formam a base; sistemas e domínios agrupam esses elementos. A finalidade é tornar dependências, responsáveis e ciclo de vida mais compreensíveis para muitas equipes. |
| iFood | No middleware financeiro DBY, workshops de DDD e EventStorming ajudaram a identificar domínios e contextos antes da decomposição do monólito. O resultado foi uma arquitetura orientada a eventos, com serviços responsáveis por dados mestres, provisão e requisições. |
| Amazon/AWS | O material apresentado pela AWS relaciona linguagem ubíqua, contextos delimitados e agregados a arquiteturas compostas. A ideia central é usar o entendimento do domínio para definir limites de serviços e padrões de acesso a dados, em vez de partir apenas da tecnologia escolhida. |

### 2. Elementos de DDD identificados

| Elemento | Como aparece nos exemplos |
|---|---|
| Domínio e subdomínios | Uber agrupa serviços por responsabilidades de negócio; iFood identifica domínios financeiros antes de separar serviços. |
| Contexto delimitado | Os domínios do iFood e os agrupamentos da Uber evitam que uma mesma regra ou modelo seja compartilhado sem limite claro. |
| Linguagem ubíqua | Spotify cria definições comuns para APIs, componentes, recursos, sistemas e domínios; iFood usa uma linguagem única entre produto e engenharia. |
| Separação de responsabilidades | A arquitetura hexagonal da Netflix e os gateways da Uber isolam interfaces externas da lógica que precisa permanecer estável. |
| Eventos de domínio | No iFood, eventos conectam serviços de forma assíncrona e permitem que cada domínio evolua com menor acoplamento. |
| Agregados e modelos de dados | O material da AWS mostra como agregados e padrões de acesso podem orientar uma implementação consistente, inclusive no desenho de persistência. |

### 3. Outros casos pesquisados

| Sistema | Aplicação de DDD | Resultado observado |
|---|---|---|
| Monzo Customer Operations | A Monzo usou princípios de DDD para remodelar seus produtos de dados de operações, delimitando entidades de negócio como tarefas, agentes e atividades programadas. | O modelo de tarefas, antes amplo e inconsistente, passou a ter um núcleo menor, com definição mais clara, propriedade explícita e possibilidade de reutilização por outros domínios. |
| SonarCloud | A Sonar dividiu a evolução de uma aplicação monolítica em domínios de negócio atribuídos a equipes independentes e criou uma API unificada para expô-los. | A modernização permite evoluir funcionalidades por domínio e refatorar gradualmente partes antigas com menor acoplamento. |

### Referências consultadas

- [Uber Engineering - Introducing Domain-Oriented Microservice Architecture](https://www.uber.com/do/en/blog/microservice-architecture/)
- [Netflix TechBlog - Ready for changes with Hexagonal Architecture](https://netflixtechblog.com/ready-for-changes-with-hexagonal-architecture-b315ec967749)
- [Spotify Engineering - Software Visualization: Challenge, Accepted](https://engineering.atspotify.com/2022/07/software-visualization-challenge-accepted)
- [AWS - Como iFood se beneficiou da arquitetura orientada a eventos](https://aws.amazon.com/pt/blogs/aws-brasil/como-ifood-se-beneficiou-da-arquitetura-orientada-a-eventos-para-modernizar-seu-midware-financeiro/)
- [AWS - Domain-Driven Design for Composable Architectures](https://aws.amazon.com/video/watch/07104c7732d/)
- [Monzo - From Dashboards to Data Products](https://monzo.com/blog/from-dashboards-to-data-products-how-we-are-redesigning-analytics-in-monzo)
- [AWS Architecture Blog - How Sonar built a unified API on AWS](https://aws.amazon.com/blogs/architecture/how-sonar-built-a-unified-api-on-aws/)
