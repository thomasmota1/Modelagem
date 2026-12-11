# Atividade 01 - Delimitação de contextos em uma conferência

## Enunciado

Considere a organização de uma conferência de tecnologia. A equipe precisa definir o tema e a identidade do evento, selecionar palestrantes, divulgar a programação, vender ingressos, credenciar participantes, contratar fornecedores e realizar a prestação de contas após o encerramento.

1. Explique por que delimitar contextos é importante nesse cenário.
2. Identifique sintomas que podem surgir quando todo o processo é tratado como um único modelo.
3. Proponha contextos delimitados candidatos, indicando sua responsabilidade e os principais termos usados em cada um.
4. Explique por que esses candidatos não devem ser confundidos automaticamente com serviços, tabelas ou equipes.

## Resposta

### 1. Objetivo da delimitação

Um contexto delimitado define onde um modelo e sua linguagem possuem significado consistente. Na conferência, o mesmo processo não precisa ser entendido do mesmo modo por quem seleciona palestras, vende ingressos ou negocia com fornecedores. Delimitar contextos reduz ambiguidades e permite que cada parte evolua de acordo com suas próprias regras, sem obrigar todo o sistema a adotar um modelo excessivamente amplo.

A delimitação é uma decisão de negócio e de design: ela deve refletir responsabilidades, conhecimento especializado, ritmos de mudança e conversas reais da organização. Não é apenas uma divisão técnica para distribuir classes ou bancos de dados.

### 2. Sintomas de um único modelo

| Sintoma | Exemplo no cenário | Consequência |
|---|---|---|
| Termos com muitos significados | `participante` pode ser inscrito, pessoa credenciada, cliente pagante ou público de uma palestra. | Regras e relatórios passam a discordar sobre o mesmo dado. |
| Regras sem responsabilidade clara | O mesmo módulo decide desconto, aprovação de palestra, acesso ao local e pagamento de fornecedor. | Toda mudança exige entender áreas que não participam daquela decisão. |
| Acoplamento de mudanças | Alterar a política de cancelamento de ingresso modifica a agenda ou a seleção de palestrantes. | O risco e o custo de manutenção crescem. |
| Integrações escondidas | A venda de um ingresso altera diretamente dados de credenciamento e financeiro. | Falhas parciais tornam-se difíceis de detectar e recuperar. |
| Linguagem artificialmente unificada | A equipe tenta impor uma única definição de `Talk` para submissão, agenda, avaliação e gravação. | As diferenças importantes de cada atividade são apagadas. |

### 3. Contextos delimitados candidatos

| Contexto candidato | Responsabilidade | Exemplos de termos locais |
|---|---|---|
| Planejamento do evento | Definir edição, tema, data, local e marcos de preparação. | Edição, tema, orçamento previsto, local, lançamento. |
| Seleção de palestras | Receber propostas, avaliar, aceitar ou recusar palestras e definir palestrantes. | Submissão, parecer, avaliador, palestra aceita, palestrante. |
| Programação | Montar a agenda com trilhas, horários, salas e restrições. | Sessão, trilha, slot, conflito de agenda, grade. |
| Divulgação e vendas | Publicar a oferta, aplicar preços e promoções e vender ingressos. | Lote, cupom, pedido, pagamento aprovado, ingresso emitido. |
| Credenciamento | Confirmar presença e controlar o acesso de participantes no local. | Credencial, check-in, acesso liberado, participante presente. |
| Operação e fornecedores | Contratar e acompanhar serviços como local, alimentação, audiovisual e gravação. | Contrato, fornecedor, ordem de serviço, entrega, custo realizado. |
| Financeiro e encerramento | Consolidar receitas, despesas, reembolsos e a apuração posterior ao evento. | Receita, despesa, reembolso, saldo, prestação de contas. |

Esses limites são hipóteses iniciais. Por exemplo, Divulgação e Vendas podem permanecer juntos enquanto compartilham decisões de preço e campanha; se suas regras, especialistas ou cadências se separarem, podem tornar-se contextos distintos.

### 4. Contexto não é sinônimo de implementação

Um contexto pode ter mais de um serviço, tabela ou interface, e uma equipe pode colaborar em mais de um contexto. A escolha deve começar pelas responsabilidades de negócio e pela linguagem usada para tomar decisões. Só depois é possível discutir se a implementação será um módulo de um monólito, um serviço independente ou um produto adquirido.

Também não é necessário que os limites sejam definitivos. A exploração com EventStorming revela hipóteses; a equipe as valida com especialistas e ajusta os limites quando o entendimento do domínio muda.

### Síntese

Na conferência, dividir o trabalho por contextos torna explícito quem decide cada tipo de regra e em que linguagem essa decisão é feita. A meta não é maximizar o número de módulos, mas preservar modelos compreensíveis e relativamente autônomos, especialmente nas partes que mudam por razões diferentes.
