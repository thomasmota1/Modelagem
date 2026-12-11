# Atividade 03 - Linguagem e pessoas como pistas para contextos delimitados

## Enunciado

Em uma conferência, o termo `palestra` é usado nas seguintes afirmações:

- uma palestra é submetida, aceita ou recusada na chamada de trabalhos;
- uma palestra é agendada em uma trilha, sala e horário;
- uma palestra é atribuída a uma pessoa da equipe para apresentar o palestrante;
- uma palestra é avaliada por participantes;
- uma palestra é gravada e publicada no canal da conferência.

1. Explique por que usar uma única entidade `Palestra` para todas as afirmações pode ser inadequado.
2. Identifique modelos ou contextos candidatos e o significado local do termo em cada um.
3. Mostre como pessoas, competências e linguagem corporal em um workshop podem revelar limites.
4. Proponha um contrato de integração entre dois dos contextos identificados.

## Resposta

### 1. Mesmo nome, significados diferentes

O fato de as áreas usarem o termo `palestra` não significa que compartilham o mesmo modelo. Em Seleção, o centro da decisão é a proposta e seus critérios de aceite. Em Programação, importam duração, trilha, sala, horário e conflitos. Em Conteúdo, a preocupação é a gravação, a edição e a publicação. Forçar essas decisões em uma única entidade costuma produzir campos opcionais, regras contraditórias e uma linguagem que não é precisa para ninguém.

Um acordo mínimo, como título e identificação de uma palestra aceita, pode ser compartilhado. O restante deve permanecer local quando tiver significado e ciclo de vida próprios.

### 2. Modelos candidatos

| Contexto candidato | O que `palestra` significa localmente | Decisões principais |
|---|---|---|
| Seleção de Palestras | Proposta submetida por uma pessoa ou organização, ainda sujeita a avaliação. | Aceitar, recusar, solicitar revisão e escolher palestrantes. |
| Programação | Sessão confirmada, posicionada em uma trilha, sala e horário. | Alocar slots, evitar conflitos e publicar alterações. |
| Operação de Palco | Item da agenda que precisa de apresentador, equipamentos e apoio no momento da execução. | Preparar o palco, atribuir equipe e tratar incidentes. |
| Experiência do Participante | Sessão que pode ser assistida, favoritada e avaliada pelo público. | Coletar feedback e responder a problemas de acesso ou lotação. |
| Conteúdo e Publicação | Material gravado, editado e distribuído após ou durante o evento. | Autorizar uso de imagem, editar, publicar e medir alcance. |

Não é obrigatório que todos esses candidatos se tornem sistemas separados. A separação é mais valiosa quando as decisões, o vocabulário, os especialistas ou a cadência de mudança realmente divergem.

### 3. Pistas observadas durante o workshop

| Observação | Possível pista de limite | Como investigar |
|---|---|---|
| Curadores discutem qualidade e critérios; equipe de agenda discute salas e horários. | Competências e objetivos distintos podem indicar modelos distintos. | Pedir que cada grupo descreva as regras que decide sem depender do outro. |
| Uma pessoa concorda com `palestra aceita`, mas questiona `palestra publicada`. | O termo possui estados ou significados locais diferentes. | Registrar os termos, as discordâncias e exemplos concretos no quadro. |
| Uma equipe acompanha um fluxo de aprovação e outra trabalha em paralelo com a grade. | Há processos independentes ou linhas temporais diferentes. | Usar raias e eventos pivô para verificar onde os processos se conectam. |
| Participantes passam a falar de vídeo, audiência e direitos de imagem. | O modelo de conteúdo tem preocupações que não pertencem à seleção ou agenda. | Identificar quais informações são necessárias somente após a gravação. |

Linguagem corporal, pausas, debates recorrentes e mudanças de vocabulário não são provas definitivas, mas revelam onde a linguagem ubíqua ainda não foi estabelecida. O facilitador deve usar essas reações para fazer perguntas, não para impor um modelo unificado.

### 4. Exemplo de contrato entre Seleção e Programação

Quando a Seleção aceita uma proposta, ela pode publicar um fato como `PalestraAceita` com os dados necessários para a Programação iniciar seu trabalho:

| Campo do contrato | Finalidade |
|---|---|
| `idDaPalestra` | Referenciar a palestra aceita sem expor o modelo interno da seleção. |
| `tituloPublico` | Permitir montar a grade e a comunicação inicial. |
| `palestrantesConfirmados` | Identificar quem poderá ser associado à sessão. |
| `duracaoPretendida` | Restringir a escolha de slots compatíveis. |
| `requisitosDeclarados` | Antecipar necessidades de acessibilidade ou recursos de palco. |

A Programação recebe esse contrato e cria sua própria representação, por exemplo, `SessãoProgramável`. Ela não precisa reutilizar a entidade interna de proposta nem acessar diretamente as regras de avaliação. Se o título ou os palestrantes forem alterados depois, um novo evento de atualização pode comunicar a mudança segundo um contrato explicitamente acordado.

### Síntese

Pessoas próximas podem usar as mesmas palavras para tomar decisões diferentes. Observar linguagem, competências, fluxos paralelos e discordâncias ajuda a revelar contextos delimitados. O objetivo é permitir colaboração por meio de contratos claros, sem apagar a autonomia dos modelos locais.
