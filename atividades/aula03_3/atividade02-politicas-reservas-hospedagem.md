# Atividade 02 - Políticas: reservas de hospedagem

## Enunciado

Considere uma hospedagem que recebe por e-mail solicitações para reservar temporariamente um quarto. A primeira formulação da regra é: “quando recebermos um e-mail de um cliente pedindo a reserva de um quarto, simplesmente fazemos a reserva”.

1. Identificar objeções e informações ausentes nessa formulação.
2. Distinguir eventos, comandos e políticas necessários para tratar a solicitação.
3. Refinar a política de reserva com condições explícitas.
4. Usar perguntas de revisão para encontrar variações, como alta temporada, prazo de bloqueio e elegibilidade do cliente.
5. Indicar como a política deve evoluir quando as regras do negócio mudarem.

## Resposta

### 1. Limites da formulação inicial

A frase inicial é útil para começar a conversa, mas é ampla demais para orientar uma decisão consistente. Ela não informa quem fez a solicitação, quais datas foram escolhidas, se há disponibilidade ou quanto tempo o quarto deve permanecer bloqueado. Também não separa um pedido de reserva de uma reserva realmente criada.

| Questão levantada | Por que importa |
|---|---|
| O solicitante foi identificado e forneceu dados de contato suficientes? | Sem uma forma confiável de retorno, a hospedagem não consegue confirmar, alterar ou cancelar o bloqueio. |
| Há quarto disponível para todas as datas solicitadas? | A disponibilidade deve considerar sobreposição de reservas, bloqueios e manutenção. |
| O que significa “segurar” o quarto? | É necessário definir se o bloqueio é temporário, se exige garantia e quando expira. |
| Existe limite para quantidade de quartos ou duração do bloqueio? | A ausência de limite pode impedir reservas de outros clientes sem gerar receita. |
| A regra é a mesma em alta temporada? | A operação pode precisar de prazo menor, pagamento antecipado ou critérios diferentes em períodos de maior demanda. |
| Como tratar solicitações suspeitas, incompletas ou repetidas? | A política precisa usar critérios verificáveis de elegibilidade, e não uma decisão arbitrária caso a caso. |

### 2. Eventos, comandos e políticas

| Tipo | Exemplos no cenário | Função |
|---|---|---|
| Eventos | `SolicitacaoDeBloqueioRecebida`, `DisponibilidadeConfirmada`, `BloqueioCriado`, `BloqueioExpirado`, `ReservaConfirmada` e `SolicitacaoRecusada`. | Registram fatos ocorridos no processo, sempre no passado. |
| Comandos | `VerificarSolicitacao`, `ConsultarDisponibilidade`, `CriarBloqueioTemporario`, `SolicitarGarantia`, `ConfirmarReserva`, `ExpirarBloqueio` e `RecusarSolicitacao`. | Expressam uma intenção ou ação que o sistema ou uma pessoa deve executar. |
| Políticas | Quando uma solicitação válida é recebida e há disponibilidade, criar um bloqueio temporário; quando o prazo expira sem confirmação, liberar o quarto. | Ligam fatos a reações de negócio, preservando as condições que justificam cada ação. |

### 3. Política refinada

Uma formulação mais adequada é:

> Quando uma solicitação de bloqueio de quarto for recebida, se o solicitante fornecer nome completo e telefone, as datas forem válidas, houver disponibilidade e a política de reservas vigente permitir o bloqueio, criar um bloqueio temporário para o quarto solicitado.

Essa regra ainda não resolve todos os detalhes, mas torna as condições debatíveis. Ela também evita tratar a chegada de um e-mail como prova de que a reserva foi concluída.

| Evento ou condição | Política | Resultado esperado |
|---|---|---|
| `SolicitacaoDeBloqueioRecebida` com dados completos e disponibilidade | Validar a solicitação e criar bloqueio temporário. | `BloqueioCriado` com data de expiração explícita. |
| `SolicitacaoDeBloqueioRecebida` sem dados mínimos ou com datas inválidas | Solicitar complementação ou recusar a solicitação. | `SolicitacaoPendenteDeDados` ou `SolicitacaoRecusada`. |
| Prazo do bloqueio atingido sem garantia ou confirmação | Liberar o quarto. | `BloqueioExpirado`. |
| Garantia aprovada dentro do prazo | Converter o bloqueio em reserva. | `ReservaConfirmada`. |
| Política de alta temporada ativa | Aplicar prazo, garantia ou critérios específicos daquele período. | Bloqueio criado de acordo com a versão vigente da regra. |

### 4. Revisão com perguntas de variação

As perguntas “e se?” e “mas?” ajudam a revelar regras que não aparecem na primeira narrativa.

| Pergunta | Regra ou decisão revelada |
|---|---|
| E se a solicitação chegar em alta temporada? | Pode ser exigida garantia antecipada e o prazo de bloqueio pode ser reduzido. |
| E se o cliente pedir mais de um quarto? | A política deve definir limite, disponibilidade conjunta e necessidade de aprovação. |
| E se outra pessoa confirmar a última vaga antes da conclusão? | O sistema deve controlar concorrência e informar que a disponibilidade foi perdida. |
| E se o cliente cancelar? | É preciso registrar cancelamento, liberar o quarto e aplicar regras de reembolso ou multa quando houver garantia. |
| E se o atendimento for feito por uma pessoa? | A pessoa pode decidir exceções, mas a exceção deve ficar registrada como uma decisão de negócio, não escondida no processo. |

### 5. Evolução da política

Políticas podem ser administradas por pessoas e devem mudar quando o negócio muda. Por isso, prazo de bloqueio, critérios de garantia, períodos de alta demanda e limites de quartos devem ser configuráveis ou versionados. A equipe deve registrar qual política estava em vigor quando uma solicitação foi avaliada, para explicar por que um bloqueio foi criado, recusado ou expirou.

### Síntese

O objetivo da modelagem não é transformar uma frase curta em uma regra excessivamente técnica. É revelar condições, exceções e consequências importantes para que a hospedagem trate situações equivalentes de maneira consistente. Eventos registram o que aconteceu; comandos expressam intenções; e políticas deixam explícita a ligação entre uma situação de negócio e a reação esperada.
