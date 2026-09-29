# Atividade 01 - Conceitos básicos: entrega de comidas

## Enunciado

Considerar uma aplicação de entrega de comidas e refletir sobre o próprio modelo mental:

1. Descrever um cenário desde o pedido até a efetivação da entrega.
2. Descrever atores, produtos e artefatos, ações e operações, e relacionamentos.
3. Criar um diagrama ilustrativo.
4. Comparar, se possível, com o modelo de outro estudante.

## 1. Cenário de uso

O cliente abre a aplicação, informa o endereço e escolhe um restaurante. Consulta o cardápio, seleciona os itens e monta o pedido. A aplicação calcula o valor dos produtos, da entrega e das taxas. O cliente escolhe uma forma de pagamento e confirma o pedido.

Depois da confirmação, o restaurante recebe a solicitação e aceita ou recusa o pedido. Se aceitar, começa a preparação. A plataforma procura um entregador disponível. O entregador aceita a entrega, acompanha o endereço do restaurante, coleta o pedido e segue até o endereço do cliente. Ao receber o pedido, o cliente confirma a entrega e pode avaliar o restaurante e o entregador.

## 2. Elementos do modelo

### Atores

- Cliente: pesquisa restaurantes, monta o pedido, paga e acompanha a entrega.
- Restaurante: mantém o cardápio, aceita o pedido e prepara a comida.
- Entregador: aceita a entrega, coleta o pedido e entrega ao cliente.
- Plataforma: coordena pedidos, pagamentos, notificações, localização e estados da entrega.
- Serviço de pagamento: autoriza ou recusa a transação.

### Produtos e artefatos

- restaurante e cardápio;
- item do cardápio;
- pedido;
- comprovante ou autorização de pagamento;
- solicitação de entrega;
- localização e previsão de entrega;
- avaliação e recibo.

### Ações e operações

| Ação | Quem inicia | Resultado esperado |
|---|---|---|
| Consultar cardápio | Cliente | Itens e preços disponíveis são exibidos. |
| Criar pedido | Cliente | Pedido fica em estado de rascunho. |
| Confirmar pagamento | Cliente e serviço de pagamento | Pedido é pago ou recebe uma falha de pagamento. |
| Aceitar pedido | Restaurante | Pedido passa para preparação. |
| Solicitar entrega | Plataforma | Entregadores disponíveis são consultados. |
| Aceitar entrega | Entregador | Uma entrega fica associada ao pedido. |
| Confirmar coleta | Entregador | Pedido passa para em trânsito. |
| Confirmar entrega | Cliente ou entregador | Pedido é encerrado. |
| Cancelar pedido | Cliente, restaurante ou plataforma | Pedido é cancelado conforme as regras do momento. |

### Relacionamentos

O cliente cria o pedido; o pedido contém itens do cardápio e pertence a um restaurante; o restaurante prepara o pedido; a plataforma coordena o pagamento e a entrega; o entregador transporta o pedido; e o cliente confirma o recebimento. O pagamento está relacionado ao pedido, mas é processado por um serviço externo.

## 3. Diagrama ilustrativo

![Diagrama do aplicativo de entrega de comidas](imagens/atividade01-diagrama-serviço-entregas.jpg)

### Premissas adotadas

- O pagamento é autorizado antes do início da preparação.
- A plataforma trabalha com restaurantes e entregadores cadastrados.
- O pedido pode ser cancelado, mas as regras de reembolso não foram detalhadas.
- A localização e a previsão de entrega são informações atualizadas durante o processo.

## 4. Comparação com outro estudante

Foi comparado com o modelo realizado pelo Gabriel Francisco.
![Diagrama do aplicativo de entrega de comidas feito pelo colega](imagens/atividade01-colega.jpg)

| Ponto | Meu modelo | Modelo  do colega |
|---|---|---|
| Atores principais | Cliente, restaurante, entregador, plataforma e serviço de pagamento. | Cliente, restaurante, entregador e aplicativo. O pagamento aparece como uma etapa do aplicativo, sem um serviço separado. |
| Estados do pedido | Criado, pago, aceito, em preparação, em trânsito e concluído. | Recebido, aceito pelo restaurante, em preparo, coletado, entregue ou cancelado. |
| Elementos em comum | Pedido, restaurante, pagamento e entrega. | Pedido, cardápio, restaurante, entregador, localização e confirmação de entrega. |
| Diferenças | Meu modelo separa pagamento e plataforma e explicita o cancelamento conforme as regras do momento. | O modelo agrupa as responsabilidades no aplicativo e destaca as notificações de confirmação, preparo, saída para entrega e conclusão. |

### Análise da comparação

Os dois modelos concordam no fluxo principal: o cliente escolhe itens, o restaurante prepara o pedido, um entregador realiza o transporte e o cliente confirma o recebimento. O meu modelo é mais detalhado para analisar responsabilidades e estados do pedido, principalmente no pagamento e no cancelamento. Já o modelo do colega é mais simples para explicar a experiência do cliente, pois destaca as mudanças de status recebidas no aplicativo. A combinação das duas perspectivas produziria um modelo mais completo: o fluxo visível para o cliente e os serviços que sustentam cada etapa.
