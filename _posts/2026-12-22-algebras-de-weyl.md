---
layout: post
lang: pt
title: "As álgebras de Weyl: história, propriedades e aplicações"
---
A álgebra de Weyl é o anel dos operadores diferenciais com coeficientes polinomiais. Ela nasceu na mecânica quântica, como a álgebra gerada pelas relações de comutação de Heisenberg, e hoje está no centro da teoria dos $$\mathcal D$$-módulos, da álgebra não comutativa e de parte da álgebra computacional. Este texto reúne o contexto histórico, as propriedades básicas, com algumas demonstrações, e as principais aplicações.

## Definição

Seja $$k$$ um corpo de característica zero. A **$$n$$-ésima álgebra de Weyl** é a $$k$$-álgebra

$$A_n(k)=k\langle x_1,\dots,x_n,\partial_1,\dots,\partial_n\rangle\big/\big([\partial_i,x_j]=\delta_{ij},\ [x_i,x_j]=0,\ [\partial_i,\partial_j]=0\big),$$

onde $$[u,v]=uv-vu$$. Ela age fielmente sobre $$k[x_1,\dots,x_n]$$, com $$x_i$$ operando por multiplicação e $$\partial_i=\partial/\partial x_i$$ por derivação. Por isso $$A_n(k)$$ coincide com o anel $$\mathcal D(k[x_1,\dots,x_n])$$ dos operadores diferenciais do anel de polinômios. Os monômios $$x^\alpha\partial^\beta$$, com $$\alpha,\beta\in\mathbb N^n$$, formam uma base de $$A_n(k)$$ sobre $$k$$, chamada de base em ordem normal.

## A álgebra de Weyl como anel de polinômios torcido

Seja $$R$$ um anel, $$\sigma\colon R\to R$$ um endomorfismo e $$\delta\colon R\to R$$ uma $$\sigma$$-derivação, isto é, uma aplicação aditiva com $$\delta(rs)=\sigma(r)\delta(s)+\delta(r)s$$. O **anel de polinômios torcido** (ou extensão de Ore, introduzida por Ore em 1933) $$R[\theta;\sigma,\delta]$$ é o anel dos polinômios $$\sum r_i\theta^i$$ com coeficientes à esquerda em $$R$$, em que a multiplicação é determinada pela regra

$$\theta\, r=\sigma(r)\,\theta+\delta(r),\qquad r\in R.$$

Quando $$\sigma=\mathrm{id}$$ escreve-se $$R[\theta;\delta]$$. Com $$\delta=0$$ obtém-se o caso puramente torcido, e com $$\sigma=\mathrm{id}$$ e $$\delta=0$$ o anel de polinômios comum.

A primeira álgebra de Weyl é exatamente $$A_1(k)=k[x][\partial;\delta]$$, onde $$\delta=d/dx$$ é a derivação usual de $$k[x]$$, pois a regra acima é $$\partial\,r=r\,\partial+r'$$, que para $$r=x$$ fornece $$\partial x=x\partial+1$$. No caso geral, $$A_n(k)$$ é uma extensão de Ore iterada,

$$A_n(k)=k[x_1,\dots,x_n][\partial_1;\delta_1][\partial_2;\delta_2]\cdots[\partial_n;\delta_n],$$

em que cada $$\delta_i$$ é a derivação $$\partial/\partial x_i$$ de $$k[x_1,\dots,x_n]$$ prolongada ao anel anterior por $$\delta_i(\partial_j)=0$$ para $$j<i$$.

Esse ponto de vista fornece de uma vez várias propriedades. Se $$R$$ é um domínio e $$\sigma$$ é injetivo, então $$R[\theta;\sigma,\delta]$$ é um domínio, e a base em ordem normal $$x^\alpha\partial^\beta$$ é a base usual dos monômios em $$\theta$$. Se $$R$$ é noetheriano à esquerda e $$\sigma$$ é um automorfismo, o teorema da base de Hilbert vale para $$R[\theta;\sigma,\delta]$$, e a dimensão global satisfaz $$\operatorname{gl.dim}R[\theta;\sigma,\delta]\le\operatorname{gl.dim}R+1$$. Aplicando isso $$n$$ vezes a partir de $$k[x_1,\dots,x_n]$$, vê-se que $$A_n$$ é um domínio noetheriano. A dimensão global é no máximo $$n+n=2n$$ por essa estimativa, e o valor exato $$n$$ exige um argumento adicional, baseado na filtração de Bernstein.

Outras álgebras importantes têm a mesma forma. Com $$\sigma(x)=x+1$$ e $$\delta=0$$, o anel $$k[x][\partial;\sigma]$$ é a álgebra dos operadores de diferenças. Com $$\sigma(x)=qx$$ e $$\delta=0$$ obtém-se o plano quântico, e com $$\sigma=\mathrm{id}$$ e $$\delta(x)=1$$ de novo a álgebra de Weyl. Há uma $$q$$-deformação $$A_1^q$$ da álgebra de Weyl, que combina um $$\sigma$$ e uma $$\delta$$ não triviais. Muitas das técnicas descritas abaixo, como filtrações e bases de Gröbner, valem para essa classe inteira.

## Contexto histórico

**Mecânica quântica.** Em 1925, Heisenberg introduziu a mecânica matricial, e Born e Jordan logo reconheceram que a posição $$q$$ e o momento $$p$$ satisfazem uma relação de comutação do tipo $$pq-qp=-i\hbar$$. A álgebra gerada por $$q$$ e $$p$$ com essa única relação é, a menos de escala, a primeira álgebra de Weyl, com $$x$$ no papel de $$q$$ e $$\partial$$ no de $$ip/\hbar$$.

**Hermann Weyl.** Em 1927, no artigo *Quantenmechanik und Gruppentheorie*, Weyl observou que operadores não limitados dificultam o tratamento rigoroso dessa relação. Ele propôs trabalhar com a versão exponenciada, hoje chamada de relações de Weyl, que descrevem uma representação do grupo de Heisenberg. No mesmo trabalho aparece a *quantização de Weyl*, que associa a cada função polinomial no espaço de fase um operador. Os teoremas de Stone (1930) e von Neumann (1931) mostraram que essas relações têm, a menos de equivalência, uma única representação irredutível, a de Schrödinger. A quantização de Weyl teve depois a sua contrapartida em espaço de fase, o produto de Moyal e Groenewold, ponto de partida da quantização por deformação.

**Álgebra.** O estudo algébrico sistemático da álgebra de Weyl começa com Dixmier, em *Sur les algèbres de Weyl* (1968), que provou a simplicidade, determinou os automorfismos de $$A_1$$ e formulou a conjectura que leva o seu nome. Em 1971, Bernstein introduziu a filtração que hoje leva o seu nome e provou a desigualdade que garante a existência dos módulos holônomos. No Japão, Sato e Kashiwara desenvolviam em paralelo a análise algébrica, e o polinômio de Bernstein–Sato tornou-se um dos primeiros exemplos de uso profundo dos $$\mathcal D$$-módulos. Stafford (1978) estudou a estrutura dos módulos sobre $$A_n$$. Em 1984, Kashiwara e Mebkhout provaram a correspondência de Riemann–Hilbert para sistemas holônomos regulares, e a teoria passou a ser uma ferramenta padrão em geometria algébrica e teoria de representações.

## Propriedades

**Proposição 1.** $$A_n(k)$$ é um domínio noetheriano.

*Demonstração.* Dê a $$A_n$$ a filtração pela ordem do operador, com $$x_i$$ de grau 0 e $$\partial_i$$ de grau 1. Como $$[\partial_i,x_j]=\delta_{ij}$$ tem grau menor que a soma dos graus de $$\partial_i$$ e $$x_j$$, o anel graduado associado é o anel de polinômios $$k[x_1,\dots,x_n,\xi_1,\dots,\xi_n]$$, que é um domínio noetheriano. Essas duas propriedades sobem de um anel graduado associado a um anel filtrado, o que fornece o resultado. ∎

**Proposição 2.** $$A_1(k)$$ é simples. O mesmo vale para $$A_n(k)$$.

*Demonstração, no caso $$n=1$$.* Seja $$I\neq 0$$ um ideal bilateral e $$P=\sum c_{ij}x^i\partial^j\in I$$ não nulo. Como $$[\partial,x^i\partial^j]=ix^{i-1}\partial^j$$, aplicar $$[\partial,\cdot]$$ repetidas vezes baixa o grau em $$x$$ de $$P$$ até que reste um elemento não nulo de $$k[\partial]$$, que ainda pertence a $$I$$. A condição de característica zero entra aqui, pois a constante $$i$$ precisa ser invertível. De modo análogo, $$[x,x^i\partial^j]=-jx^i\partial^{j-1}$$, e aplicar $$[x,\cdot]$$ repetidas vezes leva esse elemento a uma constante não nula. Logo $$1\in I$$. ∎

Em característica $$p>0$$ o resultado falha, pois $$x^p$$ e $$\partial^p$$ são centrais, e $$A_n$$ é então uma álgebra de Azumaya de posto $$p^{2n}$$ sobre o seu centro $$k[x_1^p,\dots,x_n^p,\partial_1^p,\dots,\partial_n^p]$$.

**Filtração de Bernstein e desigualdade de Bernstein.** Dê grau 1 a todos os geradores $$x_i,\partial_j$$. O anel graduado associado é de novo um anel de polinômios, agora em $$2n$$ variáveis. Para um $$A_n$$-módulo finitamente gerado $$M$$, com uma boa filtração, a dimensão de Gelfand–Kirillov $$d(M)$$ é o grau do polinômio de Hilbert associado. Bernstein provou que

$$d(M)\ \ge\ n\qquad\text{para todo }M\ne0.$$

Os módulos com $$d(M)=n$$ chamam-se **holônomos**. Eles formam uma subcategoria abeliana, fechada por submódulos, quocientes e extensões, e têm comprimento finito. Essa finitude é a razão da utilidade da teoria.

**Outras propriedades.**

- A dimensão global de $$A_n(k)$$ é $$n$$, e $$A_n$$ tem dimensão de Gelfand–Kirillov $$2n$$.
- Todo ideal à esquerda de $$A_n$$ é gerado por dois elementos (Stafford). Ao contrário do anel de polinômios, $$A_n$$ não é um domínio de ideais principais, mas está muito próximo disso.
- A transformada de Fourier, dada por $$x_i\mapsto\partial_i$$ e $$\partial_i\mapsto -x_i$$, é um automorfismo. Mais geralmente, o grupo simplético $$\mathrm{Sp}_{2n}(k)$$ age por automorfismos lineares.
- Em $$A_1$$, os elementos $$x^2/2$$, $$-\partial^2/2$$ e $$x\partial+\tfrac12$$ geram uma cópia de $$\mathfrak{sl}_2$$. É a realização do oscilador harmônico e a origem da representação metaplética.
- Dixmier descreveu o grupo de automorfismos de $$A_1$$, gerado pelos automorfismos elementares $$\partial\mapsto\partial+f(x)$$ e $$x\mapsto x+g(\partial)$$. Para $$n\ge 2$$ a situação é muito mais delicada.

## Aplicações

**Mecânica quântica e teoria de representações.** O teorema de Stone–von Neumann garante a unicidade da representação de Schrödinger, e o espaço de Fock fornece uma segunda realização equivalente. A ação conjunta de $$\mathrm{Sp}_{2n}$$ e de um grupo ortogonal na representação de oscilador leva à dualidade de Howe, uma das grandes pontes entre teoria de invariantes e teoria de representações.

**$$\mathcal D$$-módulos e equações diferenciais.** Um sistema de equações diferenciais lineares com coeficientes polinomiais é o mesmo que um módulo sobre $$A_n$$, e as suas soluções são os homomorfismos desse módulo em um espaço de funções ou de distribuições. Os sistemas holônomos são os que têm espaço de soluções de dimensão finita, em sentido apropriado. A correspondência de Riemann–Hilbert relaciona esses módulos com feixes perversos e com a topologia da variedade.

**Polinômio de Bernstein–Sato.** Dado $$f\in k[x_1,\dots,x_n]$$, existem $$P\in A_n[s]$$ e um polinômio não nulo $$b(s)$$ com

$$P(s)\,f^{s+1}=b(s)\,f^s.$$

O polinômio $$b(s)$$ de menor grau é o polinômio de Bernstein–Sato de $$f$$. A sua existência decorre da desigualdade de Bernstein, e ele codifica a monodromia local e invariantes das singularidades de $$f$$.

**Cohomologia local.** Sobre um anel de polinômios sobre um corpo de característica zero, os módulos de cohomologia local $$H^i_I(R)$$ são holônomos, o que fornece diretamente propriedades de finitude, como o número finito de primos associados e a finitude dos números de Bass. Esse é um exemplo em que a teoria de $$A_n$$ fornece resultados de álgebra comutativa, e foi o método de Lyubeznik para os anéis regulares de característica zero.

**Cálculo simbólico.** As bases de Gröbner existem em $$A_n$$, e permitem calcular de forma efetiva dimensões, ideais anuladores e polinômios de Bernstein–Sato. Elas estão na base de algoritmos para integrais e somas paramétricas holônomas, como o telescopagem criativo de Zeilberger, e para sistemas hipergeométricos de Gelfand–Kapranov–Zelevinsky.

**A conjectura de Dixmier.** Dixmier perguntou se todo endomorfismo de $$A_n(k)$$ é um automorfismo. Tsuchimoto (2005), Belov-Kanel e Kontsevich (2007) e, independentemente, Adjamagbo e van den Essen mostraram que essa conjectura, para todo $$n$$, é equivalente à conjectura jacobiana de Keller, também em aberto. Assim, um problema sobre polinômios comutativos tem uma contrapartida não comutativa, e as duas se reforçam.

## Referências

- H. Weyl, *Quantenmechanik und Gruppentheorie*, Zeitschrift für Physik 46 (1927), 1–46.
- J. Dixmier, *Sur les algèbres de Weyl*, Bulletin de la Société Mathématique de France 96 (1968), 209–242.
- I. N. Bernstein, *Modules over a ring of differential operators*, Functional Analysis and Its Applications 5 (1971), 1–16.
- J. T. Stafford, *Module structure of Weyl algebras*, Journal of the London Mathematical Society 18 (1978), 429–442.
- J.-E. Björk, *Rings of Differential Operators*, North-Holland, 1979.
- M. Kashiwara, *The Riemann–Hilbert problem for holonomic systems*, Publications of RIMS 20 (1984), 319–365.
- S. C. Coutinho, *A Primer of Algebraic D-modules*, Cambridge University Press, 1995.
- G. Lyubeznik, *Finiteness properties of local cohomology modules*, Inventiones Mathematicae 113 (1993), 41–55.
- Y. Tsuchimoto, *Endomorphisms of Weyl algebra and p-curvatures*, Osaka Journal of Mathematics 42 (2005), 435–452.
- A. Belov-Kanel e M. Kontsevich, *The Jacobian conjecture is stably equivalent to the Dixmier conjecture*, Moscow Mathematical Journal 7 (2007), 209–218.
- R. Hotta, K. Takeuchi e T. Tanisaki, *D-Modules, Perverse Sheaves, and Representation Theory*, Birkhäuser, 2008.
