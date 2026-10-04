# Atividade 03 - Modelos de leitura: compra de passagens de trem

## Enunciado

Considere uma pessoa que deseja comprar uma passagem de trem pela internet. Ela procura opções que partam de uma estação próxima e cheguem ao destino desejado. Horários de partida e chegada, disponibilidade e preço influenciam a decisão. A escolha também pode depender de alternativas de transporte e do deslocamento entre a estação de desembarque e o destino final.

1. Identificar as decisões que o viajante precisa tomar.
2. Definir os modelos de leitura e as informações necessárias para apoiar essas decisões.
3. Apontar pontos críticos que podem mudar a escolha da viagem.
4. Diferenciar modelos de leitura de comandos e eventos de domínio.
5. Propor uma forma de consulta que responda à necessidade do viajante sem impor uma sequência de telas ou passos de implementação.

## Resposta

### 1. Decisões do viajante

O viajante precisa comparar alternativas que atendam ao objetivo de chegar ao destino com custo, tempo e conveniência aceitáveis.

| Decisão | Informações necessárias |
|---|---|
| Definir origem e destino | Estações próximas, cidade ou local de destino, distância até as estações e opções de acesso. |
| Escolher horário | Partidas, chegadas, duração total, frequência e restrições de data. |
| Comparar itinerários | Conexões, tempo de espera, número de trocas, classe, conforto e confiabilidade. |
| Avaliar viabilidade | Assentos disponíveis, preço final, regras de tarifa, bagagem e condições de alteração ou reembolso. |
| Concluir o deslocamento | Distância e opções entre a estação de chegada e o destino final, como caminhada, transporte público, táxi ou carro. |

### 2. Modelos de leitura propostos

Um modelo de leitura disponibiliza informações para uma decisão. Ele é uma visão organizada para o uso de alguém.

| Modelo de leitura | Informações apresentadas | Decisão apoiada |
|---|---|---|
| `EstaçõesPróximas` | Estação, localização, distância, tempo estimado de acesso, acessibilidade e meios de chegada. | Escolher de onde partir ou em qual estação desembarcar. |
| `OpçõesDeViagem` | Trem, partida, chegada, duração, conexões, classe, preço inicial e disponibilidade resumida. | Comparar itinerários compatíveis com a necessidade do viajante. |
| `DetalhesDoItinerário` | Trechos, plataformas quando disponíveis, tempos de troca, regras da tarifa, bagagem e condições de alteração. | Avaliar se uma opção é viável antes de selecioná-la. |
| `AlternativasDeÚltimoTrecho` | Distância entre estação de chegada e destino final, caminhada, transporte público, táxi, carro e tempo estimado. | Considerar a viagem completa, e não apenas o trajeto ferroviário. |
| `ResumoDaEscolha` | Opção escolhida, preço total, passageiros, assentos, prazo para pagamento e condições de cancelamento. | Confirmar que a escolha corresponde ao que será comprado. |

Uma consulta de alto nível pode ser: “Quero viajar da estação central de Milão para Bolonha em determinada data, chegando até certo horário”. A resposta deve fornecer opções relevantes e seus detalhes, em vez de obrigar o usuário a pedir manualmente uma lista de estações, depois uma lista de horários e depois a disponibilidade como se a ordem técnica fosse uma regra do negócio.

### 3. Pontos críticos do processo

| Ponto crítico | Impacto na decisão | Informação que não pode faltar |
|---|---|---|
| Estação de origem | A estação mais próxima nem sempre é a mais conveniente ou acessível. | Distância, formas de acesso, acessibilidade e tempo até a partida. |
| Alternativas de trajeto | Uma viagem de trem pode concorrer com carro, ônibus ou outro percurso combinado. | Tempo total, custo estimado, conexões e critérios usados na comparação. |
| Último trecho | O trem pode chegar perto, mas não exatamente ao destino final. | Distância, opções locais e tempo entre o desembarque e o destino. |
| Disponibilidade dinâmica | Assentos e tarifas podem mudar enquanto o viajante compara opções. | Momento da consulta, quantidade de lugares, prazo de retenção e preço final. |
| Preferências do passageiro | Conexões, acessibilidade, classe e horário aceitável variam de pessoa para pessoa. | Restrições e preferências declaradas pelo viajante. |

### 4. Modelos de leitura, comandos e eventos

| Elemento | Exemplos | Diferença principal |
|---|---|---|
| Modelo de leitura | `OpçõesDeViagem`, `DetalhesDoItinerário` e `ResumoDaEscolha`. | Organiza dados para consulta e decisão. Não altera, por si só, o estado do negócio. |
| Comando | `SelecionarItinerário`, `ReservarAssento`, `ConfirmarCompra` e `CancelarReserva`. | Expressa uma intenção que deve ser validada pela regra de negócio. |
| Evento de domínio | `ItinerárioSelecionado`, `AssentoReservado`, `CompraConfirmada`, `ReservaExpirada` e `TarifaAtualizada`. | Registra um fato que ocorreu e pode atualizar os modelos de leitura. |

Por exemplo, o modelo `OpçõesDeViagem` pode ser atualizado quando ocorrer `TarifaAtualizada` ou `AssentoReservado`. Porém, o modelo não deve concluir uma reserva apenas porque alguém o consultou; a reserva exige um comando e as validações correspondentes.

### 5. Síntese

O bom modelo de leitura parte das decisões reais do viajante e torna as informações necessárias disponíveis no momento adequado. Ele evita que a experiência seja guiada pela ordem de tabelas, serviços ou telas internas. Ao destacar estação, itinerário, disponibilidade, preço e último trecho, a modelagem torna visíveis os pontos que podem mudar uma compra e orienta um processo mais útil para quem viaja.
