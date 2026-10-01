# Atividade 04 - Domínio central de uma companhia aérea

## Enunciado

1. Considerar o desenvolvimento de um sistema e indicar conceitos que poderiam pertencer ao seu domínio central.
2. Justificar a inclusão desses elementos.
3. Indicar conceitos importantes para o domínio, mas que ficariam fora do domínio central, justificando a decisão.

## Resposta

Para tornar o exercício concreto, foi considerado um sistema de **gestão operacional de uma companhia aérea**. O recorte do domínio central é a capacidade da empresa de planejar e executar voos com segurança e previsibilidade. Venda de passagens, pagamentos e relacionamento com clientes são importantes, mas não definem diretamente esse recorte operacional.

### Conceitos do domínio central

| Conceito | Papel no domínio central | Justificativa |
|---|---|---|
| Voo | Representa uma operação programada, com origem, destino, horário, estado e regras operacionais. | É a unidade de valor em torno da qual a companhia organiza sua operação. |
| Malha aérea | Conjunto de ligações, frequências e horários que a companhia oferece. | Expressa uma decisão estratégica sobre onde e quando operar. |
| Aeronave e disponibilidade | Relaciona aeronaves aptas à escala de voos e registra indisponibilidades operacionais. | A alocação correta de frota impacta diretamente atrasos, capacidade e custo. |
| Tripulação escalada | Liga pilotos e comissários habilitados a um voo, respeitando regras de jornada e certificação. | Sem tripulação válida, o voo não pode ser realizado legalmente. |
| Plano de voo operacional | Consolida rota, aeroportos, janelas de horário, aeronave e condições necessárias para a execução. | Coordena as informações que permitem transformar um voo planejado em voo realizado. |
| Estado operacional do voo | Registra eventos como programado, embarque iniciado, decolado, desviado, atrasado, cancelado e pousado. | Permite acompanhar a operação e disparar decisões coerentes para outros contextos. |

### Elementos fora do domínio central

| Elemento | Contexto relacionado | Por que fica fora do núcleo operacional |
|---|---|---|
| Cadastro de passageiros e emissão de bilhetes | Comercial e reservas | É essencial para vender assentos, mas possui regras próprias de tarifa, disponibilidade comercial e atendimento. |
| Processamento de pagamento, reembolso e fraude | Financeiro | Tem regras contábeis, de adquirentes e de conciliação que não devem contaminar o modelo operacional do voo. |
| Cadastro de aeroportos, mapas e rotas geográficas | Referência geográfica e navegação | Fornece dados para o planejamento, mas é um serviço de apoio que pode ser mantido ou integrado separadamente. |
| Comunicação com clientes | Notificações e CRM | Usa o estado do voo como entrada para avisos, mas tem canais, preferências e políticas próprias. |
| Manutenção detalhada e estoque de peças | Manutenção | Afeta a disponibilidade da aeronave, porém possui processos especializados, ciclos técnicos e regras regulatórias específicas. |

O limite proposto não afirma que esses domínios são menos importantes. Ele evita que um único modelo tente representar toda a companhia aérea. O domínio operacional publica fatos, como `VooCancelado` ou `VooDecolou`, e os demais contextos reagem a eles conforme suas próprias regras.
