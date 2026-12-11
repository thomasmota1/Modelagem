# Atividade 03 - Parceria e Núcleo Compartilhado (2)

## Enunciado

Considere os contextos:

1. **Gestão de Pedidos** gerencia pedidos de clientes, incluindo itens, quantidades, preços e status de entrega.
2. **Gestão de Entregas** gerencia a entrega de pedidos, incluindo rotas, veículos e prazos de entrega.
3. **Gestão de Clientes** gerencia informações sobre clientes, como nome, endereço, contato e histórico de compras.

1. Analise como os contextos de Gestão de Pedidos e Gestão de Entregas poderiam se beneficiar de uma Parceria.
2. Identifique um subconjunto comum de modelos, código ou dados que poderia ser compartilhado entre os contextos e indique um plano para implementar um Núcleo Compartilhado.
3. Documente o plano em um diagrama, complementado por texto, destacando os pontos-chave da aplicação dos padrões.

## Resposta

### 1. Limites e responsabilidades

| Contexto | Responsabilidade própria | Não deve ser responsabilidade do contexto |
|---|---|---|
| Gestão de Pedidos | Criar pedido, calcular itens e preços, aprovar pagamento, registrar a opção de entrega e comunicar a promessa ao cliente. | Escolher veículo, montar rota ou controlar a execução em campo. |
| Gestão de Entregas | Planejar rota, alocar veículo ou entregador, estimar prazo, acompanhar tentativa de entrega e registrar ocorrência. | Calcular o total do pedido, controlar pagamento ou alterar itens adquiridos. |
| Gestão de Clientes | Manter identidade, contatos, endereços cadastrados e preferências do cliente. | Ser uma cópia do pedido ou do plano de rota. |

O fato de todos mencionarem cliente, pedido ou endereço não justifica um modelo único. Cada contexto utiliza esses termos para decisões diferentes: em Pedidos, o endereço participa da promessa feita na compra; em Entregas, ele permite planejar e executar uma visita; em Clientes, é um dado cadastral que pode mudar independentemente.

### 2. Parceria entre Pedidos e Entregas

Os contextos se beneficiam de uma **Parceria** quando a promessa de entrega é uma responsabilidade conjunta. Pedidos não deve confirmar um prazo que Entregas não consegue cumprir; Entregas, por sua vez, precisa receber pedidos prontos para despacho com restrições corretas. Assim, as duas equipes precisam concordar sobre capacidade, janelas de entrega, cancelamento, alteração de endereço após a compra e comunicação de exceções.

| Situação | Coordenação proposta |
|---|---|
| Cálculo da promessa | Entregas fornece capacidade e estimativas; Pedidos só confirma uma janela elegível. Ambas as equipes definem os critérios de elegibilidade. |
| Pedido pronto para expedição | Pedidos publica `PedidoLiberadoParaEntrega`; Entregas cria sua representação local da missão de entrega. |
| Replanejamento | Entregas publica `PrazoDeEntregaReplanejado` ou `EntregaEmExcecao`; Pedidos decide como comunicar, compensar ou cancelar conforme a política comercial. |
| Mudança em conceito comum | A alteração só entra no núcleo após revisão de um responsável de cada contexto, testes compatíveis e plano de migração. |
| Incidente operacional | As equipes fazem triagem conjunta quando o incidente afeta uma promessa confirmada ou um contrato do núcleo. |

A parceria não significa acesso direto ao banco de dados do outro contexto. Cada um continua dono do próprio estado e publica fatos para que o outro atualize sua representação local.

### 3. Núcleo Compartilhado proposto

O núcleo deve ser intencionalmente pequeno. A proposta é uma biblioteca versionada chamada `nucleo-entrega`, usada por Gestão de Pedidos e Gestão de Entregas.

| Incluir no núcleo | Motivo |
|---|---|
| `PedidoId` e `ClienteId` | Identificadores estáveis para correlacionar fatos e representações locais. |
| `EnderecoDeEntrega` | Estrutura de destino, normalização e validações básicas necessárias nos dois contextos. Não representa todo o cadastro do cliente. |
| `JanelaDeEntrega` | Início, fim, fuso horário e regra de intervalo válido, usados tanto na promessa quanto no planejamento. |
| `RestricoesDeRecebimento` | Informações como necessidade de portaria, acessibilidade ou instrução de entrega, com semântica acordada. |
| `DimensoesDaRemessa` | Peso, volume e unidades de medida, pois restringem a modalidade e o veículo compatível. |

| Manter fora do núcleo | Contexto dono | Razão |
|---|---|---|
| Itens, preços, descontos, pagamento e status comercial do pedido | Gestão de Pedidos | São regras comerciais que não definem a rota nem precisam ser alteradas por Entregas. |
| Rotas, veículos, motoristas, paradas, telemetria e tentativa de entrega | Gestão de Entregas | São decisões operacionais com ritmo de mudança próprio. |
| Nome, contato, histórico, consentimento e endereços alternativos do cliente | Gestão de Clientes | Dados cadastrais e privacidade não devem ser copiados para uma biblioteca de integração. |

### 4. Diagrama do plano

Os mapas abaixo foram gerados a partir dos arquivos CML pelo Context Mapper. O primeiro destaca a Parceria; o segundo, o Núcleo Compartilhado. Gestão de Clientes aparece sem uma relação nestes mapas, pois o foco é a relação entre Pedidos e Entregas.

![Mapa de contextos com Parceria entre Gestão de Pedidos e Gestão de Entregas](src-gen/pedidos-entregas-parceria_ContextMap.png)

![Mapa de contextos com Núcleo Compartilhado entre Gestão de Pedidos e Gestão de Entregas](src-gen/pedidos-entregas-nucleo-compartilhado_ContextMap.png)

O diagrama complementar detalha o conteúdo do núcleo e as informações fornecidas por Gestão de Clientes:

```mermaid
flowchart LR
    P[Gestão de Pedidos]
    E[Gestão de Entregas]
    C[Gestão de Clientes]
    K[(Núcleo compartilhado\nPedidoId • ClienteId\nEnderecoDeEntrega • JanelaDeEntrega\nRestricoesDeRecebimento • DimensoesDaRemessa)]

    P <-->|Parceria: capacidade, promessa\ne replanejamento| E
    P -->|usa e co-governa| K
    E -->|usa e co-governa| K
    C -. dados cadastrais por contrato .-> P
    C -. dados cadastrais por contrato .-> E
```

O diagrama mostra dois mecanismos distintos. A seta dupla entre Pedidos e Entregas representa a parceria: planejamento e responsabilidade coordenados. O núcleo abaixo representa apenas os tipos de valor e invariantes que ambos devem manter com o mesmo significado; ele não absorve os modelos inteiros de pedido, rota ou cliente.

Os modelos CML correspondentes estão em:

- [modelo de Parceria](modelos/pedidos-entregas-parceria.cml);
- [modelo de Núcleo Compartilhado](modelos/pedidos-entregas-nucleo-compartilhado.cml).

### 5. Plano de implantação e governança

1. **Confirmar a linguagem comum.** Revisar exemplos reais com pessoas de vendas, operação e atendimento para validar os campos e as regras do núcleo.
2. **Extrair somente tipos de valor.** Criar `nucleo-entrega` sem repositórios, tabelas, serviços, estado mutável ou dependência de um dos contextos.
3. **Definir propriedade conjunta.** Indicar um mantenedor de Pedidos e um de Entregas; mudanças exigem aprovação de ambos e uma decisão registrada quando alterarem semântica.
4. **Versionar com compatibilidade.** Publicar versões versionadas, preservar leitores do contrato anterior durante a migração e evitar alteração incompatível silenciosa em endereço ou janela de entrega.
5. **Proteger com testes.** Manter testes de unidade do núcleo e testes de contrato para `PedidoLiberadoParaEntrega`, `PrazoDeEntregaReplanejado` e `EntregaEmExcecao`.
6. **Reavaliar o limite.** Se o núcleo começar a receber preços, rotas, dados pessoais ou regras comerciais, removê-los e voltar a contratos publicados em vez de ampliar a dependência compartilhada.

### Síntese

Pedidos e Entregas podem cooperar sem perder seus limites. A parceria estabelece como as equipes tomam decisões que impactam a promessa de entrega; o núcleo compartilhado preserva apenas os conceitos estáveis necessários para essa cooperação. O resultado reduz interpretações divergentes sem transformar Pedido, Entrega e Cliente em um único modelo.
