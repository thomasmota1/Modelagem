# Atividade 01 - ContextMapper

## Enunciado

1. Acesse o site do ContextMapper, revise e execute as instruções de instalação do plugin da ferramenta para o Eclipse.
2. Execute testes com os exemplos de modelos, carregando-os no Eclipse e visualizando os mapas de contextos produzidos pela ferramenta. Os exemplos estão em um repositório no GitHub.
3. Nas questões seguintes que pedirem a criação de modelos, utilize o ContextMapper para gerar os diagramas.

## Resposta

### 1. Preparação para uso da ferramenta

O ContextMapper usa a Context Mapper Language (CML), uma DSL para registrar Context Maps e suas relações. O ambiente foi preparado com:

- Eclipse IDE for Java Developers 2026-12, com o Java incluído na distribuição;
- Context Mapper 6.12.0, instalado pelo [update site oficial](https://contextmapper.org/eclipse-update-site/);
- Graphviz 16.1.2 para renderizar os mapas gráficos.

Os modelos desta aula estão no diretório [modelos](modelos). Os dois arquivos foram validados sem erros pelo Context Mapper 6.12.0, e os mapas foram produzidos pelo gerador oficial, usando sua biblioteca Java. As imagens em PNG estão em [src-gen](src-gen).

### 2. Modelos preparados

| Arquivo CML | Relação representada | O que verificar no ContextMapper |
|---|---|---|
| [pedidos-entregas-parceria.cml](modelos/pedidos-entregas-parceria.cml) | `GestaoPedidos` e `GestaoEntregas` em **Parceria (P)**. | Os dois contextos aparecem ligados por uma relação simétrica de parceria. |
| [pedidos-entregas-nucleo-compartilhado.cml](modelos/pedidos-entregas-nucleo-compartilhado.cml) | `GestaoPedidos` e `GestaoEntregas` por **Núcleo Compartilhado (SK)**. | Os dois contextos aparecem ligados por uma relação simétrica de núcleo compartilhado. |

Os dois arquivos representam alternativas complementares para o mesmo cenário: a parceria descreve a coordenação entre as equipes, enquanto o núcleo compartilhado delimita o pequeno conjunto de conceitos que elas mantêm juntas. O mapa CML usa uma relação simétrica por vez para tornar visível qual aspecto está sendo analisado.

### 3. Roteiro de validação e geração

1. Criar ou abrir um projeto no Eclipse com o plugin ContextMapper e copiar a pasta `modelos` para esse projeto.
2. Abrir os arquivos da pasta `modelos` e confirmar que não há erros de sintaxe.
3. No menu de contexto de cada arquivo, acionar o gerador gráfico de Context Map. O Graphviz precisa estar disponível no `PATH` do Eclipse.
4. Conferir se os três contextos estão presentes e se a relação exibida é, respectivamente, `Partnership` (P) ou `Shared Kernel` (SK).
5. Comparar os dois resultados para verificar que Parceria e Núcleo Compartilhado são relações simétricas, mas não significam a mesma coisa.

Mapas gerados:

- [Parceria entre Pedidos e Entregas](src-gen/pedidos-entregas-parceria_ContextMap.png).
- [Núcleo Compartilhado entre Pedidos e Entregas](src-gen/pedidos-entregas-nucleo-compartilhado_ContextMap.png).

### 4. Resultado da exploração

O ContextMapper é útil porque transforma uma decisão de design estratégico em um artefato versionável. No cenário de pedidos e entregas, ele ajuda a discutir três escolhas separadas:

| Decisão | Pergunta que o modelo torna explícita |
|---|---|
| Limites | Quem decide regras de pedido, roteirização e cadastro de cliente? |
| Relação organizacional | As equipes de Pedidos e Entregas precisam planejar e resolver mudanças juntas? |
| Modelo compartilhado | Quais conceitos são estáveis o bastante para serem mantidos por ambas sem compartilhar todo o domínio? |

Os arquivos CML foram usados como fonte dos diagramas e da proposta da Atividade 03. Eles evitam que a representação dependa somente de um desenho manual e permitem alterar a relação ou regenerar a visualização quando a hipótese de design mudar.

### Síntese

O uso do ContextMapper não substitui a conversa com as pessoas do domínio, mas dá precisão a essa conversa. Neste caso, a ferramenta permite representar de forma verificável tanto a coordenação de uma parceria quanto o limite técnico e conceitual de um núcleo compartilhado.
