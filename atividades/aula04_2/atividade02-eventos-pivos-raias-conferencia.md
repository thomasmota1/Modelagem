# Atividade 02 - Eventos pivô e raias na organização de uma conferência

## Enunciado

No EventStorming de uma conferência, surgiram os seguintes eventos: `EdiçãoPlanejada`, `ChamadaDeTrabalhosPublicada`, `PalestraAceita`, `ProgramaçãoPublicada`, `IngressoVendido`, `ParticipanteCredenciado`, `ConferênciaIniciada`, `ConferênciaEncerrada` e `PrestaçãoDeContasConcluída`.

Também foram identificados fluxos de preparação de conteúdo, venda e atendimento de participantes, captação de patrocínio e operação do evento.

1. Explique o que são eventos pivô e como eles auxiliam a delimitação de contextos.
2. Identifique eventos pivô candidatos no cenário e as fases que eles separam.
3. Organize os fluxos em raias e indique quais podem ser independentes.
4. Proponha formas de integração entre os contextos, sem transformar um evento em uma chamada síncrona obrigatória.

## Resposta

### 1. Eventos pivô

Eventos pivô são fatos de negócio que marcam transições relevantes no ciclo de vida de um processo. Eles não determinam sozinhos a fronteira de um contexto, mas ajudam a identificar momentos em que mudam as regras, os responsáveis, a linguagem ou a consequência de uma decisão.

Em uma conferência, por exemplo, o lançamento da programação muda a relação com o público: a divulgação pode prometer sessões e horários concretos, e a venda passa a depender de uma oferta definida. Antes desse marco, a organização trabalha com propostas, disponibilidade e planejamento; depois, passa a lidar com comunicação, vendas e possíveis alterações de agenda.

### 2. Pivôs e fases do negócio

| Evento pivô candidato | Fase anterior | Fase posterior | Contextos mais envolvidos |
|---|---|---|---|
| `ChamadaDeTrabalhosPublicada` | Planejamento inicial da edição. | Recebimento e avaliação de propostas. | Planejamento, Seleção de Palestras. |
| `PalestraAceita` | Proposta em avaliação. | Preparação da participação e composição da agenda. | Seleção de Palestras, Programação. |
| `ProgramaçãoPublicada` | Grade em construção. | Divulgação da oferta e vendas baseadas em sessões definidas. | Programação, Divulgação e Vendas. |
| `IngressoVendido` | Interesse ou pedido ainda não confirmado. | Participante com direito a credenciamento, sujeito às regras de acesso. | Vendas, Credenciamento, Financeiro. |
| `ConferênciaIniciada` | Preparação e credenciamento. | Operação ao vivo, atendimento e controle de acesso. | Operação, Credenciamento, Programação. |
| `ConferênciaEncerrada` | Execução do evento. | Apuração, pagamentos, reembolsos e publicação de gravações. | Operação, Financeiro, Conteúdo. |

Os intervalos entre os pivôs sugerem fases e responsabilidades, mas não exigem que cada evento gere um contexto próprio. O critério é verificar se há um modelo coerente e uma decisão de negócio que precisa ser protegida naquele limite.

### 3. Raias do EventStorming

| Raia | Atividades e eventos predominantes | Relação com as demais |
|---|---|---|
| Conteúdo e programação | Chamada de trabalhos, avaliação, aceite, montagem da grade e alterações de sessão. | Alimenta a divulgação; pode operar antes de haver vendas. |
| Divulgação, vendas e participantes | Campanhas, preços, cupons, pedidos, pagamentos, emissão de ingressos e credenciamento. | Consome a programação publicada e produz informações necessárias ao acesso. |
| Patrocínio e outras receitas | Prospecção, negociação, contrato de patrocínio e entrega de contrapartidas. | É paralela à venda de ingressos, embora compartilhe a edição e o orçamento. |
| Operação do evento | Locais, fornecedores, equipe, equipamentos, execução e incidentes. | Usa a agenda e a estimativa de público, mas possui decisões próprias. |

Raias revelam fluxos paralelos, repetições ou caminhos alternativos. Elas são uma pista útil: duas raias podem corresponder a modelos independentes quando evoluem com regras, especialistas e tempos diferentes. Porém, uma raia também pode representar apenas uma variação do mesmo processo; a equipe deve validar a hipótese em vez de decidir somente pelo desenho do quadro.

### 4. Integrações orientadas a fatos

Uma integração adequada publica fatos relevantes e deixa cada contexto decidir como reagir a eles. Exemplos:

| Evento publicado | Consumidor possível | Reação local |
|---|---|---|
| `ProgramaçãoPublicada` | Divulgação e Vendas | Atualizar a página pública e liberar a comunicação das sessões. |
| `IngressoVendido` | Credenciamento | Criar ou atualizar a elegibilidade para o check-in. |
| `ConferênciaEncerrada` | Financeiro | Iniciar a consolidação de despesas, receitas e reembolsos. |
| `SessãoCancelada` | Comunicação e Atendimento | Notificar participantes afetados e aplicar a política de compensação. |

O contexto que publica o evento continua sendo responsável por seu próprio modelo. Os consumidores mantêm modelos locais para suas decisões e devem tolerar entrega atrasada, repetida ou temporariamente indisponível. Assim, uma venda confirmada não precisa depender de uma chamada síncrona ao credenciamento para ser considerada concluída.

### Síntese

Eventos pivô evidenciam mudanças de fase; raias tornam visíveis processos paralelos. Juntos, eles ajudam a propor limites de contexto e contratos de integração que preservam a autonomia de cada área da conferência.
