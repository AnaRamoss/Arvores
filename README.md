🔎 Sistema de Busca de Palavras em C

Sobre o projeto

Este projeto implementa um sistema de busca de palavras em citações de filmes, desenvolvido na linguagem C. O programa realiza a leitura de um arquivo contendo frases, nomes de filmes e anos, identifica palavras relevantes e armazena informações sobre sua frequência e suas ocorrências.

O objetivo é aplicar conceitos de Estruturas de Dados e Algoritmos, utilizando vetores, listas encadeadas, árvores binárias e árvores AVL.

Funcionalidades

Leitura de arquivos com citações de filmes.

Extração de palavras das frases.

Conversão das palavras para letras minúsculas.

Armazenamento de palavras com mais de três letras.

Contagem da frequência de cada palavra.

Armazenamento das citações, filmes e anos associados a cada palavra.

Ordenação alfabética das palavras.

Busca binária em vetor ordenado.

Inserção e busca em árvore binária de busca.

Inserção e busca em árvores AVL.

Estruturas de dados utilizadas

1. Vetor de palavras

Armazena as palavras identificadas nas citações, juntamente com suas frequências e listas de ocorrências.

2. Lista encadeada

Cada palavra possui uma lista encadeada com as informações das citações em que aparece, incluindo a frase, o filme e o ano.

3. Árvore Binária de Busca (ABB)

Organiza as palavras em ordem alfabética, permitindo realizar buscas comparando a palavra procurada com os nós da árvore.

4. Árvore AVL

Implementa árvores balanceadas para duas formas de organização:

Por frequência das palavras, utilizando a ordem alfabética como critério de desempate.

Por ordem alfabética das palavras.

O balanceamento é realizado por meio das rotações simples e duplas: LL, RR, LR e RL.

Algoritmos utilizados

Insertion Sort: ordenação alfabética do vetor de palavras.

Busca Binária: pesquisa recursiva em vetor ordenado.

Busca em ABB: pesquisa iterativa em árvore binária de busca.

Busca em AVL: pesquisa de palavras e frequências.

Rotações AVL: manutenção do balanceamento das árvores.
