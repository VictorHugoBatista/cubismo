# Últimas duas faces do cubo Time Machine

Formalização da resolução dos círculos das últimas duas faces do cubo Time Machine.

> Para começar, você já deve ter aprendido como resolver a parte do 2 x 2 e ordenar as quatro primeiras faces. É mais intuitivo do que parece!

## Preâmbulo para a formalização

Vamos chamar as posições das peças de cada quarto de 1, 2 e 3, da esquerda para a direita. E cada posição em geral de 1 a 6, olhando de cima para baixo, na esquerda e na direita.

Logo: a **posição 3 do quarto superior esquerdo** é a **posição 1 esquerda**, enquanto a **posição 2 do quarto inferior direito** é a **posição 5 direito**. São dois referenciais diferentes, que serão utilizados dependendo do contexto. Também mencionarei como **posição 1 do A** ou **posição 1 do B**, nos algoritmos que usam apenas dois quartos. Esses quartos serão explicados para cada caso.

## Overview do método

### 1. Resolver a primeira face

#### a. De 1 a 6

A primeira metade é tão intuitiva quanto o método de resolver os outros quatro circulos. Sem muito o que dizer.

#### b. De 7 a 12

Eu utilizo o *método dial* para essa parte.

Na face da frente: considere os números de 1 a 6 na sua esquerda, de baixo para cima. Mova o 7 de cima para a **posição 1 direita frente**  da frente. 

Na face de cima, coloque o 8 na **posição 6 esquerda**. Substitua o 8 pelo 7, na frente (**posição 1 direita** da frente). Com o 7 em cima, o coloque na posição **1 esquerda**. Suba o 8 e puxe o 7 junto. Agora temos o 7 e 8 nas posições **1 direita** e **2 direita**.

Nas próximas iterações, o 7 e 8 vão subir e conectar com o 9, depois 7, 8 e 9 até subir e conectarem com o 10, até as peças do 7 a 11 subirem e conectarem com o 12. É um processo recursivo.

Isso lembra discar num telefone antigo, por isso **método dial**.

Não sei ainda como representar isso totalmente por notação, mas é a parte mais intuitiva do método. Com isso você terá a sua frente ordenada e a parte de cima com as cores certas mas fora da ordem.

### 2. Separar no padrão de alvo

Posicione a frente de forma que será dividida entre o 12 e 1. O objetivo é manter quatro triplos com valores fixos. Suba uma das metades e deixe descer metade do de cima. Gire ambos 90 graus, suba metade e gire a intersecção em 180 graus. Isso fará um padrão de xadrez. O objetivo é mexer apenas nas peças não ordenadas, deixando as já certas de lado.

### 3. Montando a posição 1 dos quartos

Se você separou a face correta em 123, 456, 789, 101112, você precisa primeiro colocar a posição 1 de cada quarto desordenado com uma posição inicial 1, 4, 7 e 10. Isso será feito com as sequências, introduzidas abaixo.

> Hipótese: montar a posição 1 corretamente vai sempre forçar a paridade aparecer nas duas peças trocadas, e não nos quartos trocados (ver mais sobre os tipos de paridade a seguir).

### 4. Terminando as posições 2 e 3

Com isso, você terá um corredor com as posições 2 e 3. Geralmente a paridade pode aparecer aqui, com duas peças trocadas.

### 5. Voltar o padrão de alvo

Ao terminar, simplesmente volte ao padrão de alvo! Existe uma sequencia que troca dois quartos da frente com uma troca em x em cima, rodar duas vezes anula o efeito. Apenas dois quartos trocados indica outra forma que a paridade aparece. Mas sobre isso abaixo.

## Sequências

### Notação e exemplos

##### Movimentações

`move-frente-cima<lado:e>`: apenas sobe a metade esquerda, sem permutar nada

`move-cima-frente<lado:e>`: movimentação contrária

`gira-180g<pos:c>`: gira n graus em uma posição (cima ou frente)

`gira-90g-hor<pos:c&f>`: gira cima e frente 90 graus horário

`gira-1p-anti-<pos:f>`: gira n peças em uma posição, hor ou anti

##### Trocas

`sobe-1-fe-cd<lado:e>`: manda uma peça para cima, em ordem direta. Sobe, gira 1 e desce

`puxa-1-ce-fd<lado:d>`: puxa a peça de cima. Sobe, gira um e desce

##### Variantes

Tipos de operações: move, gira, sobe e puxa

Posições: frente, cima

Lados: e / d (esquerda e direita)

Giros: ng / np(graus e peças), hor / anti (horário e antihorário)

### Quartos

Sequências que alteram o cubo no nível de quartos, levando as peças de números juntas, não alterando cada uma individualmente.

#### Troca metade para cima

Troca metade das peças entre a frente e a parte de cima (dois quartos e seis peças individuais). Importante para as sequências abaixo.

```
troca_metade()
	move-frente-cima<lado:e> gira-180g<pos:c> move-cima-frente<lado:e>
```

##### Casos de uso

Considerando o padrão de alvo, troca um quarto pela mesma cor.  Troca o quarto em **esquerda 1,2,3 frente** com o em **direita 4,5,6 cima**. **Também produz trocas na outra cor.**

#### Alterna para padrão de alvo

Gera o padrão alvo e troca de volta. Passos 2 e 5 de resolução, listado acima.

```
alterna_padrao_alvo()
	troca_metade() gira-90g-hor<pos:c&f> troca_metade()
```

#### Troca dois quartos na frente e os quatro acima

Usada para ordenar os quartos ao sair do estado de alvo, no fim da resolução. É capaz de encontrar casos de paridade de dois quartos trocados. Como pode ser visto abaixo, ele troca dois pares de quartos acima e um par abaixo.

```
12     34
34     12
-- --> --
56     58
78     76
```

```
duas_frente_quatro_acima()
	move-frente-cima<lado:d> gira-90g-anti<pos:c> move-cima-frente<lado:d> gira-90g-anti<pos:c> move-frente-cima<lado:d> gira-90g-hor<pos:c> move-cima-frente<lado:d> gira-90g-anti<pos:c> move-frente-cima<lado:d> gira-90g-anti<pos:c> move-cima-frente<lado:d>
```

##### Casos de uso

###### Troca de dois pares de quartos

É possível fazer a troca de dois pares, anulando os efeitos sobre a face de cima. Para isso, execute uma vez, faça um giro de 180 graus na frente e execute novamente.

```
troca_dois_pares_quartos()
	duas_frente_quatro_acima() gira-180g<pos:f> duas_frente_quatro_acima()
```

### Peças individuais

Altera o número a nível das peças de números.

#### Troca direta

Ela troca a posição **1 esquerda frente** com a **1 esquerda cima**, e a **6 direita frente** com a **6 direita cima** ou espelhado.

`1EF <-> 1EC / 6DF <-> 6DC | 1DF <-> 1DC / 6EF <-> 6EC`

``` 
troca_direta(ori)
	(ori:a): sobe-1-fe-cd<lado:e> puxa-1-ce-fd<lado:d>
	(ori:b): sobe-1-fd-ce<lado:d> puxa-1-cd-fe<lado:e>
```

![Resultado da troca direta](time-machine-images/resultado-troca-direta.jpeg)

#### Troca alternada

Esse troca as posições **1 esquerda frente** com **1 direita frente**, além disso, troca a **posição 6 direita cima** com a **6 esquerda frente** ou espelhado. É possível esperar apenas um dos efeitos, não se importando inicialmente com o outro ou rodar os casos mais específicos abaixo.

`1EF <-> 1DF / (6DC <-> 6EF | 6EC <-> 6DF)`

```
troca_alternada(ori)
	(ori:a): sobe-1-fe-cd<lado:e> gira-1p-anti-<pos:f> puxa-1-ce-fd<lado:d>
	(ori:b): sobe-1-fd-ce<lado:d> gira-1p-hor<pos:f> puxa-1-cd-fe<lado:e>
```

![Resultado da troca alternada](time-machine-images/resultado-troca-alternada.jpeg)

##### Casos de uso

###### Troca de dois pares em x

Encadeia duas **trocas alternadas** de forma a trocar `6DC <-> 6EF & 6EC <-> 6DF` anulando os efeitos sobre  `1EF <-> 1DF`. **Não tem movimento espelhado, a ordem de a e b não muda.**

```
troca_pares_em_x()
	troca_alternada(a) troca_alternada(b)
```

![Resultado da troca alternada - em x](time-machine-images/resultado-troca-alternada-x.jpeg)

###### Troca de dois pares entre si

Executa a troca alternada sobre dois pares para manter (2 `1EF <-> 1DF` sobre pares diferentes), anulando a troca diagonal (2 `6DC <-> 6EF & 6EC <-> 6DF` sobre os mesmos pares). **Não tem movimento espelhado, mas ambos `troca_alternada` devem ser iguais, sejam a ou b**.

```
troca_pares_entre_si()
	troca_alternada(a|b) permuta_quarto() troca_alternada(a|b)
```

![Resultado da troca alternada - pares entre si](time-machine-images/resultado-troca-alternada-pares-entre-si.jpeg)

##### Ciclo de três alternado

a: faz um ciclo de três peças horário entre o **esquerda 1 cima**, o **esquerda 6 frente** e o **direita 6 cima**.

b: faz um ciclo de três peças horário (/!\ validar a direção quando eu voltar a ter um time machine inteiro /!\) entre o **direita 1 cima**, o **direita 6 frente** e o **esquerda 6 cima**.

Ambas versões usam **esquerda 1 frente** e o **direita 1 frente** como pivôs.

```
ciclo_tres_alternado()
	a: troca_alternada(a) gira-180g<pos:c> troca_alternada(a)
	b: troca_alternada(b) gira-180g<pos:c> troca_alternada(b)
```

#### Troca avulsa entre estados dentro da paridade

Troca entre os estados de dois quartos trocados entre si e duas peças 3 de quartos diferentes trocadas entre si. Algoritmo reversível.

> Não sei se será útil no futuro, mas pode se tornar parte de outra sequência. Também pode ser utilizado de outras formas, testar.

Exemplo: 

123 456 <-> duas alternadas "Troca de dois pares em x" <-> 216 e 543 <-> duas alternadas "Troca de dois pares entre si" <-> 126 e 453

```
troca_avulsa()
	troca_pares_em_x() troca_pares_entre_si() // quartos trocados -> peças 3 trocadas
	troca_pares_entre_si() troca_pares_em_x() // peças 3 trocadas -> quartos trocados
```

## Paridade

A paridade pode se manifestar de várias formas diferentes. A mais básica são duas peças trocadas entre si, lado a lado. Outra forma são duas peças n de dois quartos trocadas entre si. E provavelmente dois quartos inteiros trocados entre si, com todo o resto resolvido. O limite do conhecimento está aqui.

## Diagrama de estados

/!\ Validar se está correto em um cubo real /!\

```mermaid
graph LR
	subgraph Paridade
		pA[Duas peças 2 e 3 invertidas]
    	pB[Duas peças 3 trocadas entre dois quartos]
    	pC[Duas peças 2 trocadas entre dois quartos]
    	pD[Padrão de alvo com dois quartos invertidos]
    	pE[Cores separadas com dois quartos invertidos]
    end
    pB -->|Alternada em x do 2 e 3 dos dois quartos; Alternada troca os dois pares individualmente | pC
    pD --- pE
    
    subgraph Sem paridade
    	spA[Padrão alvo sem dois quartos invertidos]
    	spB[Cores separadas e quartos ordenados - ESTADO RESOLVIDO]
    end
    spA --- spB
```

