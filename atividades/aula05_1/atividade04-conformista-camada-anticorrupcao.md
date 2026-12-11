# Atividade 04 - CF e ACL (1)

## Enunciado

1. Qual é a principal diferença entre os padrões CF e ACL?
2. Em que situações seria benéfico usar cada um desses padrões?
3. Quais são os benefícios e os riscos de usá-los?

## Resposta

### 1. Diferença principal

Os dois padrões tratam de como um contexto consumidor, chamado **downstream**, lida com o modelo de um contexto fornecedor, chamado **upstream**. A diferença está em aceitar esse modelo ou preservar um modelo próprio por meio de tradução.

No padrão **Conformista (CF)**, o consumidor adota os conceitos e as estruturas oferecidos pelo fornecedor para aquela integração. Essa escolha faz sentido quando o modelo externo atende à necessidade e o consumidor tem pouca influência sobre sua evolução.

Na **Camada Anticorrupção (ACL)**, o consumidor mantém uma camada que traduz os conceitos externos para sua própria linguagem. Assim, pode usar um sistema necessário ao negócio sem espalhar seus termos e particularidades pelo modelo interno.

| Aspecto | Conformista (CF) | Camada Anticorrupção (ACL) |
|---|---|---|
| Modelo adotado | Aceita o modelo do fornecedor na relação. | Preserva o modelo do consumidor e traduz a integração. |
| Linguagem | Acompanha os significados definidos pelo fornecedor. | Expõe ao domínio consumidor seus próprios conceitos. |
| Esforço inicial | Menor, pois dispensa uma tradução de domínio própria. | Maior, pois exige definir e manter os mapeamentos. |
| Evolução | Mudanças externas podem exigir adaptações no consumidor. | Muitas mudanças externas podem ser absorvidas na camada de tradução. |

CF e ACL são alternativas para a mesma relação. Um contexto pode, porém, ser conformista em relação a um fornecedor e usar ACL com outro, como no cenário da atividade 05. Essa distinção também aparece nas [regras semânticas do Context Mapper](https://contextmapper.org/docs/language-model/).

### 2. Quando usar cada padrão

| Situação | Escolha e justificativa |
|---|---|
| O fornecedor oferece um modelo estável, adequado ao uso e que não pode ser negociado pelo consumidor. | **CF** evita criar uma tradução sem benefício claro. |
| Uma funcionalidade de apoio precisa consumir dados cujos significados já são aceitos pela equipe. | **CF** permite concentrar o esforço nas decisões próprias do sistema. |
| Um sistema legado usa códigos, estados ou regras com significados diferentes dos usados pelo novo sistema. | **ACL** concentra a interpretação dessas diferenças em uma fronteira explícita. |
| O domínio consumidor possui uma linguagem importante para seu negócio e precisa integrar fornecedores com modelos incompatíveis. | **ACL** reduz a propagação dos modelos externos e facilita preservar os conceitos locais. |

Por exemplo, o Planejamento de Rotas pode adotar as definições de veículo e disponibilidade da Gestão de Frotas. Já uma integração de RH com uma folha de pagamento antiga pode precisar de ACL para traduzir identificadores, rubricas e estados. São possibilidades de aplicação; a decisão depende da diferença real entre os modelos.

### 3. Benefícios, riscos e cuidados

| Padrão | Benefícios | Riscos | Cuidados propostos |
|---|---|---|---|
| **CF** | Integração mais simples, menor esforço de tradução e uso de definições já mantidas pelo fornecedor. | Dependência da linguagem externa; mudanças incompatíveis; adoção de conceitos que deixam de atender ao consumidor. | Conhecer o contrato, acompanhar versões e testar sua compatibilidade. Reavaliar a escolha se as diferenças de significado crescerem. |
| **ACL** | Proteção da linguagem local, concentração das traduções e menor propagação de detalhes do legado. | Mapeamentos incorretos, código adicional, custo de manutenção e possível aumento de latência. | Usar exemplos reais para conferir os significados e testar conversões. Manter na ACL a tradução; as decisões de negócio continuam no domínio consumidor. |

Adotar CF não atualiza os dados automaticamente nem garante consistência entre sistemas. É preciso definir como os dados chegam ao consumidor e como ele percebe mudanças ou indisponibilidade. Da mesma forma, a ACL protege o modelo, mas não elimina a dependência da disponibilidade e da qualidade do fornecedor. Esses limites devem entrar no desenho da integração.

### Síntese

A escolha depende do custo de aceitar o modelo externo em comparação com o custo de traduzi-lo. Usaria CF quando o modelo do fornecedor fosse adequado ao recorte consumido. Usaria ACL quando as diferenças ameaçassem a clareza e a evolução do modelo local.

### Referências

- [Context Mapper - Conformist](https://contextmapper.org/docs/conformist/).
- [Context Mapper - Anticorruption Layer](https://contextmapper.org/docs/anticorruption-layer/).
- [Microsoft Learn - Anti-Corruption Layer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer).
