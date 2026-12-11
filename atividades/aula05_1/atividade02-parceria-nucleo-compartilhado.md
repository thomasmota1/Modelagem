# Atividade 02 - Parceria e Núcleo Compartilhado (1)

## Enunciado

1. Qual é a principal diferença entre os padrões Parceria e Núcleo Compartilhado?
2. Em que situações seria benéfico usar ambos os padrões?
3. Quais são os benefícios e os riscos de combinar esses dois padrões?
4. Pense em exemplos de projetos conhecidos, indicando contextos que poderiam utilizar cada padrão.

## Resposta

### 1. Diferença principal

Os dois padrões descrevem uma relação simétrica entre contextos delimitados, mas atuam em níveis diferentes.

| Padrão | Foco | O que as partes compartilham | Decisão principal |
|---|---|---|---|
| **Parceria (P)** | Organização e colaboração. | Planejamento, responsabilidades de integração e compromisso com um objetivo comum. | Como as equipes vão coordenar mudanças e resolver problemas que afetam as duas? |
| **Núcleo Compartilhado (SK)** | Modelo e implementação. | Uma parte pequena e explícita do modelo, código ou dados de domínio. | Qual é o mínimo que precisa ter o mesmo significado e ser mantido conjuntamente? |

Em uma parceria, cada contexto pode conservar modelos e implementações completamente separados. Em um núcleo compartilhado, existe uma parte comum - frequentemente uma biblioteca ou módulo versionado - que ambos modificam e da qual ambos dependem. Portanto, uma parceria não exige código compartilhado; já o núcleo compartilhado exige governança conjunta sobre aquilo que é compartilhado.

### 2. Quando os dois são benéficos

Usar os dois padrões é adequado quando há dependência mútua de negócio **e** um conjunto pequeno, estável e realmente comum de conceitos. Um exemplo é Pedido e Entrega: a promessa ao cliente só é confiável se Pedido e Entrega concordarem sobre endereço, janela de entrega, identificação do pedido e restrições de recebimento. Ao mesmo tempo, as equipes precisam planejar mudanças juntas, pois uma alteração nessas regras afeta a confirmação do pedido e a roteirização.

As condições que justificam essa combinação são:

- ambas as equipes precisam ter sucesso para que uma capacidade de negócio funcione;
- os termos compartilhados têm o mesmo significado nos dois contextos;
- o trecho comum é pequeno e tem mudanças relativamente previsíveis;
- há disponibilidade de pessoas das duas equipes para revisar, testar e versionar mudanças em conjunto.

Não é uma escolha adequada quando o compartilhamento inclui entidades grandes, regras que mudam por motivos diferentes ou quando uma equipe não consegue participar das decisões. Nesses casos, uma integração por contrato e modelos locais tende a preservar mais autonomia.

### 3. Benefícios e riscos da combinação

| Aspecto | Benefício | Risco | Medida de controle |
|---|---|---|---|
| Linguagem | Evita interpretações diferentes para identificadores, endereço ou janela de entrega. | A equipe pode declarar como comum algo que tem significados locais distintos. | Revisar exemplos reais e restringir o núcleo a conceitos invariantes. |
| Evolução | A parceria antecipa impactos e reduz retrabalho em integrações. | Uma mudança no núcleo pode bloquear as duas equipes. | Planejamento conjunto, versões compatíveis e migração explícita. |
| Implementação | Reutiliza validações e tipos de valor realmente comuns. | O módulo cresce e passa a carregar regras de um único contexto. | Manter API pequena; recusar preços, roteamento, status interno e regras financeiras no núcleo. |
| Qualidade | Testes comuns protegem regras que não podem divergir. | A aprovação conjunta pode aumentar o tempo de entrega. | Definir responsáveis, SLA de revisão e suíte de testes automatizada. |
| Governança | A responsabilidade deixa de ser implícita. | Sem dono ou processo claro, o núcleo torna-se uma dependência sem manutenção. | Nomear mantenedores de ambos os lados e registrar critérios para aceitar mudanças. |

### 4. Exemplos de aplicação

| Projeto ou domínio | Contextos candidatos | Padrão e justificativa |
|---|---|---|
| Comércio eletrônico | Gestão de Pedidos e Gestão de Entregas. | **Parceria** para cumprir a promessa de entrega; **SK** pequeno para `PedidoId`, endereço de entrega, janela e restrições de recebimento. |
| Plataforma de reservas de hotel | Reservas e Disponibilidade de Quartos. | **Parceria** quando a confirmação de reserva e o bloqueio de quarto dependem de coordenação imediata. Um **SK** pode conter intervalo de hospedagem, identificadores e regra de sobreposição, desde que ambos tenham o mesmo significado. |
| Controle de acesso corporativo | Pessoas/Recursos Humanos e Autorização. | **SK** para a representação mínima de colaborador ativo, identificador, cargo e departamento, se ambos forem co-responsáveis por sua consistência. A parceria é apropriada somente se as equipes planejarem juntas as mudanças que afetam admissão, desligamento e permissões. |
| Plataforma de saúde | Agenda Clínica e Faturamento. | Em geral, evitaria um **SK** amplo: procedimento, preço e regra de cobertura evoluem de maneiras diferentes. Poderia haver uma **Parceria** temporária para uma mudança regulatória, mas contratos explícitos tendem a ser mais seguros no longo prazo. |

### Síntese

Parceria responde a "como vamos trabalhar juntos?"; Núcleo Compartilhado responde a "o que, exatamente, manteremos igual?". A combinação gera valor quando o objetivo é mutuamente dependente e o núcleo é pequeno, estável e governado pelas duas equipes. Ela não deve ser usada para justificar o compartilhamento de todo o modelo.
