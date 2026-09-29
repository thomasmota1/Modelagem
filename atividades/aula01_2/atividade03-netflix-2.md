# Atividade 03 - Como funciona a Netflix? (2)

## Enunciado

Comparar o modelo criado com os modelos dos colegas, discutir similaridades e diferenças e tentar definir um modelo combinado e melhor. Os slides apresentam exemplos de infográfico, arquitetura de alto nível, arquitetura do sistema, modelo de negócio e ecossistema.

## Modelo feito pelo colega

![modelo funcionamento netflix pelo colega](imagens/atividade03-colega.jpg)

## Comparação dos modelos

| Modelo analisado | O que tende a destacar | O que pode deixar de fora |
|---|---|---|
| Meu modelo inicial | Usuário, aplicação, catálogo, reprodução, distribuição e histórico. | Detalhes de negócio, operação interna e relações com parceiros. |
| Infográfico | Explicação visual e resumida do funcionamento. | Processos técnicos e responsabilidades internas. |
| Arquitetura de alto nível | Grandes blocos e dependências principais. | Detalhes das regras de negócio e da experiência do usuário. |
| Arquitetura do sistema | Componentes técnicos e comunicação entre serviços. | Pode ser difícil para quem não conhece tecnologia. |
| Modelo de negócio | Assinatura, usuários, conteúdo e geração de valor. | Fluxo técnico da reprodução do vídeo. |
| Ecossistema | Relações entre plataforma, usuários, produtores, parceiros e infraestrutura. | Pode não mostrar a sequência detalhada de uma sessão. |

## Similaridades e diferenças com os colegas



| Ponto | Meu modelo | Modelo do colega |
|---|---|---|
| Elementos principais | Usuário, aplicativo, catálogo, reprodução, distribuição, histórico e recomendações. | Usuário, aplicativo, catálogo, conteúdo e reprodução. |
| Tipo de representação | Fluxo simplificado com blocos que mostram os serviços e suas relações. | Sequência linear de etapas, da escolha do título até o início do vídeo. |
| Maior diferença | Separei histórico e recomendação para mostrar como o uso pode influenciar sugestões futuras. | Não separa os serviços internos; trata a Netflix como um único aplicativo que busca e reproduz conteúdos. |
| Elemento em comum | O usuário inicia a interação e escolhe um conteúdo. | O usuário acessa o aplicativo, escolhe um título e recebe o vídeo para assistir. |

## Possível síntese

Os dois modelos têm o mesmo fluxo principal, mas usam níveis de detalhe diferentes. Uma síntese poderia manter a sequência simples de acesso, escolha e reprodução, acrescentando somente três blocos que ajudam a explicar o funcionamento: catálogo, recomendações e distribuição de vídeo. Dessa forma, o modelo continuaria fácil de entender sem esconder completamente como a plataforma personaliza e entrega o conteúdo.

Essa síntese serviria para uma discussão geral. Para implementar o sistema, ainda seriam necessários detalhes sobre assinatura, contratos entre serviços, dados, segurança, desempenho e infraestrutura.
