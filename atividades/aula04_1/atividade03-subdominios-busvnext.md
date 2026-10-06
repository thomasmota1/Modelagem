# Atividade 03 - Identificar e classificar subdomínios: BusVNext

## Enunciado

Considere a BusVNext, uma empresa de transporte público que busca oferecer viagens de ônibus confortáveis como pegar um táxi. A empresa administra frotas em grandes cidades. Pelo aplicativo, o cliente solicita uma viagem; no horário marcado, a rota de um ônibus próximo é ajustada para buscá-lo. O maior desafio é um algoritmo de roteamento, variante do problema do caixeiro-viajante, continuamente ajustado para reduzir esperas e melhorar o serviço. A empresa usa provedores de trânsito e alertas em tempo real e, em alguns períodos, oferece descontos para atrair clientes ou equilibrar a demanda.

1. Identifique o domínio de negócios da BusVNext.
2. Identifique e classifique os subdomínios associados, justificando.
3. Indique decisões de design que podem ser consideradas.

## Resposta

### 1. Domínio de negócio

O domínio de negócio da BusVNext é a mobilidade urbana sob demanda com ônibus, conciliando a eficiência de uma frota coletiva com uma experiência de solicitação e espera próxima à de um serviço individual. O valor está em decidir continuamente como atender várias solicitações com a frota disponível.

### 2. Subdomínios e classificação

| Subdomínio | Classificação | Justificativa |
|---|---|---|
| Roteamento dinâmico e despacho de veículos | **Principal** | Decide qual ônibus atende cada solicitação, como alterar a rota e quais compromissos de horário priorizar. É complexo, muda com dados observados e é apresentado como o principal desafio da empresa. |
| Previsão de chegada(?), capacidade e impacto de novas paradas | **Principal** | Alimenta o roteamento com restrições operacionais e permite avaliar o efeito de aceitar uma nova viagem antes de prometer o atendimento. |
| Regras de qualidade do serviço | **Principal** | Políticas como priorizar partida rápida mesmo com atraso na chegada expressam uma decisão estratégica, não apenas um detalhe técnico. Elas devem evoluir junto do algoritmo. |
| Solicitação, reserva e acompanhamento da viagem | **Suporte** | É a porta de entrada do passageiro e precisa refletir as regras da operação, mas a inovação principal está em como a frota é planejada e despachada. |
| Gestão operacional de frota, motorista e manutenção | **Suporte** | Mantém informações e restrições necessárias para operar os ônibus. É indispensável, porém não é, por si só, a fonte central da diferenciação descrita. |
| Promoções e equilíbrio de demanda | **Suporte** | Possui regras próprias de elegibilidade, período e objetivo de negócio. Pode enviar incentivos ao núcleo de roteamento, mas não deve se misturar às suas regras de otimização. |
| Integração com trânsito, alertas e mapas | **Suporte** | A tradução, a qualidade e a disponibilidade de dados externos são preocupações específicas da solução. As informações recebidas servem ao roteamento, mas não definem seu modelo. |
| Pagamento, autenticação, notificações e geocodificação básica | **Genérico** | São capacidades amplamente disponíveis e que podem usar provedores ou produtos consolidados, preservando interfaces compatíveis com o negócio. |

### 3. Decisões de design

#### Dar autonomia ao contexto de roteamento

O contexto de Roteamento e Despacho deve possuir os conceitos de solicitação elegível, veículo disponível, capacidade, parada, rota planejada, previsão e política de prioridade. Ele precisa ser desenvolvido sob medida e acompanhado por pessoas que entendam tanto a operação quanto a otimização. Suas decisões devem ser mensuráveis, por exemplo, tempo de espera, atraso, taxa de cancelamento, ocupação e distância adicional percorrida.

#### Manter as políticas explícitas e ajustáveis

A escolha entre reduzir tempo de espera, minimizar atrasos, aumentar ocupação ou atender uma região não é uma constante técnica. Ela é uma política de negócio. Representá-la explicitamente permite experimentar e ajustar pesos, limites e regras sem espalhar decisões por vários contextos.

#### Isolar fornecedores de dados externos

O contexto de **Integrações de Mobilidade** deve adaptar tráfego, alertas e mapas para uma representação interna estável. O roteamento deve continuar capaz de operar com dados atrasados, incompletos ou temporariamente indisponíveis, usando previsões ou regras de contingência definidas pela operação.

#### Reutilizar o que é genérico

Autenticação, processamento de pagamento, entrega de notificações e geocodificação podem ser adquiridos ou adotados. A integração deve preservar os termos usados pela BusVNext - por exemplo, uma viagem confirmada ou cancelada - em vez de expor todo o modelo do fornecedor ao restante da aplicação.

#### Definir limites de propriedade

Uma divisão possível é ter equipes responsáveis por Roteamento e Despacho, Operação da Frota, Jornada do Passageiro, Promoções e Integrações. Cada equipe mantém seu modelo e publica contratos claros para os demais. Dessa forma, uma mudança na promoção ou em um provedor de trânsito não obriga a alterar diretamente o algoritmo central.

### Síntese

Na BusVNext, o roteamento em tempo real é o subdomínio que justifica maior investimento e maior tolerância à complexidade. Os demais subdomínios devem apoiar esse núcleo com informações confiáveis e limites explícitos, usando soluções de mercado sempre que não houver vantagem em construir internamente.
