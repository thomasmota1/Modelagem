# Atividade 03 - Representando modelos computacionais

## Enunciado

Considerar um segundo algoritmo de ordenação, neste caso o Bubble Sort, e explicá-lo usando:

1. linguagem natural;
2. diagrama livre;
3. pseudocódigo ou código;
4. diagrama formal, como UML ou DFD.

Depois, comparar as perspectivas quanto à clareza, público-alvo, curva de aprendizado, recursos e contexto de aplicação.

## Resposta - Bubble Sort

### 1. Linguagem natural

O Bubble Sort percorre o vetor comparando elementos vizinhos. Quando o elemento da esquerda é maior que o elemento da direita, os dois são trocados. Ao final de cada passagem, o maior elemento que ainda não estava na posição correta vai para o final da parte não ordenada. O algoritmo repete as passagens, reduzindo a parte do vetor que ainda precisa ser analisada até que todos os elementos estejam ordenados.

### 2. Diagrama livre

![Diagrama livre do Bubble Sort](imagens/ativiadade03-diagrama-livre.jpg)

### 3. Pseudocódigo

```text
bubbleSort(vetor, tamanho):
    para cada i de 0 até tamanho - 2:
        para cada j de 0 até tamanho - 2 - i:
            se vetor[j] > vetor[j + 1] então:
                aux <- vetor[j]
                vetor[j] <- vetor[j + 1]
                vetor[j + 1] <- aux
            fim se
        fim para
    fim para
```

### 4. Diagrama formal - DFD

![DFD do Bubble Sort](imagens/ativiadade03-dfd.jpg)

## Comparação das perspectivas

| Perspectiva | Clareza e facilidade | Público-alvo | Curva de aprendizado | Recursos e contexto |
|---|---|---|---|---|
| Linguagem natural | Fácil de iniciar, mas pode ficar ambígua. | Usuários, alunos e pessoas sem conhecimento técnico. | Baixa para ler e escrever. | Boa para explicar a ideia antes dos detalhes. |
| Diagrama livre | Mostra o fluxo rapidamente, mas depende dos símbolos escolhidos. | Equipe, professor e público misto. | Baixa ou média. | Bom para discussão inicial e para apresentar uma visão geral. |
| Pseudocódigo | É mais preciso e ainda não depende de uma linguagem específica. | Desenvolvedores e estudantes. | Média. | Bom para revisar comparações, trocas e condições de parada. |
| DFD | Organiza visualmente as etapas, condições e repetições do algoritmo. | Equipe técnica, professor e estudantes. | Média, pois é necessário compreender os símbolos usados. | Adequado para representar o fluxo detalhado do Bubble Sort. |

Para uma primeira explicação, a linguagem natural é mais acessível. O diagrama livre facilita a visualização das trocas realizadas no vetor. O pseudocódigo é mais preciso para conferir a lógica do algoritmo, enquanto o DFD organiza formalmente as etapas, condições e repetições.
