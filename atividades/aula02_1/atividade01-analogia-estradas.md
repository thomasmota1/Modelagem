# Atividade 01 - Analogia: construção de estradas

## Enunciado

1. Comparar e comentar a construção de estradas feitas sobre caminhos antigos de carroças com estradas planejadas para atender às demandas de uma cidade.
2. Indicar modelos ou projetos que poderiam ser pensados para cada situação.
3. Analisar qual opção tende a produzir o melhor resultado para os interessados e seus impactos.

## Resposta

### 1. Comparação das duas abordagens

| Aspecto | Caminhos antigos de carroças | Estradas planejadas para a cidade |
|---|---|---|
| Ponto de partida | Aproveita trajetos que já existem e foram criados por uso histórico. | Parte de objetivos explícitos, dados e necessidades atuais e futuras. |
| Decisões de traçado | Segue conveniências locais acumuladas ao longo do tempo. | Considera fluxo, segurança, ambiente, custo, acessibilidade e integração urbana. |
| Benefício inicial | É mais rápida e barata de começar, pois reutiliza o que está disponível. | Exige mais estudo e investimento antes da execução. |
| Risco | Pode manter curvas ruins, gargalos, desapropriações inadequadas e impactos ambientais já existentes. | Pode errar previsões, mas torna os critérios e compromissos verificáveis. |
| Evolução | Alterações posteriores costumam ser caras porque dependem de um caminho já consolidado. | Permite reservar capacidade, prever conexões e justificar mudanças de modo mais transparente. |

A primeira abordagem resolve uma necessidade imediata, mas transforma decisões antigas em restrições atuais. A segunda procura entender o problema inteiro antes de fixar a solução. A analogia com software é direta: construir apenas sobre o código legado, sem revisar o domínio, tende a perpetuar acoplamentos e regras mal compreendidas; modelar o domínio antes de evoluir o sistema ajuda a separar o que é essencial do que é acidente histórico.

### 2. Modelos e projetos adequados

| Situação | Modelos ou projetos úteis |
|---|---|
| Aproveitar os caminhos existentes | Mapa *as-is* da malha atual; levantamento de tráfego e acidentes; mapa de restrições físicas; registro de riscos; plano incremental de correção dos pontos críticos; decisões de arquitetura documentadas. |
| Planejar uma nova estrada | Modelo de demanda e fluxo; mapas de origem e destino; estudo ambiental; simulação de capacidade; alternativas de traçado; análise de custo-benefício; projeto executivo e plano de implantação por fases. |

Em software, o equivalente do primeiro caso é mapear o sistema existente, identificar dependências e criar uma estratégia gradual de refatoração. No segundo, são importantes o modelo de domínio, a linguagem ubíqua, os contextos delimitados e a validação com pessoas que conhecem o negócio.

### 3. Melhor resultado e impactos

Para uma solução duradoura, a estrada planejada tende a atender melhor moradores, empresas, poder público e meio ambiente, porque suas escolhas são justificadas por objetivos compartilhados. Ela reduz o risco de simplesmente deslocar congestionamentos ou criar novas barreiras urbanas.

Isso não significa descartar a malha existente. Em uma cidade real, o resultado mais viável costuma combinar os dois caminhos: entender os trajetos já usados, preservar o que ainda faz sentido e corrigir gradualmente os trechos que não atendem às necessidades atuais. Em software, o mesmo raciocínio evita uma reescrita total sem aprendizado: o modelo de domínio orienta a evolução do legado por partes, priorizando os pontos que trazem maior valor ao negócio.
