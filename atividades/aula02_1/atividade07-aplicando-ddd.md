# Atividade 07 - Aplicando DDD

## Enunciado

1. Definir elementos pertinentes ao domínio central de um serviço.
2. Apontar os outros domínios relacionados ao domínio central.
3. Identificar elementos do domínio central ligados aos domínios em seu entorno.
4. Identificar termos comuns a mais de um domínio, mas com significados distintos.
5. Repetir o exercício para outro sistema.

## Resposta

### Parte 1 - Serviço de entregas de refeições

Foi considerado um serviço que conecta clientes, restaurantes e entregadores para realizar pedidos de comida.

#### Domínio central

O domínio central é a **orquestração do pedido e da entrega**. Seus elementos principais são:

- `Pedido`: itens escolhidos, restaurante, endereço, valor e estado;
- `Restaurante`: aceita ou recusa pedidos e informa o tempo de preparo;
- `Entrega`: atribuição do pedido a um entregador e acompanhamento da coleta até a conclusão;
- `Entregador`: disponibilidade e aceite de uma entrega;
- `Estado do pedido`: criado, confirmado, aceito, em preparo, aguardando coleta, em trânsito, entregue ou cancelado;
- regras de prazo, cancelamento e reatribuição de entregador.

Esses elementos ficam no núcleo porque expressam o diferencial do serviço: coordenar, de forma confiável, a preparação e a entrega de um pedido.

#### Domínios relacionados e ligações

| Domínio relacionado | Elementos próprios | Ligação com o domínio central |
|---|---|---|
| Catálogo e cardápio | Produto, preço, disponibilidade e promoção. | Fornece os itens que compõem o pedido. |
| Pagamentos | Cobrança, autorização, estorno e conciliação. | Autoriza o pagamento e recebe eventos de cancelamento ou conclusão. |
| Mapas e localização | Endereço, geocodificação, rota e previsão. | Calcula distância, acompanha deslocamento e estima prazo. |
| Identidade e acesso | Conta, credencial, papel e dados de contato. | Identifica cliente, restaurante e entregador. |
| Notificações e suporte | Mensagem, canal, chamado e política de atendimento. | Informa mudanças de estado e trata exceções relatadas pelos envolvidos. |

#### Termos com sentidos diferentes

| Termo | Contexto do pedido e entrega | Outro contexto |
|---|---|---|
| Pedido | Solicitação de comida com itens e estado operacional. | Em pagamentos, pode ser uma instrução de cobrança; em suporte, uma solicitação de atendimento. |
| Cliente | Pessoa que recebe a comida. | Em faturamento, pode ser o responsável financeiro pela transação. |
| Entrega | Processo logístico de levar o pedido. | Em notificações, pode significar a confirmação de que uma mensagem foi enviada ao destinatário. |
| Status | Estado do pedido no fluxo operacional. | Estado de uma cobrança, de uma conta ou de um chamado de suporte. |

### Parte 2 - Sistema de gestão acadêmica

Para repetir o exercício, foi considerado um sistema de gestão acadêmica universitária.

#### Domínio central

O núcleo é a **vida acadêmica**: curso, componente curricular, turma, oferta, matrícula, pré-requisito, avaliação, frequência, resultado e histórico escolar. Ele concentra as regras que determinam se um estudante pode se matricular, cursar, ser aprovado e progredir no curso.

#### Domínios relacionados

| Domínio relacionado | Papel |
|---|---|
| Financeiro | Mensalidade, bolsas, cobranças e acordos. |
| Pessoas e identidade | Cadastro civil, autenticação, vínculo de docente e estudante. |
| Biblioteca | Empréstimos, acervo, reservas e multas. |
| Comunicação | Avisos de turma, e-mail e notificações institucionais. |
| Infraestrutura e salas | Reserva de sala, laboratório e equipamentos. |

#### Termos que exigem contexto

- **Turma**: na vida acadêmica é uma oferta de componente curricular; em pessoas pode ser um grupo de trabalho.
- **Matrícula**: no domínio acadêmico é o vínculo do estudante com uma turma ou curso; no financeiro pode ser o lançamento que gera uma cobrança.
- **Período**: academicamente é semestre ou etapa letiva; em infraestrutura pode ser um intervalo de reserva de sala.

Separar esses contextos preserva regras acadêmicas no núcleo e permite que financeiro, biblioteca e comunicação evoluam sem alterar a lógica de matrícula e avaliação.
