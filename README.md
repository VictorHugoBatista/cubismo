# cubismo

Estudo e formalização da resolução do cubo Time Machine — um puzzle circular de números, com foco nas últimas duas faces.

## Conteúdo

- [time-machine.md](time-machine.md) — método completo para resolver os círculos das últimas duas faces, depois que a parte do 2x2 e as quatro primeiras faces já estão ordenadas.

## O que tem no documento

- **Método em 5 passos**: resolver a primeira face (método dial), montar o padrão de alvo, ordenar as posições 1 dos quartos, terminar as posições 2 e 3 e voltar ao padrão de alvo.
- **Sequências**: notação própria para movimentações (`move-frente-cima`, `gira-90g-hor`, `sobe-1-fe-cd`, etc.) e algoritmos de troca (`troca_metade`, `troca_direta`, `troca_alternada`, `troca_pares_em_x`, `troca_avulsa`).
- **Paridade**: os tipos de paridade que aparecem na resolução — duas peças trocadas, peças n de quartos trocados e dois quartos inteiros trocados.

## Status

Documento em construção: a notação cobre o essencial, mas algumas partes (como o método dial) ainda são descritas de forma intuitiva, e há hipóteses em aberto sobre paridade marcadas no texto.
