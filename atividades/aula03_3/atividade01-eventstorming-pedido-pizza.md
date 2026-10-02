# Atividade 01 - EventStorming: pedido de pizza

## Enunciado

Modelar o processo de pedido de pizza usando a gramática de cores do EventStorming.

1. Identificar a pessoa e a motivação que iniciam o fluxo.
2. Indicar as informações consultadas, o comando realizado, o sistema envolvido e os eventos de domínio resultantes.
3. Definir políticas que reagem aos eventos e os modelos de leitura necessários para os participantes.
4. Levantar pontos críticos do processo, incluindo a possibilidade de pizza personalizada e o uso de cupons.
5. Verificar se o caminho principal do pedido está completo, da intenção inicial até o resultado para o cliente.

## Resposta

### Visão do cenário

O processo começa quando uma pessoa quer pedir uma pizza e possui condições para concluir a compra. Antes de tomar a decisão, ela consulta as opções disponíveis. A escolha é convertida em um comando; o sistema trata esse comando, registra fatos que ocorreram e políticas reagem a esses fatos para preparar, entregar e acompanhar o pedido.

### Elementos da gramática de cores

| Elemento | Identificação no cenário | Papel no processo |
|---|---|---|
| Pessoa | Cliente | Escolhe as pizzas, informa a entrega e confirma o pedido. |
| Motivação | Cliente com fome e saldo ou forma de pagamento disponível | Explica por que o fluxo é iniciado, sem ser uma ação do sistema. |
| Modelo de leitura | Cardápio disponível | Mostra pizzas, ingredientes, tamanhos, preços, disponibilidade e prazo estimado. |
| Comando | `FecharPedido` | Expressa a intenção atual do cliente de confirmar a escolha. |
| Sistema | Sistema de pedidos | Valida o pedido, calcula o valor, registra a solicitação e coordena integrações necessárias. |
| Evento de domínio | `PedidoRecebido` | Registra que a solicitação foi aceita pelo sistema e pode ser tratada pelos próximos participantes. |
| Política | Quando `PedidoRecebido`, adicionar pizzas à fila de preparo | Captura a reação de negócio que transforma o pedido aceito em trabalho para a cozinha. |
| Modelos de leitura posteriores | Fila de preparo e resumo do pedido | Permitem que a cozinha veja o que produzir e que o cliente acompanhe o pedido. |

### Linha principal de eventos

| Ordem | Evento de domínio | Origem ou causa | Consequência principal |
|---|---|---|---|
| 1 | `PedidoRecebido` | Cliente confirma o pedido e as validações iniciais são atendidas. | O pedido passa a existir para a operação. |
| 2 | `PagamentoAutorizado` | Provedor de pagamento confirma a autorização, quando aplicável. | A política de preparo pode prosseguir conforme a regra comercial. |
| 3 | `PizzasEnfileiradasParaPreparo` | Política reage ao pedido aceito. | A cozinha recebe as pizzas que precisa preparar. |
| 4 | `PizzasPreparadas` | Cozinha conclui o preparo. | O pedido fica disponível para retirada ou entrega. |
| 5 | `EntregaAtribuida` | Política seleciona ou solicita um entregador. | A coleta pode ser organizada. |
| 6 | `PedidoSaiuParaEntrega` | Entregador coleta o pedido. | O cliente recebe uma atualização de acompanhamento. |
| 7 | `PedidoEntregue` | Entregador confirma a conclusão. | O pedido é encerrado e o histórico do cliente é atualizado. |

O fluxo pode variar conforme a operação. Por exemplo, uma pizzaria que aceita pagamento na entrega pode enfileirar o preparo antes de registrar `PagamentoAutorizado`. O importante é que a política deixe essa escolha explícita.

### Políticas e modelos de leitura

| Quando ocorre | Política | Ação ou consequência |
|---|---|---|
| `PedidoRecebido` | Confirmar condições de preparo | Enfileirar os itens quando ingredientes, horário e forma de atendimento permitirem. |
| `PagamentoAutorizado` | Liberar pedido pago antecipadamente | Autorizar a cozinha a iniciar o preparo, se essa for a regra definida. |
| `PizzasPreparadas` | Organizar entrega ou retirada | Solicitar entregador, avisar balcão ou notificar o cliente. |
| `PedidoSaiuParaEntrega` | Atualizar acompanhamento | Exibir estimativa e estado atual no resumo do pedido. |
| `PedidoEntregue` | Encerrar atendimento | Registrar a entrega e disponibilizar avaliação, se fizer sentido para o negócio. |

Os modelos de leitura não executam regras. Eles deixam as informações necessárias disponíveis para uma decisão ou acompanhamento. Nesse caso, são úteis o cardápio, o carrinho com total previsto, a fila da cozinha, o painel de entregas e o resumo do pedido do cliente.

### Pontos críticos levantados

| Ponto crítico | Perguntas que precisam ser respondidas | Encaminhamento de modelagem |
|---|---|---|
| Pizza personalizada | Quais ingredientes podem ser adicionados ou removidos? Há limite de combinações? Como preço e tempo de preparo mudam? | Criar regras de composição, preço e disponibilidade antes de aceitar o comando. |
| Cupom de desconto | Quais cupons são válidos? Eles acumulam? Há valor mínimo, item elegível ou período de uso? | Tratar elegibilidade do cupom como uma regra explícita, que pode resultar em `CupomAplicado` ou `CupomRecusado`. |
| Ingrediente indisponível | O pedido pode seguir com substituição? O cliente precisa aprovar a troca? | Registrar a indisponibilidade e criar um caminho de confirmação ou cancelamento. |
| Endereço fora da área de entrega | A operação permite retirada? Há taxa ou prazo diferente? | Validar a área antes de prometer a entrega e oferecer alternativa clara ao cliente. |
| Falha no pagamento | O pedido deve ficar pendente, ser cancelado ou permitir outra forma de pagamento? | Separar o evento `PagamentoRecusado` do pedido recebido e definir a reação adequada. |

### Verificação de completude

O caminho principal está completo quando cada ação relevante leva a um resultado visível ou a uma nova decisão: o cliente consulta o cardápio, confirma o pedido, o sistema registra o fato, a cozinha recebe trabalho, a entrega é organizada e o cliente recebe o pedido. Os pontos críticos não devem ser resolvidos por suposições. Eles ficam registrados para que a equipe e as pessoas do negócio definam as regras antes da implementação.
