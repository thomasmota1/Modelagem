# Atividade 01 - Origens e evolução

## Enunciado

1. Pesquisar as principais técnicas desenvolvidas ao longo dos anos envolvendo modelagem de software, citando pelo menos um exemplo notável de cada década.
2. Indicar os recursos que melhor explicam as técnicas encontradas.
3. Descrever o propósito e a aplicação de cada técnica quando foi proposta e comentar se ainda é relevante.
4. Ilustrar com exemplos de modelos gerados pelas técnicas, destacando as ferramentas utilizadas.

## 1. Linha do tempo

As décadas abaixo não representam uma substituição completa de uma técnica pela outra. Muitas continuam sendo usadas, mas com objetivos e ferramentas diferentes.

| Década | Exemplo notável | Propósito na época | Relevância atual |
|---|---|---|---|
| 1960 | Fluxogramas e decomposição funcional, junto da consolidação da Engenharia de Software como preocupação de projeto. | Tornar o raciocínio sobre algoritmos e sistemas grandes mais explícito e discutível. | Ainda útil para fluxos simples, embora não seja suficiente para descrever sistemas modernos. |
| 1970 | Análise estruturada com DFDs e modelo Entidade-Relacionamento. | Representar processos, fluxos de dados e informações antes da implementação. | DFDs aparecem em documentação legada e ER continua muito importante para modelagem de dados. |
| 1980 | Métodos de análise e projeto orientados a objetos, como o método de Booch, e cartões CRC. | Organizar o projeto a partir de objetos, responsabilidades, operações e colaborações. | A ideia de responsabilidade e colaboração continua útil; as notações foram absorvidas ou substituídas em muitos contextos pela UML. |
| 1990 | UML, unificando ideias de Booch, OMT e OOSE. | Reduzir a fragmentação das notações e criar uma linguagem comum para vários tipos de diagrama. | Continua sendo uma referência, especialmente em documentação, ensino, sistemas críticos e ferramentas CASE. |
| 2000 | Modelagem ágil, DDD e Model-Driven Architecture. | Usar modelos de maneira pragmática, aproximar o modelo do domínio e separar aspectos independentes da plataforma. | Continua relevante quando o modelo ajuda uma decisão real; a MDA segue como abordagem e conjunto de padrões da OMG. |
| 2010 | C4 Model para visualização de arquitetura e EventStorming para modelagem colaborativa de domínios. | Explicar arquitetura em níveis e descobrir processos de negócio com participação de pessoas técnicas e especialistas do domínio. | Ambos permanecem úteis, principalmente para alinhamento entre públicos diferentes. |
| 2020 | Consolidação de modelos como código, DSLs e colaboração versionada, por exemplo Structurizr DSL. | Manter modelos próximos do código, gerar visões diferentes e registrar mudanças em controle de versão. | É uma tendência em evolução, não uma técnica única e fechada. Deve ser usada quando a rastreabilidade compensa o custo da ferramenta. |

## 2. Recursos consultados

| Recurso | Técnica ou marco explicado |
|---|---|
| [Relatório da conferência da NATO de 1968](https://archives.nato.int/conference-on-computer-software-engineering-7th-to-11th-october-1968) | Contexto da Engenharia de Software e dos problemas de projeto, produção e manutenção de sistemas. |
| DeMarco, *Structured Analysis and System Specification*, [Google Books](https://books.google.com/books?id=ZuEdnYuPtfQC) | Análise estruturada, DFDs, decomposição e especificação. |
| Chen, *The Entity-Relationship Model*, [ACM DOI](https://doi.org/10.1145/320434.320440) | Origem do modelo Entidade-Relacionamento e da notação diagramática para projeto de bancos de dados. |
| Booch, *Object-Oriented Development*, [registro bibliográfico](https://dblp.org/rec/journals/tse/Booch86) | Desenvolvimento orientado a objetos e decomposição baseada em objetos. |
| Beck e Cunningham, [A Laboratory for Teaching Object-Oriented Thinking](https://c2.com/doc/oopsla89/paper.html) | Cartões CRC, com classe, responsabilidade e colaborador. |
| [Histórico oficial da UML na OMG](https://www.omg.org/uml/why-uml-is-important.htm) e [especificação UML](https://www.omg.org/spec/UML/) | Unificação das notações e evolução da UML. |
| [Manifesto para Desenvolvimento Ágil](https://agilemanifesto.org/) | Contexto para modelagem pragmática e documentação orientada ao valor. |
| [Model Driven Architecture da OMG](https://www.omg.org/mda/) | Separação entre modelos independentes e específicos de plataforma. |
| [Site oficial do C4 Model](https://c4model.com/) | Abstrações de contexto, sistemas, contêineres, componentes e código. |
| [Site oficial do EventStorming](https://www.eventstorming.com/book/) | Modelagem colaborativa de processos e domínios; origem atribuída a Alberto Brandolini em 2013. |
| [Documentação do Structurizr](https://docs.structurizr.com/) | Modelos como código, C4 e geração de várias visões a partir de um modelo textual. |

## 3. Propósito e aplicação das técnicas

### Fluxogramas e decomposição funcional

Servem para representar uma sequência de ações e decisões. Foram importantes quando era necessário tornar algoritmos e processos mais fáceis de discutir antes da codificação. Hoje continuam adequados para processos pequenos e para explicar lógica a um público amplo, mas ficam difíceis de manter quando há muitas exceções ou paralelismo.

### Análise estruturada e DFD

A análise estruturada separa processos, fluxos de dados, depósitos de dados e entidades externas. Um DFD é útil para analisar entradas, transformações e saídas sem começar pelos detalhes da implementação. Atualmente ainda pode ser encontrado em documentação de sistemas legados, integrações e processos, embora outros diagramas sejam mais comuns em projetos novos.

### Modelo Entidade-Relacionamento

O modelo ER representa entidades, atributos e relacionamentos para apoiar o projeto de dados. Ele continua relevante porque bancos de dados ainda precisam de uma visão conceitual antes da definição das tabelas. Ferramentas de modelagem de dados e alguns recursos de bancos de dados continuam oferecendo diagramas ER.

### Orientação a objetos e cartões CRC

Os métodos orientados a objetos deslocaram o foco de uma decomposição somente funcional para objetos, responsabilidades e relações. Os cartões CRC tornam a discussão concreta e permitem experimentar responsabilidades antes de criar classes no código. A técnica é simples e ainda pode ser útil em oficinas, ensino e descoberta inicial do domínio.

### UML

A UML padroniza uma família de diagramas para representar estrutura e comportamento. Ela pode ser usada para entender requisitos, discutir projeto, analisar relações e documentar decisões. Continua relevante, mas não é necessário usar todos os diagramas em todos os projetos. A escolha deve considerar o objetivo e o público.

### Modelagem ágil, DDD e MDA

A modelagem ágil enfatiza modelos suficientes para apoiar o trabalho, evitando documentação produzida sem propósito. DDD dá atenção ao domínio, à linguagem usada pelas pessoas especialistas e às fronteiras do modelo. MDA propõe separar a descrição independente de plataforma das descrições específicas de implementação. As três ideias continuam aplicáveis, desde que o modelo ajude a reduzir incerteza ou orientar uma decisão.

### C4, EventStorming e modelos como código

O C4 organiza a comunicação da arquitetura por níveis de zoom. EventStorming facilita a descoberta coletiva de eventos, regras e processos com pessoas do negócio e da tecnologia. Modelos como código representam diagramas em texto versionável e permitem gerar mais de uma visão a partir de uma fonte comum. Essas abordagens são complementares: uma ajuda a conversar sobre arquitetura, outra sobre domínio e processos, e a terceira sobre manutenção do próprio modelo.

## 4. Exemplos de modelos e ferramentas

| Técnica | Exemplo de modelo | Ferramentas possíveis |
|---|---|---|
| Fluxograma | Fluxo de matrícula ou entrega de comida. | diagrams.net, Canva, Miro ou PlantUML. |
| DFD | Entrada de pedido, processamento de pagamento e saída de confirmação. | diagrams.net, Lucidchart ou ferramenta CASE. |
| ER | Cliente, Pedido, Item e Pagamento. | brModelo, MySQL Workbench, diagrams.net ou outra ferramenta de banco. |
| CRC | Cartões para Cliente, Pedido e Entregador com responsabilidades e colaboradores. | Papel, quadro, Miro ou cartões digitais. |
| UML | Diagrama de atividade do Quick Sort ou diagrama de classes da entrega. | PlantUML, StarUML, Visual Paradigm ou diagrams.net. |
| C4 | Contexto e contêineres de uma aplicação de streaming. | Structurizr, Structurizr DSL, PlantUML ou Mermaid. |
| EventStorming | Linha de eventos de um pedido desde a criação até a entrega. | Post-its, Miro ou FigJam. |

### Exemplo de modelo ER simplificado

```mermaid
erDiagram
    CLIENTE ||--o{ PEDIDO : realiza
    RESTAURANTE ||--o{ PEDIDO : recebe
    PEDIDO ||--|{ ITEM_PEDIDO : possui
    ITEM_CARDAPIO ||--o{ ITEM_PEDIDO : aparece_em
    PEDIDO ||--|| PAGAMENTO : possui
    PEDIDO ||--o| ENTREGA : gera
```

## Observações e cuidados

- As décadas são aproximações didáticas. Uma técnica pode ter sido criada no fim de uma década e popularizada na seguinte.
- Não afirmar que DFD, ER, UML, C4 ou EventStorming resolvem todos os problemas de modelagem. Cada técnica tem escopo e limitações.
- [PREENCHER] Inserir capturas dos modelos realmente produzidos e indicar a ferramenta usada em cada imagem.
- [PREENCHER] Conferir com o professor se a exigência de “cada década” inclui a década de 2020 ou se o recorte deve terminar em 2000.
