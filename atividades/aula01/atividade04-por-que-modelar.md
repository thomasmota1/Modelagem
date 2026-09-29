# Atividade 04 - Por que modelar?

## Enunciado

1. Selecionar pelo menos três modelos e comentar como eles se adequam aos propósitos de entendimento, comunicação, análise, projeto e documentação.

2. Sugerir representações alternativas que poderiam melhorar ou complementar alguma fraqueza desses modelos.

## Resposta

Foram escolhidos o modelo do Merge Sort, o diagrama UML de casos de uso para um comércio eletrônico e a arquitetura do Kernel do Linux.

| Modelo | Entendimento | Comunicação | Análise | Projeto | Documentação |
|---|---|---|---|---|---|
| Modelo do Merge Sort | Mostra o funcionamento do algoritmo por meio da divisão do vetor, da ordenação recursiva e da combinação das partes. | Permite explicar a lógica usando linguagem natural, pseudocódigo e diagramas, sem depender de uma linguagem específica. | Ajuda a analisar a recursão, os casos-base, as etapas do algoritmo e possíveis problemas no fluxo. | Serve como base para transformar a solução em código e definir como as etapas do algoritmo serão implementadas. | Registra o comportamento esperado do algoritmo e facilita sua consulta e manutenção. |
| Diagrama UML de casos de uso para um comércio eletrônico | Mostra os atores envolvidos e as principais funcionalidades do sistema, como consultar produtos, realizar compras e finalizar pedidos. | Cria uma linguagem comum entre usuários, analistas, desenvolvedores e outros envolvidos no sistema. | Ajuda a identificar requisitos, responsabilidades dos atores e interações com o sistema. | Apoia a definição do escopo, das funcionalidades e das responsabilidades que deverão ser implementadas. | Registra as funcionalidades esperadas e pode ser consultado durante a manutenção e evolução do sistema. |
| Arquitetura do Kernel do Linux | Mostra a organização do sistema em diferentes partes, relacionando aplicações, kernel, drivers, arquitetura e hardware. | Facilita a comunicação entre desenvolvedores ao representar visualmente os principais componentes do sistema. | Permite analisar as relações, dependências e responsabilidades entre as camadas da arquitetura. | Ajuda a definir onde novos módulos, serviços ou drivers podem ser incorporados ao sistema. | Registra a estrutura geral do kernel e serve como referência para entendimento, manutenção e substituição de componentes. |

## Representações alternativas

- O modelo do Merge Sort poderia ser complementado por um fluxograma, uma animação da divisão e combinação dos vetores ou testes com diferentes entradas. Essas representações ajudariam a visualizar melhor a recursão e a verificar o comportamento do algoritmo.

- O diagrama UML de casos de uso poderia ser complementado por um diagrama de sequência, para mostrar a ordem das interações, e por um diagrama de classes ou modelo de dados, para representar a estrutura interna do sistema.

- A arquitetura do Kernel do Linux poderia ser complementada por um diagrama de componentes ou de pacotes, mostrando com mais detalhes as dependências entre os módulos. Um diagrama de sequência também poderia representar o caminho de uma solicitação desde uma aplicação até o hardware.

## Conclusão

Os modelos escolhidos representam diferentes perspectivas da modelagem. O Merge Sort representa o funcionamento de um algoritmo, o diagrama de casos de uso representa as funcionalidades e interações de um sistema, e a arquitetura do Kernel do Linux representa a organização interna de uma plataforma computacional.

Modelar significa escolher o nível de detalhe mais útil para a conversa, análise, decisão ou implementação que precisa ser realizada. Quando um único modelo não é suficiente, mais representações podem ser utilizadas  de forma complementar para mostrar diferentes aspectos do sistema com mais clareza.