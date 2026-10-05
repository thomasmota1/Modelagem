# Atividade 02 - Identificar e classificar subdomínios: Gigmaster

## Enunciado

Considere a Gigmaster, uma empresa de venda e distribuição de ingressos. Seu aplicativo identifica shows próximos que podem interessar a cada usuário a partir de bibliotecas musicais, contas de streaming e perfis de redes sociais. As informações pessoais são criptografadas e o algoritmo de recomendação trabalha exclusivamente com dados anônimos. O aplicativo também permite registrar shows assistidos no passado, mesmo quando o ingresso não foi comprado pela Gigmaster.

1. Identifique o domínio de negócios da Gigmaster.
2. Identifique e classifique os subdomínios associados, justificando.
3. Indique decisões de design que podem ser consideradas.

## Resposta

### 1. Domínio de negócio

O domínio de negócio da Gigmaster é a descoberta personalizada, venda e distribuição de ingressos para eventos, com ênfase em conectar preferências de entretenimento das pessoas a shows relevantes nas proximidades. A venda de ingressos é necessária para capturar valor, mas a recomendação personalizada é o elemento que pode tornar a experiência diferente de um catálogo comum de eventos.


### 2. Subdomínios e classificação

| Subdomínio | Classificação | Justificativa |
|---|---|---|
| Recomendação de shows | **Principal** | O algoritmo combina sinais de gosto, localização, histórico e disponibilidade de eventos. É a parte que pode tornar as sugestões mais relevantes que as de concorrentes e que exige melhoria contínua. |
| Perfil anônimo de preferências e histórico de shows | **Principal** | O registro de shows assistidos, inclusive fora da plataforma, enriquece o sinal usado na recomendação. Ele deve ser modelado de acordo com o objetivo de recomendação, sem virar uma cópia dos dados de identidade. |
| Catálogo de eventos, disponibilidade, pedido e emissão de ingressos | **Suporte** | É essencial para realizar a venda e distribuição, mas tende a seguir processos conhecidos no mercado. Pode ser um diferencial apenas se a estratégia da empresa tornar esse fluxo excepcionalmente inovador. |
| Consentimento e gestão de dados pessoais | **Suporte** | Há regras próprias de negócio e privacidade para decidir quais dados podem ser coletados, vinculados, usados e apagados. É crítico para a empresa, ainda que não seja o principal motivo pelo qual uma pessoa procura o serviço. |
| Integração com serviços de streaming, redes sociais e fontes de eventos | **Suporte** | Adaptadores, sincronização e tratamento de falhas são específicos do funcionamento da Gigmaster, mas não devem contaminar o modelo de recomendação. |
| Criptografia, autenticação e autorização | **Genérico** | São capacidades amplamente conhecidas, que podem usar bibliotecas e provedores consolidados. A empresa precisa configurá-las corretamente, mas não precisa reinventar seus algoritmos. |
| Pagamento e comunicação transacional | **Genérico** | Cobrança, confirmação por e-mail ou notificação e mecanismos antifraude podem aproveitar provedores especializados, com integração adequada ao fluxo de ingressos. |

### 3. Decisões de design

#### Separar dados identificáveis de dados de recomendação

Um contexto de Identidade e Consentimento deve cuidar de conta, credenciais, permissões e dados pessoais. O contexto de Recomendação deve receber apenas um identificador pseudônimo e os sinais autorizados para análise. Assim, a regra de trabalhar com dados anônimos deixa de ser apenas uma intenção e passa a orientar os limites físicos e lógicos da solução.

#### Desenvolver o núcleo sob medida

O mecanismo de recomendação, suas regras de relevância, experimentos e métricas devem ser desenvolvidos pela equipe que conhece o negócio. O histórico de eventos assistidos pode ser representado como fatos de interesse , por exemplo, `ShowAssistido`, com data, artista ou gênero quando autorizado - em vez de exigir que o contexto de recomendação conheça dados completos de uma compra ou de uma rede social.

#### Integrar sem acoplar o modelo ao fornecedor

Streaming, redes sociais, mapas e pagamentos devem ser acessados por interfaces próprias da Gigmaster. Cada integração traduz os formatos e falhas do fornecedor para termos do contexto local. Isso reduz o impacto de trocar uma API, perder uma permissão ou receber dados incompletos.

#### Tratar privacidade como regra de negócio

As decisões precisam prever consentimento explícito, minimização de dados, auditoria de uso e remoção ou anonimização quando apropriado. Dados de recomendação não devem ser usados para reidentificar pessoas, e a equipe deve validar essa restrição tanto no modelo quanto nos fluxos de integração.

### Síntese

A Gigmaster deve concentrar sua complexidade no que aprende sobre interesses e transforma esses sinais em recomendações úteis. Os mecanismos padronizados de segurança e pagamento podem ser reutilizados, enquanto ticketing, integrações e privacidade precisam de limites claros para apoiar o núcleo sem o tornar excessivamente grande.
