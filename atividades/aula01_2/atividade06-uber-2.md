# Atividade 06 - Como funciona a Uber? (2)

## Enunciado

Comparar o modelo criado com os modelos dos colegas, discutir similaridades e diferenças e tentar definir um modelo combinado e melhor.

## Comparação por perspectiva

| Perspectiva | O que fica mais visível | Limitação |
|---|---|---|
| Fluxo de atividades | Solicitação, aceite, deslocamento, viagem e finalização. | Não detalha o negócio nem a estrutura dos serviços. |
| Modelo de negócio e ecossistema | Passageiro, motorista, plataforma, mapas, pagamento e parceiros. | Pode não mostrar cada passo da corrida. |
| Projeção futura da plataforma | Possíveis modalidades, expansão e mudanças no serviço. | É uma hipótese e pode não refletir a implementação atual. |
| Arquitetura de alto nível | Aplicativo, serviços, dados e integrações. | É mais difícil de entender para o usuário comum. |

## Comparação com os colegas

## Modelo do colega

![Modelo do colega sobre o funcionamento da Uber](imagens/atividade06-uber-colega-horizontal.png)

O modelo do colega representa o fluxo de forma direta entre três elementos: usuário, plataforma Uber e motorista. O usuário solicita a corrida pelo aplicativo; a plataforma localiza um motorista próximo e calcula o valor; em seguida, o motorista recebe a solicitação, utiliza o GPS para chegar até o usuário e pode avaliar o cliente ao fim da corrida.

| Ponto | Meu modelo | Modelo do colega |
|---|---|---|
| Atores identificados | Passageiro, motorista, plataforma, mapas e pagamento. | Usuário, plataforma Uber, motorista e GPS. |
| Início do fluxo | Passageiro informa origem e destino. | Usuário solicita uma corrida pelo aplicativo. |
| Ponto de maior detalhe | Pareamento e execução da viagem. | Localização do motorista mais próximo, cálculo do valor e orientação do motorista pelo GPS. |
| Diferença mais importante | Separei estimativa, aceite e pagamento. | O modelo concentra o fluxo na relação entre usuário, plataforma e motorista, sem separar o pagamento ou os serviços internos. |

Os dois modelos concordam que a plataforma conecta usuário e motorista e usa localização para viabilizar a corrida. O meu modelo detalha mais as etapas internas da solicitação e do pagamento. O modelo do colega é mais simples e facilita entender rapidamente a sequência principal do serviço.

## Modelo combinado proposto

```mermaid
flowchart LR
    P[Passageiro] --> APP[Aplicativo]
    APP --> MAP[Localização e rotas]
    APP --> F[Estimativa e solicitação]
    F --> MATCH[Serviço de pareamento]
    MATCH --> M[Motorista]
    M --> TRIP[Corrida em andamento]
    TRIP --> MAP
    TRIP --> PAY[Pagamento]
    TRIP --> RATE[Avaliações]
    P --> RATE
    M --> RATE
    APP --> DATA[Histórico da conta]
```

Esse modelo combina o fluxo principal com os elementos externos mais importantes. Ele é melhor do que o desenho inicial para uma conversa geral, mas ainda não descreve regras como cancelamento, preço dinâmico, suporte, segurança e diferentes tipos de serviço.
