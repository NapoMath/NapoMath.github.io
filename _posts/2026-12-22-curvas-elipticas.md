---
layout: post
lang: pt
title: "Curvas elípticas"
---
Uma **curva elíptica** é uma curva dada, no caso mais simples, por uma equação $$y^2=x^3+ax+b$$, e o fato notável é que seus pontos formam um grupo abeliano: dois pontos quaisquer podem ser somados, e a soma cai de novo na curva. Essa estrutura liga a análise complexa, a teoria dos números e a criptografia. Ela aparece na demonstração do último teorema de Fermat, na segurança de boa parte das conexões na internet e em um dos sete problemas do milênio. Este texto apresenta a definição, a lei de grupo, ilustrada, e algumas das aplicações.

Apesar do nome, uma curva elíptica **não é uma elipse**. O nome vem das *integrais elípticas*, que surgem no cálculo do comprimento de arco de uma elipse, e das funções que invertem essas integrais.

## De onde vêm

Em 1718, Fagnano estudou o comprimento de arco da lemniscata e descobriu que arcos podiam ser duplicados por uma construção algébrica. Euler transformou essa observação, a partir de 1750, no *teorema de adição* das integrais elípticas, que é o primeiro sinal da lei de grupo. No início do século XIX, Abel e Jacobi inverteram as integrais e obtiveram as funções elípticas, funções meromorfas duplamente periódicas. Weierstrass organizou a teoria na década de 1860 em torno da função $$\wp$$, que satisfaz a equação diferencial que origina a forma de Weierstrass das curvas.

A face aritmética começa com Poincaré, em 1901, que perguntou como se descrevem os pontos racionais de uma curva de gênero 1. Mordell provou em 1922 que eles formam um grupo finitamente gerado, e Weil estendeu o resultado em 1928 a corpos de números e a variedades abelianas. Hasse limitou em 1933 o número de pontos módulo $$p$$. Depois vieram o teorema de Mazur sobre a torção (1977), a criptografia (1985) e a prova da modularidade, que levou ao último teorema de Fermat (1995).

## Definição

Seja $$K$$ um corpo de característica diferente de $$2$$ e de $$3$$. Uma **curva elíptica** sobre $$K$$ é o conjunto dos pontos $$(x,y)$$ de

$$E\colon\quad y^2=x^3+ax+b,\qquad a,b\in K,$$

junto com um ponto $$O$$ "no infinito", que será o elemento neutro. Exigimos que a curva seja não singular, isto é, que o polinômio $$x^3+ax+b$$ tenha três raízes distintas no fecho algébrico, o que equivale a

$$\Delta=-16\,(4a^3+27b^2)\neq0.$$

Quando $$\Delta=0$$ a curva tem um ponto singular, uma cúspide ou um nó, e a construção abaixo deixa de funcionar do mesmo jeito. Em característica $$2$$ e $$3$$ a equação precisa de mais termos, a forma geral de Weierstrass, mas a ideia é a mesma. Sobre $$\mathbb R$$ há dois aspectos possíveis: uma única componente conexa, ou uma componente limitada, o "oval", junto com uma componente ilimitada.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/elipticas/figA.svg' | relative_url }}" alt="Quatro curvas: duas curvas elípticas e duas curvas singulares" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">As duas primeiras curvas são elípticas, uma com duas componentes e outra com uma. As duas últimas, em vermelho, têm \(\Delta=0\) e um ponto singular na origem.</figcaption></figure>

## A lei de grupo

A ideia vem do teorema de Bézout: uma reta corta uma cúbica em três pontos, contados com multiplicidade. Dados dois pontos $$P$$ e $$Q$$ da curva, a reta que passa por eles (a tangente, se $$P=Q$$) corta a curva em um terceiro ponto $$R$$. Definimos

$$P+Q=-R,$$

onde $$-R$$ é o simétrico de $$R$$ em relação ao eixo $$x$$. Em outras palavras, **três pontos alinhados somam $$O$$**. O ponto $$O$$ é o neutro, e o inverso de $$(x,y)$$ é $$(x,-y)$$.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/elipticas/figB.svg' | relative_url }}" alt="Soma de dois pontos por corda e dobro de um ponto por tangente na curva y²=x³−x+1" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">Na curva \(y^2=x^3-x+1\). (a) Para \(P=(0,1)\) e \(Q=(3,5)\), a reta por \(P\) e \(Q\) corta a curva em \(R=(-\tfrac{11}{9},-\tfrac{17}{27})\), e \(P+Q=(-\tfrac{11}{9},\tfrac{17}{27})\). (b) Para \(P=(1,1)\), a tangente corta a curva em \(R=(-1,-1)\), e \(2P=(-1,1)\).</figcaption></figure>

Em coordenadas, se $$P=(x_1,y_1)$$ e $$Q=(x_2,y_2)$$, então $$P+Q=(x_3,y_3)$$ com

$$x_3=\lambda^2-x_1-x_2,\qquad y_3=\lambda\,(x_1-x_3)-y_1,$$

onde $$\lambda=\dfrac{y_2-y_1}{x_2-x_1}$$ se $$P\neq Q$$ e $$\lambda=\dfrac{3x_1^2+a}{2y_1}$$ se $$P=Q$$. Se $$x_1=x_2$$ e $$y_1=-y_2$$, a reta é vertical e a soma é $$O$$. Essas fórmulas só usam as quatro operações, de modo que a soma é definida sobre qualquer corpo, e é isso que a torna útil na criptografia.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/elipticas/figC.svg' | relative_url }}" alt="Inverso de um ponto e pontos de ordem 2 na curva y²=x³−x" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">Na curva \(y^2=x^3-x\). A reta vertical por \(P\) e \(-P\) passa por \(O\), e os três pontos de ordem 2 são os zeros de \(y\).</figcaption></figure>

**Um exemplo.** Na curva $$y^2=x^3-x+1$$, o ponto $$P=(1,1)$$ fornece, pelas fórmulas acima,

$$2P=(-1,1),\quad 3P=(0,-1),\quad 4P=(3,-5),\quad 5P=(5,11),\quad 6P=\left(\tfrac14,\tfrac78\right).$$

Os pontos que aparecem são cada vez mais complicados, e isso não é acidental. O teorema de Nagell–Lutz garante que um ponto de torção de $$y^2=x^3+ax+b$$, com $$a,b$$ inteiros, tem coordenadas inteiras. Como $$6P$$ tem abscissa $$\tfrac14$$, o ponto $$P$$ não é de torção: tem ordem infinita, e a curva possui infinitos pontos racionais.

**Por que a soma é associativa?** Todos os axiomas de grupo são imediatos, exceto a associatividade, que não é evidente na figura. A explicação conceitual usa divisores. A aplicação $$P\mapsto[(P)-(O)]$$ é uma bijeção entre a curva e o grupo das classes de divisores de grau $$0$$, e, por Riemann–Roch, três pontos $$P,Q,R$$ estão alinhados exatamente quando $$(P)+(Q)+(R)-3(O)$$ é o divisor de uma função, a saber, da reta. A lei de grupo é então a soma de classes de divisores, que é associativa por construção. Uma alternativa é a prova direta por fórmulas, ou o teorema de Cayley–Bacharach sobre cúbicas.

## A visão complexa

Sobre $$\mathbb C$$, o grupo ganha uma descrição bem mais simples. Seja $$\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2$$ um reticulado de $$\mathbb C$$ e

$$\wp(z)=\frac1{z^2}+\sum_{\omega\in\Lambda\setminus\{0\}}\left(\frac1{(z-\omega)^2}-\frac1{\omega^2}\right)$$

a função de Weierstrass. Ela é meromorfa, $$\Lambda$$-periódica e satisfaz

$$\wp'(z)^2=4\wp(z)^3-g_2\,\wp(z)-g_3,$$

com $$g_2=60\sum\omega^{-4}$$ e $$g_3=140\sum\omega^{-6}$$. Portanto $$z\mapsto(\wp(z),\wp'(z))$$ aplica $$\mathbb C/\Lambda$$ na curva $$y^2=4x^3-g_2x-g_3$$, e essa aplicação é um isomorfismo de superfícies de Riemann **e de grupos**: a soma de pontos da curva corresponde exatamente à soma de números complexos, módulo $$\Lambda$$. Toda curva elíptica complexa é um toro, e todo toro complexo é uma curva elíptica.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/elipticas/figD.svg' | relative_url }}" alt="O toro complexo C/Λ, a soma de dois pontos e os pontos de ordem 2" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">O paralelogramo fundamental de \(\Lambda\). A soma \(z_1+z_2\) pode sair do paralelogramo e é então trazida de volta por uma translação de \(\Lambda\). Em vermelho, os três pontos de ordem 2.</figcaption></figure>

Daqui saem vários fatos de uma vez. Os pontos de ordem $$n$$ são $$\tfrac1n\Lambda/\Lambda$$, de modo que $$E[n]\cong(\mathbb Z/n)^2$$ e há $$n^2$$ deles, o que explica os três pontos de ordem 2 da figura anterior. Duas curvas complexas são isomorfas exatamente quando seus reticulados são homotéticos, o que é medido pelo invariante

$$j(E)=1728\,\frac{4a^3}{4a^3+27b^2},$$

e o espaço de todos os módulos é $$\mathbb H/\mathrm{SL}_2(\mathbb Z)$$, o domínio fundamental modular que aparece no [artigo sobre superfícies de Riemann]({{ '/blog/2026/12/22/superficies-de-riemann/' | relative_url }}). As curvas elípticas são, nessa linguagem, as superfícies de Riemann compactas de gênero 1 com um ponto marcado.

## Pontos racionais

Se $$a,b\in\mathbb Q$$, os pontos racionais $$E(\mathbb Q)$$ formam um subgrupo. A situação depende do gênero da curva: uma cônica (gênero 0) não tem pontos racionais ou tem todos, em uma parametrização; uma curva de gênero $$\ge2$$ tem apenas finitos pontos racionais, pelo teorema de Faltings (1983); e uma curva elíptica, de gênero 1, fica no meio, com a estrutura descrita pelo teorema de Mordell–Weil:

$$E(\mathbb Q)\;\cong\;\mathbb Z^{r}\oplus E(\mathbb Q)_{\mathrm{tors}}.$$

O **posto** $$r$$ conta quantos pontos independentes de ordem infinita existem. A parte de torção é bem controlada: pelo teorema de Mazur, $$E(\mathbb Q)_{\mathrm{tors}}$$ é um dos quinze grupos $$\mathbb Z/n$$, com $$1\le n\le10$$ ou $$n=12$$, ou $$\mathbb Z/2\times\mathbb Z/2m$$, com $$1\le m\le4$$. Já o posto é misterioso. Não se conhece um algoritmo que sempre o calcule, apenas métodos de descida que funcionam nos casos concretos, e não se sabe se ele é limitado quando $$E$$ varia. A curva $$y^2=x^3-x$$ tem torção $$\mathbb Z/2\times\mathbb Z/2$$ e posto $$0$$, enquanto $$y^2=x^3-x+1$$ tem posto pelo menos $$1$$, pelo ponto $$(1,1)$$ do exemplo acima.

### Por que o grupo é finitamente gerado

O enunciado de Mordell–Weil é surpreendente, porque $$E(\mathbb Q)$$ é um subgrupo de um conjunto enorme, e a prova usa uma estratégia de **descida infinita**, no espírito de Fermat, com dois ingredientes.

*O primeiro é a finitude de $$E(\mathbb Q)/2E(\mathbb Q)$$*, o chamado teorema de Mordell–Weil fraco. Para ver a ideia, suponha que $$E\colon y^2=(x-e_1)(x-e_2)(x-e_3)$$, com $$e_i$$ inteiros. A aplicação

$$P=(x,y)\;\longmapsto\;\bigl(x-e_1,\;x-e_2,\;x-e_3\bigr)\in\bigl(\mathbb Q^\times/\mathbb Q^{\times2}\bigr)^3$$

é um homomorfismo cujo núcleo é exatamente $$2E(\mathbb Q)$$ (nos pontos $$(e_i,0)$$, a $$i$$-ésima coordenada é trocada pelo produto das outras duas diferenças). Como o produto dos três fatores é um quadrado, cada fator é, a menos de quadrados, um inteiro livre de quadrados cujos primos dividem alguma diferença $$e_i-e_j$$. Há só finitas possibilidades, e portanto a imagem é finita. No caso geral, passa-se a uma extensão finita onde os $$e_i$$ existem e depois volta-se a $$\mathbb Q$$.

Na curva $$y^2=x^3-x$$, as raízes são $$-1,0,1$$, e as diferenças só têm o primo $$2$$ como fator. Cada coordenada fica em $$\{\pm1,\pm2\}$$, e a imagem tem no máximo $$16$$ elementos. Como $$\lvert E(\mathbb Q)/2E(\mathbb Q)\rvert=2^{\,r+2}$$ (o $$2$$ vem dos pontos de ordem 2), isso fornece $$r\le2$$. Uma análise local mais fina, como na descida clássica de Fermat para mostrar que $$1$$ não é número congruente, elimina as demais classes e prova que $$r=0$$.

*O segundo ingrediente é a altura.* Se $$x(P)=m/d$$ em forma irredutível, defina $$h(P)=\log\max(\lvert m\rvert,\lvert d\rvert)$$, que mede o "tamanho aritmético" do ponto. Três propriedades bastam: há apenas finitos pontos com $$h(P)\le C$$ para cada $$C$$ (são finitos os pares $$(m,d)$$ limitados, e cada $$x$$ corresponde a no máximo dois pontos); vale $$h(P+Q)+h(P-Q)=2h(P)+2h(Q)+O(1)$$; e vale $$h(2P)=4h(P)+O(1)$$.

Agora a descida. Escolha representantes $$Q_1,\dots,Q_k$$ das classes de $$E(\mathbb Q)/2E(\mathbb Q)$$. Todo ponto $$P$$ se escreve $$P=Q_i+2P_1$$ para algum $$i$$, e as propriedades acima garantem que $$h(P_1)\le\tfrac12h(P)+C$$, com $$C$$ uma constante que só depende dos $$Q_i$$. Repetindo o argumento, $$P=Q_{i_1}+2Q_{i_2}+4Q_{i_3}+\cdots$$ termina quando a altura do resto cai abaixo de $$2C$$. Portanto os $$Q_i$$ e os finitos pontos de altura menor que $$2C$$ geram $$E(\mathbb Q)$$.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/elipticas/figG.svg' | relative_url }}" alt="A altura de nP cresce como uma parábola em n" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">Altura \(h(nP)\) dos múltiplos de \(P=(1,1)\) em \(y^2=x^3-x+1\), para \(n=1,\dots,20\). O crescimento acompanha uma parábola \(c\,n^2\).</figcaption></figure>

A figura mostra a segunda propriedade em ação. A altura dos múltiplos de um ponto de ordem infinita cresce como uma parábola, e por isso os números que aparecem nas coordenadas de $$nP$$ ganham cada vez mais dígitos. Precisamente, o limite

$$\hat h(P)=\lim_{n\to\infty}\frac{h(2^nP)}{4^n}$$

existe, e é a **altura canônica** de Néron–Tate. Ela satisfaz $$\hat h(nP)=n^2\hat h(P)$$, difere de $$h$$ por uma constante limitada, e anula-se exatamente nos pontos de torção. Por isso é uma forma quadrática positiva definida em $$E(\mathbb Q)/\mathrm{tors}\cong\mathbb Z^r$$, e o determinante da forma bilinear associada, o *regulador*, é uma das quantidades que aparecem na fórmula da conjectura de Birch e Swinnerton-Dyer. Sobre um corpo finito nada disso acontece: os múltiplos de $$P$$ ficam num conjunto finito, e por isso a criptografia usa curvas sobre $$\mathbb F_p$$ e não sobre $$\mathbb Q$$.

Há uma limitação importante. A prova mostra que $$E(\mathbb Q)$$ é finitamente generado, mas as constantes $$C$$ e as classes de $$E(\mathbb Q)/2E(\mathbb Q)$$ não são calculadas por um procedimento que se saiba terminar em todos os casos. É por isso que não existe um algoritmo provadamente correto para o posto.

## Curvas sobre corpos finitos

Tudo o que foi dito vale sobre um corpo finito $$\mathbb F_p$$, e aí a curva é um conjunto finito de pontos. A figura mostra $$y^2=x^3+x+1$$ módulo $$23$$.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/elipticas/figE.svg' | relative_url }}" alt="Pontos da curva y²=x³+x+1 sobre F_23" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">Os 27 pontos afins de \(y^2=x^3+x+1\) sobre \(\mathbb F_{23}\) e os múltiplos de \(P=(0,1)\). O grupo tem ordem 28 e é cíclico, gerado por \(P\).</figcaption></figure>

Há $$27$$ pontos com coordenadas em $$\mathbb F_{23}$$, e com o ponto no infinito o grupo tem ordem $$28$$. O **teorema de Hasse** garante que isso nunca foge muito do esperado:

$$\lvert\#E(\mathbb F_p)-(p+1)\rvert\le2\sqrt p.$$

Aqui $$\lvert28-24\rvert=4\le2\sqrt{23}\approx9{,}6$$. O número $$a_p=p+1-\#E(\mathbb F_p)$$ é o "erro", e o conjunto dos $$a_p$$ carrega a informação aritmética da curva. Pelo teorema da modularidade, $$a_p$$ coincide com o $$p$$-ésimo coeficiente de Fourier de uma forma modular de peso 2, e é essa ponte que sustenta o último teorema de Fermat. A contagem de pontos é eficiente: o algoritmo de Schoof (1985) calcula $$\#E(\mathbb F_p)$$ em tempo polinomial em $$\log p$$.

## Aplicações

**Criptografia.** Em 1985, Koblitz e Miller propuseram, de forma independente, usar o grupo $$E(\mathbb F_p)$$ para criptografia. A ideia é que, dado $$G$$ e $$n$$, calcular $$nG$$ é rápido (por duplicações e somas sucessivas), mas, dados $$G$$ e $$nG$$, recuperar $$n$$ parece muito difícil: é o **problema do logaritmo discreto** na curva. Para curvas bem escolhidas, os melhores ataques conhecidos levam tempo da ordem de $$\sqrt{\#E}$$, ao passo que, para o grupo multiplicativo de $$\mathbb F_p$$, existem ataques subexponenciais. Por isso uma chave de 256 bits em uma curva elíptica oferece um nível de segurança comparável ao de uma chave RSA de cerca de 3072 bits, com contas muito mais leves.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/elipticas/figF.svg' | relative_url }}" alt="Troca de chaves de Diffie–Hellman numa curva elíptica" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">Troca de chaves de Diffie–Hellman sobre uma curva elíptica (ECDH).</figcaption></figure>

Na troca de chaves da figura, Alice e Bob escolhem números secretos $$a$$ e $$b$$ e publicam $$A=aG$$ e $$B=bG$$. Como $$aB=abG=bA$$, os dois chegam ao mesmo ponto, e quem só viu $$A$$ e $$B$$ precisaria resolver o logaritmo discreto. É a mesma ideia das assinaturas digitais ECDSA. Curvas como a Curve25519, $$y^2=x^3+486662x^2+x$$ sobre $$\mathbb F_p$$ com $$p=2^{255}-19$$, e a secp256k1 do Bitcoin, $$y^2=x^3+7$$ com $$p=2^{256}-2^{32}-977$$, estão em uso corrente. A ressalva é que o algoritmo de Shor, em um computador quântico suficientemente grande, resolveria o logaritmo discreto em curvas elípticas, e é por isso que se desenvolve a criptografia pós-quântica.

**Fatoração e primalidade.** Em 1985, Lenstra observou que o método $$p-1$$ de Pollard tem um análogo em que o grupo $$(\mathbb Z/p)^\times$$ é trocado por $$E(\mathbb F_p)$$. Como há muitas curvas, pode-se tentar várias até que uma delas tenha ordem sem fatores primos grandes. Esse *método das curvas elípticas* (ECM) é um dos melhores algoritmos para achar fatores primos de tamanho médio. Em sentido inverso, os testes de primalidade ECPP, de Goldwasser–Kilian e de Atkin–Morain, usam curvas elípticas para *certificar* que um número é primo.

**O último teorema de Fermat.** Se existisse uma solução $$a^p+b^p=c^p$$ com $$p\ge5$$ primo, Frey (1984) considerou a curva

$$y^2=x\,(x-a^p)\,(x+b^p),$$

cujo discriminante tem uma forma tão especial que a curva, se existisse, seria estranha demais. Ribet (1986) provou que ela não poderia ser modular, e Wiles (1995), com Taylor, provou a modularidade das curvas semiestáveis, que inclui a de Frey. A contradição fornece o teorema. A modularidade de todas as curvas elípticas sobre $$\mathbb Q$$ foi concluída em 2001 por Breuil, Conrad, Diamond e Taylor.

**Números congruentes.** Um inteiro $$n$$ é *congruente* se é a área de um triângulo retângulo de lados racionais. O número $$6$$ é congruente, pelo triângulo $$3,4,5$$, e $$5$$ também, pelo triângulo de lados $$\tfrac32,\tfrac{20}{3},\tfrac{41}{6}$$. Fermat mostrou que $$1$$ não é. O problema, estudado desde os matemáticos árabes da Idade Média, é equivalente a uma questão sobre curvas elípticas: $$n$$ é congruente se e somente se a curva $$y^2=x^3-n^2x$$ tem posto positivo. Tunnell (1983) deu um critério explícito, em termos da contagem de soluções de certas equações quadráticas: uma das implicações vale sempre, e a recíproca depende da conjectura abaixo.

**A conjectura de Birch e Swinnerton-Dyer.** Associa-se a $$E$$ a função $$L(E,s)$$, um produto de Euler construído com os números $$a_p$$ de todos os primos. A conjectura, um dos problemas do milênio do Instituto Clay, afirma que o posto algébrico $$r$$ de $$E(\mathbb Q)$$ é igual à ordem de anulamento de $$L(E,s)$$ em $$s=1$$. Gross–Zagier e Kolyvagin provaram que isso vale quando essa ordem é $$0$$ ou $$1$$. O caso geral continua aberto, e é um dos exemplos mais claros de como a geometria (os pontos), a análise (a função $$L$$) e a aritmética (os primos) se entrelaçam em uma única curva.

## Referências

- J. H. Silverman, *The Arithmetic of Elliptic Curves*, 2ª ed., Springer GTM 106, 2009.
- J. H. Silverman e J. Tate, *Rational Points on Elliptic Curves*, 2ª ed., Springer, 2015.
- L. C. Washington, *Elliptic Curves: Number Theory and Cryptography*, 2ª ed., CRC Press, 2008.
- N. Koblitz, *Elliptic curve cryptosystems*, Mathematics of Computation 48 (1987), 203–209.
- V. S. Miller, *Use of elliptic curves in cryptography*, CRYPTO '85, Lecture Notes in Computer Science 218 (1986), 417–426.
- H. W. Lenstra Jr., *Factoring integers with elliptic curves*, Annals of Mathematics 126 (1987), 649–673.
- B. Mazur, *Modular curves and the Eisenstein ideal*, Publications Mathématiques de l'IHÉS 47 (1977), 33–186.
- A. Wiles, *Modular elliptic curves and Fermat's Last Theorem*, Annals of Mathematics 141 (1995), 443–551.
