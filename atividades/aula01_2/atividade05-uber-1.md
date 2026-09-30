# Atividade 05 - Como funciona a Uber? (1)

## Enunciado

Repetir o processo de pensar sobre o funcionamento do Uber, explicar seu funcionamento e sintetizar o entendimento em um modelo feito em papel.

## Meu modelo mental inicial

O passageiro informa origem e destino, escolhe uma modalidade e solicita a viagem. A plataforma estima preço e tempo e procura motoristas próximos que estejam disponíveis. Um motorista aceita a solicitação e os dois passam a acompanhar a viagem pelo aplicativo.

Durante a viagem, a plataforma mantém o registro da rota e do estado da corrida. Ao chegar ao destino, o pagamento é processado conforme a modalidade escolhida e a viagem é encerrada. Passageiro e motorista podem avaliar a experiência.

## Modelo inicial

![Diagrama do aplicativo de entrega de comidas](imagens/atividade05-uber.jpg)

## Atores e elementos observados

- Passageiro: solicita, acompanha e avalia a corrida.
- Motorista: aceita, conduz e encerra a corrida.
- Plataforma: calcula estimativa, faz o pareamento, registra a viagem e intermedeia o pagamento.
- Serviço de mapas e localização: fornece posição, rota e estimativas.
- Serviço de pagamento: autoriza a cobrança.
- Corrida: artefato que reúne origem, destino, motorista, passageiro, estado, rota e valor.
