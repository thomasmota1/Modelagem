# Atividade 06 - Reflexão sobre o estudo de caso Scrum

## Enunciado

1. Avaliar se a equipe está caindo em uma armadilha.
2. Verificar se houve desvio dos conceitos originais de Scrum.
3. Avaliar clareza, consistência e funcionalidade da linguagem.
4. Considerar o crescimento de conceitos de suporte para cada conceito nomeado.
5. Avaliar o risco de uma Grande Bola de Lama.
6. Indicar como lidar com a situação.

## Resposta

### 1. A equipe está caindo em uma armadilha?

Sim. O sistema começou como uma aplicação para gestão de projetos Scrum, mas passou a incorporar colaboração, calendários, pagamentos, suporte, organizações, permissões, recursos humanos e disponibilidade de pessoas no mesmo modelo. A armadilha é assumir que todo requisito relacionado a um usuário ou equipe deve pertencer ao domínio Scrum. Isso amplia o escopo sem preservar limites claros.

### 2. Houve desvio dos conceitos de Scrum?

Houve risco de desvio. `Produto`, `Item de Backlog`, `Sprint`, `Tarefa`, `Estimativa`, `Lançamento` e `Retrospectiva` pertencem ao vocabulário de planejamento e execução de trabalho. Já planos de suporte, pagamento de locatários, fóruns e horários de colaboradores têm regras próprias. Eles podem se relacionar com uma equipe Scrum, mas não devem mudar o significado dos conceitos Scrum nem tornar o agregado de produto responsável por cobrança, RH ou colaboração genérica.

### 3. A linguagem está clara, consistente e funcional?

Ainda não. Alguns termos indicam ambiguidade:

| Termo usado | Problema | Termo mais preciso no contexto Scrum |
|---|---|---|
| Locatário | É um termo de software como serviço e não descreve necessariamente uma unidade Scrum. | Organização ou Equipe, conforme a responsabilidade. |
| Usuário | Pode ser proprietário do produto, membro da equipe, administrador ou cliente de suporte. | Proprietário do Produto, Membro da Equipe, Administrador ou Solicitante. |
| Permissão | Mistura autorização técnica e pertencimento à equipe. | Papel, associação de membro ou política de acesso. |
| Discussão | Pode significar uma conversa ligada a um item de backlog ou uma ferramenta de fórum genérica. | Discussão de Item de Backlog, Fórum ou Post, conforme o contexto. |

A linguagem só será funcional quando cada termo tiver um significado delimitado, usado tanto nas conversas quanto no código e nas interfaces.

### 4. Crescimento de conceitos de suporte

Cada novo conceito tende a atrair outros. Ao introduzir calendário, surgem eventos, lembretes, participantes e regras de recorrência. Ao introduzir suporte, aparecem planos, chamados, níveis de serviço e cobrança. Isso é normal, mas é sinal de que existem subdomínios com ciclos de mudança próprios. Colocá-los todos no mesmo modelo aumenta acoplamento e torna qualquer alteração mais arriscada.

### 5. Há risco de uma Grande Bola de Lama?

Sim. O risco aparece quando entidades centrais passam a referenciar diretamente muitos conceitos de áreas distintas, quando nomes genéricos escondem responsabilidades e quando regras de colaboração, financeiro e RH são implementadas dentro dos mesmos módulos de Scrum. O sistema pode até funcionar no início, mas perde coesão e fica difícil de entender, testar e evoluir.

### 6. Como lidar com a situação

1. Definir o **domínio central Scrum**: produto, backlog, sprint, tarefa, estimativa, planejamento e execução.
2. Criar contextos relacionados: **Colaboração** (fóruns, posts e discussões), **Calendário**, **Assinatura e Faturamento**, **Suporte** e **Identidade e Acesso**.
3. Escrever um glossário com a linguagem ubíqua de cada contexto e eliminar nomes genéricos quando houver um termo de negócio melhor.
4. Definir contratos de integração por eventos ou APIs. Por exemplo, o domínio Scrum pode publicar `SprintIniciado`; o calendário decide como criar um evento, sem que o agregado de Sprint conheça os detalhes de agenda.
5. Priorizar o que entrega valor agora e deixar conceitos como RH detalhado ou funcionalidades avançadas de calendário fora do escopo inicial quando não forem essenciais.

Assim, o produto continua integrado para o usuário, mas os modelos internos permanecem pequenos, coesos e evolutivos.
