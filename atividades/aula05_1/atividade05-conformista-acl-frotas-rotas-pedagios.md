# Atividade 05 - CF e ACL (2)

## Enunciado

1. Considere os contextos:
   - **Gestão de Frotas:** gerencia veículos, motoristas e manutenção.
   - **Planejamento de Rotas:** planeja as rotas de entrega com base na localização dos clientes e na disponibilidade dos veículos.
   - **Cobrança de Pedágios:** sistema legado utilizado para cálculos e informações relativas a pedágios.
2. Como os contextos de Gestão de Frotas e Planejamento de Rotas poderiam se beneficiar do padrão Conformista?
3. Como o contexto de Planejamento de Rotas poderia se proteger do sistema legado de cobrança de pedágios usando uma ACL?
4. Documente o plano em um diagrama, complementado por texto, destacando os pontos-chave da aplicação dos padrões.

## Resposta

### 1. Responsabilidades e direção das dependências

| Contexto | Responsabilidade | Papel na integração proposta |
|---|---|---|
| Gestão de Frotas | Manter veículos, motoristas, capacidade, manutenção e disponibilidade operacional. | **Upstream** de Planejamento de Rotas: define os dados e significados relativos à frota. |
| Planejamento de Rotas | Escolher trajetos e veículos compatíveis com as entregas, considerando localização, capacidade, tempo e custo. | **Downstream** dos outros dois contextos: é CF diante de Frotas e usa ACL diante de Pedágios. |
| Cobrança de Pedágios | Fornecer cálculos e informações de pedágio segundo seu modelo legado. | **Upstream** de Planejamento de Rotas: suas particularidades são tratadas pela ACL do consumidor. |

A proposta considera que o modelo publicado por Frotas é adequado ao planejamento e que sua equipe define a evolução desse contrato. Para Pedágios, considera diferenças de representação e significado que justificam tradução. Como o enunciado não especifica interfaces nem campos, os contratos abaixo são exemplos propostos para o exercício.

### 2. Conformista entre Frotas e Rotas

Planejamento de Rotas pode adotar os identificadores, as categorias e os estados de disponibilidade definidos por Gestão de Frotas. Por exemplo, se Frotas distingue veículo disponível, alocado, em manutenção e indisponível, Rotas usa esses mesmos significados ao selecionar candidatos.

| Informação recebida de Frotas | Uso em Rotas |
|---|---|
| Identificação e categoria do veículo | Relacionar o recurso à rota e verificar sua compatibilidade com a carga. |
| Capacidade de carga | Selecionar veículos que comportem as entregas planejadas. |
| Estado de disponibilidade | Excluir veículos que Frotas considera indisponíveis para a operação. |
| Motorista e disponibilidade associada | Verificar se há recursos para executar a rota. |

Essa conformidade evita criar uma segunda interpretação de disponibilidade ou reproduzir o processo de manutenção em Rotas. Frotas mantém a autoridade sobre seus recursos, enquanto Rotas continua responsável pela otimização dos trajetos e pela organização das entregas. O benefício para Frotas é manter um contrato definido por seu próprio modelo, sem precisar oferecer uma versão especial para cada regra de roteamento.

A integração deve usar a interface publicada por Frotas. CF não exige compartilhar banco de dados nem classes internas. Também não garante informação sempre atual: antes de tratar uma rota como executável, a alocação dos recursos precisa ser confirmada por Frotas. Mudanças de versão devem ser acompanhadas por testes de compatibilidade.

### 3. ACL entre Rotas e o legado de Pedágios

Rotas deve consultar pedágios por uma interface local, por exemplo `EstimarCustoDePedagio`. Uma camada dentro de sua integração traduz a solicitação, chama o legado e devolve uma `EstimativaDePedagio` com os significados esperados pelo planejamento.

Como exemplo hipotético, o legado poderia usar códigos de categoria, valores em centavos e códigos próprios de retorno:

| Representação no legado | Representação em Planejamento de Rotas | Responsabilidade da ACL |
|---|---|---|
| `TP_VEICULO = "P"` | Categoria de veículo pesado usada no cálculo | Mapear a categoria local para o código correspondente, conforme contrato documentado. |
| `VL_TAR_CENT = 1250` | Valor monetário de R$ 12,50 | Converter unidade e representação com precisão, explicitando a moeda. |
| `RET = "00"` | Estimativa obtida | Traduzir o resultado de sucesso para o contrato local. |
| Código de erro ou resposta inválida | Estimativa indisponível | Registrar a falha e evitar que um erro seja interpretado como pedágio gratuito. |

Esses mapeamentos precisam ser confirmados com quem conhece o legado. Em particular, a categoria usada para cobrar pedágio deve corresponder às características reais do veículo; a ACL não deve presumir equivalência apenas porque dois campos têm nomes parecidos.

O resultado local pode conter identificação da rota consultada, valor total, moeda, momento da consulta e situação da estimativa. Os códigos brutos ficam restritos à integração. Se a consulta falhar, a proposta é manter o custo como indisponível e solicitar nova consulta ou revisão, conforme a política de Rotas.

A ACL não decide qual rota é melhor e não recria as regras de cobrança. Ela protege a linguagem do planejamento ao traduzir conceitos e representações. As regras de escolha de rota continuam no contexto de Rotas; o cálculo de pedágio continua sob responsabilidade do legado.

### 4. Diagrama do plano

![Mapa de contextos com Rotas conformista em relação a Frotas e protegido por ACL em relação ao legado de Pedágios](src-gen/frotas-rotas-pedagios_ContextMap.png)

O mapa representa Gestão de Frotas e Cobrança de Pedágios como fornecedores (**U**) e Planejamento de Rotas como consumidor (**D**). Na relação com Frotas, o consumidor usa **CF**; na relação com Pedágios, usa **ACL**. As relações indicam dependência entre modelos, não a sequência temporal de chamadas.

O [modelo CML](modelos/frotas-rotas-pedagios.cml) permite validar as relações e gerar novamente a imagem no Context Mapper. O diagrama complementar mostra onde fica a tradução:

```mermaid
flowchart LR
    F[Gestão de Frotas]
    subgraph R[Planejamento de Rotas]
        P[Planejamento e seleção de trajetos]
        A[ACL de Pedágios: tradução de categorias, valores e respostas]
        P -->|solicita estimativa no modelo local| A
        A -->|retorna estimativa no modelo local| P
    end
    L[Cobrança de Pedágios: legado]

    F -->|CF: Rotas adota o modelo publicado de frota| P
    A -->|consulta no formato legado| L
    L -->|resposta no formato legado| A
```

A ACL aparece dentro de Planejamento de Rotas porque pertence à fronteira do contexto protegido. Ela não constitui um quarto contexto de negócio. CF e ACL coexistem no mesmo mapa porque se aplicam a fornecedores diferentes.

### 5. Plano de implementação e verificação

1. **Definir os contratos.** Registrar os estados e dados publicados por Frotas e as consultas oferecidas pelo legado de Pedágios.
2. **Validar os significados.** Conferir exemplos de disponibilidade, categoria de veículo, unidade monetária, retorno de sucesso e falhas.
3. **Concentrar a tradução.** Implementar o adaptador do legado e os mapeamentos na ACL, sem expor seus códigos ao algoritmo de roteamento.
4. **Verificar as integrações.** Usar testes de contrato com Frotas e testes dos mapeamentos de Pedágios. Incluir categoria desconhecida, resposta inválida e indisponibilidade do legado.
5. **Acompanhar mudanças.** Versionar contratos e revisar a escolha de CF caso o modelo de Frotas deixe de atender ao planejamento.

### Síntese

A solução aceita o modelo de Frotas onde ele já atende ao planejamento e traduz o modelo de Pedágios onde existem diferenças relevantes. Assim, Rotas aproveita as informações dos dois fornecedores e preserva suas próprias regras de trajetos, prazos e custos.

### Referências

- [Context Mapper - Conformist](https://contextmapper.org/docs/conformist/).
- [Context Mapper - Anticorruption Layer](https://contextmapper.org/docs/anticorruption-layer/).
- [Microsoft Learn - Anti-Corruption Layer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer).
