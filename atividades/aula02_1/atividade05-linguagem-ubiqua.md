# Atividade 05 - Linguagem ubíqua: o termo "voo"

## Enunciado

Considerar o conceito de **voo** no contexto de uma empresa do setor de transporte aéreo.

1. Definir e caracterizar possíveis usos do termo nas áreas de Controle de Tráfego, Aquisição de Passagens, Faturamento e Manutenção.
2. Indicar os possíveis domínios em que o termo seria aplicado.

## Resposta

O termo **voo** parece único no uso cotidiano, mas representa objetos e regras diferentes conforme o contexto. Forçar todos esses significados em uma única classe ou tabela faria o modelo misturar responsabilidades.

| Área | Significado de "voo" | Informações e regras mais relevantes |
|---|---|---|
| Controle de Tráfego | Operação de uma aeronave em determinado espaço aéreo, do táxi à chegada. | Plano de voo, chamada, posição, altitude, rota autorizada, janela de decolagem e pouso, restrições meteorológicas e estado operacional. |
| Aquisição de Passagens | Produto comercial oferecido ao passageiro em um trecho e data específicos. | Número do voo, origem, destino, horário publicado, classe tarifária, assento, disponibilidade, bagagem e regras de alteração ou cancelamento. |
| Faturamento | Unidade financeira usada para apurar receitas, custos, taxas e obrigações associadas à operação. | Bilhetes emitidos, receita reconhecida, tarifas aeroportuárias, combustível, impostos, estornos e centro de custo. |
| Manutenção | Fonte de horas de voo, ciclos e condições que determinam intervenções técnicas na aeronave. | Aeronave utilizada, horas acumuladas, ciclos de pouso, ocorrências, limites de componentes, inspeções e liberação para retorno ao serviço. |

### Domínios e contextos delimitados

| Contexto delimitado | Modelo predominante | Relação com os demais |
|---|---|---|
| Operações de voo e controle de tráfego | Execução física e segura do voo. | Publica atrasos, desvios, decolagens, pousos e cancelamentos. |
| Reservas e vendas | Oferta comercial do voo e contrato com o passageiro. | Consome alterações operacionais para remarcar ou informar passageiros. |
| Financeiro e faturamento | Receita, custos, taxas, cobrança e conciliação. | Usa dados de bilhetes e fatos operacionais para contabilizar resultados. |
| Manutenção de frota | Confiabilidade e disponibilidade da aeronave. | Consome horas, ciclos e ocorrências; pode bloquear uma aeronave para operações. |

### Conclusão

A linguagem ubíqua não exige que toda a empresa use uma única definição de "voo". Ela exige que cada contexto use uma definição precisa, conhecida por seus especialistas e desenvolvedores. Quando houver integração, a mensagem deve indicar claramente o significado: por exemplo, `VooDecolou` no contexto operacional, `AssentoDeVooReservado` no comercial e `CicloDeVooRegistrado` na manutenção.
