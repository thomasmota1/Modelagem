# Atividade 01 - EventStorming: Cinderela

## Enunciado

Modelar em conjunto uma história conhecida, como Cinderela, para praticar a notação e a colaboração no EventStorming.

## Resposta

### Objetivo da sessão

O objetivo é construir uma visão compartilhada da história sem começar por classes, telas ou banco de dados. O foco são os fatos relevantes que ocorrem no domínio, organizados em ordem temporal.

### Participantes e papéis

| Papel | Participação na sessão |
|---|---|
| Facilitador | Explica a notação, controla o tempo e evita que uma pessoa monopolize a discussão. |
| Pessoas com conhecimento da história | Propõem eventos, corrigem a cronologia e explicam pontos controversos. |
| Participantes | Escrevem notas, fazem perguntas e ajudam a organizar os eventos. |

### Linha de eventos de domínio

| Ordem | Evento de domínio | Ator ou causa principal |
|---|---|---|
| 1 | Baile anunciado | Família real |
| 2 | Convite recebido | Cinderela e família |
| 3 | Participação no baile proibida | Madrasta |
| 4 | Fada madrinha apareceu | Fada madrinha |
| 5 | Vestido e carruagem criados | Fada madrinha |
| 6 | Cinderela chegou ao baile | Cinderela |
| 7 | Dança com o príncipe iniciada | Cinderela e príncipe |
| 8 | Meia-noite atingida | Relógio / passagem do tempo |
| 9 | Encantamento desfeito | Política associada à meia-noite |
| 10 | Sapatinho perdido | Cinderela |
| 11 | Dona do sapatinho procurada | Príncipe e mensageiros |
| 12 | Sapatinho experimentado | Cinderela |
| 13 | Cinderela reconhecida | Príncipe |
| 14 | Casamento realizado | Cinderela e príncipe |

### Comandos, políticas e sistemas

| Tipo | Exemplos identificados | Relação com os eventos |
|---|---|---|
| Comandos | Anunciar baile, entregar convite, proibir participação, criar carruagem, ir ao baile, procurar dona do sapatinho, experimentar sapatinho. | Um comando expressa uma intenção que pode resultar em um evento. |
| Políticas | Quando a meia-noite é atingida, desfazer encantamento; quando o sapatinho é encontrado, iniciar procura pela dona. | Uma política reage a um evento ou condição e decide a próxima ação. |
| Pessoas e sistemas externos | Cinderela, madrasta, fada madrinha, príncipe, mensageiros, relógio. | Mostram quem inicia ações ou influencia o fluxo fora de um sistema central. |

### Pontos de discussão encontrados

- A proibição da madrasta ocorre antes ou depois do convite? A linha acima considera que a família recebe o convite antes da decisão explícita de impedir Cinderela.
- O relógio não é uma pessoa, mas funciona como um gatilho temporal para a política que desfaz o encantamento.
- A busca pela dona do sapatinho pode ser modelada como uma sequência própria, com vários eventos de tentativa de identificação.

### Aprendizado

O exercício mostra que a colaboração vem antes da precisão técnica. A história pode ser entendida por todos, então ela ajuda a praticar eventos no passado, cronologia, comandos e políticas sem exigir conhecimento prévio de um domínio de negócio. Em um domínio real, o mesmo processo ajuda especialistas e equipe técnica a revelar regras, divergências e oportunidades que não aparecem em uma lista comum de requisitos.
