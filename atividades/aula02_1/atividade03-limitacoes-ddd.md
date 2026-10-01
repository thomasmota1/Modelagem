# Atividade 03 - Limitações e falhas na adoção de DDD

## Enunciado

1. Pesquisar casos em que DDD não foi aplicado com sucesso.
2. Comentar as causas apontadas para a falha.
3. Indicar alternativas para lidar com a situação.

## Resposta

DDD não elimina riscos por si só. Os casos abaixo mostram que o problema pode estar na forma de introduzir o modelo, na continuidade da equipe ou no alinhamento entre análise e implementação.

| Caso | O que não funcionou | Causas principais | Alternativa ou correção |
|---|---|---|---|
| Startup farmacêutica relatada pela Camunda | A solução de arquitetura e *event sourcing* chegou a funcionar em produção, mas o projeto foi abandonado antes de se consolidar. | A equipe perdeu pessoas-chave; os substitutos tinham outra visão de execução e o código deixou de ter continuidade. O problema foi principalmente organizacional, não apenas técnico. | Preservar decisões, testes e vocabulário do domínio; preparar sucessão técnica; manter a evolução em incrementos pequenos; criar rituais com especialistas do negócio para que o modelo não dependa de uma pessoa. |
| Projeto corporativo descrito por Eric Evans | O time tinha ambição de criar um sistema corporativo global baseado em modelo de domínio, mas entregou apenas uma solução modesta e abandonou parte da visão inicial. | Modelagem e implementação foram separadas entre papéis diferentes; o código não refletia a análise; havia níveis desiguais de domínio das técnicas e nenhuma melhoria perceptível após as iterações. | Colocar o modelo no centro das conversas e do código; aproximar especialistas, analistas e desenvolvedores; revisar o modelo a cada iteração; começar por um contexto delimitado menor e demonstrar valor antes de ampliar o escopo. |

### Conclusão

Nos dois casos, a lição não é que DDD seja inadequado para sistemas complexos. O risco está em tratar DDD como uma arquitetura pronta ou como documentação isolada. Ele exige um modelo vivo, vocabulário compartilhado, decisões rastreáveis e colaboração contínua. Para produtos simples, incertos ou com prazo muito curto, uma modelagem mais leve pode ser mais adequada; para produtos complexos, uma adoção incremental por contexto reduz o risco de sobreprojeto.

### Referências consultadas

- [Camunda - Domain Driven Design: Lessons from the Startup World](https://camunda.com/blog/2019/02/domain-driven-design-lessons-from-the-startup-world/)
- [DDD Community - Preface to Domain-Driven Design, por Eric Evans](https://www.dddcommunity.org/uncategorized/preface/)
