---
layout: post
lang: pt
title: "Superfícies de Riemann"
---
Uma **superfície de Riemann** é uma variedade complexa de dimensão 1. A definição é curta, mas essa classe de objetos reúne a análise complexa, a topologia de superfícies e a geometria algébrica, e quase todo exemplo interessante da área é uma superfície de Riemann. Este texto apresenta a ideia original, os exemplos principais, ilustrados, e os teoremas centrais.

## De onde vêm

Em sua tese de 1851, Riemann propôs uma maneira de lidar com funções multivalentes como $$\sqrt z$$ e $$\log z$$. Em vez de escolher um ramo, ele substituiu o plano por uma superfície de várias folhas sobre a qual a função passa a ter um único valor em cada ponto. Em 1857, na *Theorie der Abel'schen Functionen*, ele usou essas superfícies para estudar as integrais abelianas, e introduziu o gênero como invariante topológico. A relação entre o gênero e o espaço de funções meromorfas foi precisada por seu aluno Roch em 1865, no teorema que hoje leva os dois nomes. A definição moderna, por cartas e atlas, é de Hermann Weyl (1913), em *Die Idee der Riemannschen Fläche*. A uniformização, o resultado de que toda superfície é um quociente de uma das três geometrias modelo, foi provada por Koebe e Poincaré em 1907.

## Definição

Uma **superfície de Riemann** é um espaço topológico conexo e de Hausdorff $$X$$ com um atlas de cartas $$\varphi_i\colon U_i\to\mathbb C$$ que são homeomorfismos sobre abertos de $$\mathbb C$$, de modo que as mudanças de carta $$\varphi_j\circ\varphi_i^{-1}$$ são holomorfas. A segunda enumerabilidade é automática, pelo teorema de Radó (1925). Duas consequências imediatas: $$X$$ é uma superfície orientável, pois as mudanças de carta holomorfas preservam a orientação, e faz sentido falar de funções holomorfas e meromorfas $$X\to\mathbb C$$ e de aplicações holomorfas entre superfícies.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/riemann/figG.svg' | relative_url }}" alt="Atlas de uma superfície de Riemann: duas cartas e a mudança de carta" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">Duas cartas \(\varphi_i\) e \(\varphi_j\) de \(X\). Na interseção dos domínios, a mudança de carta \(\varphi_j\circ\varphi_i^{-1}\) é uma aplicação holomorfa entre abertos de \(\mathbb C\).</figcaption></figure>

**Forma local.** Se $$f\colon X\to Y$$ é uma aplicação holomorfa não constante e $$p\in X$$, existem cartas em torno de $$p$$ e de $$f(p)$$ nas quais $$f(z)=z^{e}$$ para um único inteiro $$e=e_p\ge1$$, o *índice de ramificação* de $$f$$ em $$p$$. Os pontos com $$e_p>1$$ são os *pontos de ramificação*. Daí segue que $$f$$ é aberta, e, se $$X$$ é compacta, $$f$$ é sobrejetiva e a soma $$\sum_{p\in f^{-1}(q)}e_p=d$$ não depende de $$q\in Y$$. O número $$d$$ é o *grau* de $$f$$. Em particular, **toda função holomorfa em uma superfície compacta é constante**, pelo princípio do módulo máximo, e é por isso que as funções meromorfas são o objeto de estudo.

## Exemplos

**1. O plano, o disco e o semiplano.** $$\mathbb C$$, o disco unitário $$\mathbb D$$ e o semiplano superior $$\mathbb H$$ são superfícies de Riemann com uma só carta. Pelo teorema de Riemann, $$\mathbb D\cong\mathbb H$$, mas nenhum deles é isomorfo a $$\mathbb C$$, pelo teorema de Liouville.

**2. A esfera de Riemann.** Ponha $$\mathbb P^1=\mathbb C\cup\{\infty\}$$, com as cartas $$z$$ e $$w=1/z$$ em torno de $$\infty$$. Via projeção estereográfica, que associa a cada ponto $$P$$ da esfera o ponto onde a reta que liga o polo norte $$N$$ a $$P$$ encontra o plano, ela é a esfera de $$\mathbb R^3$$.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/riemann/figA.svg' | relative_url }}" alt="Figura A" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">Projeção estereográfica: o polo sul vai em 0, o polo norte em ∞, e pontos do hemisfério sul caem dentro do círculo unitário.</figcaption></figure>

As funções meromorfas em $$\mathbb P^1$$ são exatamente as funções racionais, e as transformações de Möbius $$z\mapsto(az+b)/(cz+d)$$ são todos os seus automorfismos.

**3. Toros.** Dado um reticulado $$\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2$$ com $$\omega_1/\omega_2\notin\mathbb R$$, o quociente $$\mathbb C/\Lambda$$ é uma superfície de Riemann compacta, obtida colando os lados opostos de um paralelogramo. Como o plano é simplesmente conexo e $$\Lambda$$ age livremente, a projeção $$\mathbb C\to\mathbb C/\Lambda$$ é um recobrimento holomorfo, e a forma $$dz$$ desce a uma forma holomorfa que não se anula, algo que não existe na esfera. Duas dessas superfícies, $$\mathbb C/\Lambda$$ e $$\mathbb C/\Lambda'$$, são isomorfas se e somente se $$\Lambda'=c\Lambda$$ para algum $$c\in\mathbb C^\times$$. Normalizando $$\Lambda=\mathbb Z+\mathbb Z\tau$$ com $$\tau\in\mathbb H$$, isso diz que as classes de isomorfismo correspondem a $$\tau$$ módulo a ação de $$\mathrm{SL}_2(\mathbb Z)$$.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/riemann/figD.svg' | relative_url }}" alt="Figura D" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">O toro ℂ/Λ: o paralelogramo com os lados opostos colados.</figcaption></figure>

**4. A raiz quadrada.** Seja $$X=\{(z,w)\in\mathbb C^2: w^2=z\}$$, completada com um ponto no infinito, e $$\pi\colon X\to\mathbb P^1$$ a projeção $$(z,w)\mapsto z$$. Cada $$z\ne0,\infty$$ tem exatamente dois pontos acima de si, e $$0$$ e $$\infty$$ têm um só, com índice de ramificação 2. Uma volta de $$z$$ em torno de 0 troca as duas raízes, e é isso que o desenho das duas folhas representa: ao atravessar o corte, passamos de uma folha à outra.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/riemann/figB.svg' | relative_url }}" alt="Figura B" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">As duas folhas de w = √z, coladas ao longo do corte. Uma volta em torno de 0 leva de uma folha à outra, e só duas voltas fecham o caminho.</figcaption></figure>

Essa superfície é isomorfa à esfera: o parâmetro $$w$$ é uma coordenada global, e $$z=w^2$$ é a aplicação de grau 2 que ramifica em $$w=0$$ e $$w=\infty$$. Do mesmo modo, $$\log z$$ vive no recobrimento universal de $$\mathbb C^\times$$, que é $$\mathbb C$$ com a aplicação $$\exp$$ de infinitas folhas.

**5. Curvas algébricas.** Um polinômio $$P(x,y)$$ cujo conjunto de zeros em $$\mathbb C^2$$ é liso define uma superfície de Riemann, e, completando em $$\mathbb P^2$$ ou $$\mathbb P^1\times\mathbb P^1$$, uma superfície compacta. O caso mais simples é a **curva hiperelíptica** $$y^2=f(x)$$, com $$f$$ sem raízes múltiplas, que é um recobrimento de grau 2 da esfera ramificado nas raízes de $$f$$, e em $$\infty$$ se o grau de $$f$$ for ímpar. Os pontos reais de uma curva elíptica dão uma pista do aspecto da curva, mas ela mesma é uma superfície real de dimensão 2.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/riemann/figE.svg' | relative_url }}" alt="Figura E" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">Os pontos reais de duas curvas elípticas. A curva complexa correspondente é, em cada caso, um toro.</figcaption></figure>

**6. Quocientes do semiplano.** O grupo $$\mathrm{SL}_2(\mathbb Z)$$ age em $$\mathbb H$$ por $$z\mapsto(az+b)/(cz+d)$$, e o quociente $$\mathbb H/\mathrm{SL}_2(\mathbb Z)$$ é uma superfície de Riemann que parametriza as classes de toros do Exemplo 3. Um domínio fundamental é a faixa $$\lvert\operatorname{Re}z\rvert\le\tfrac12$$ fora do disco unitário, com os lados verticais colados por $$z\mapsto z+1$$ e o arco por $$z\mapsto-1/z$$. Com um ponto adicionado no infinito, o quociente é isomorfo a $$\mathbb P^1$$, e a função $$j$$ é um isomorfismo.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/riemann/figF.svg' | relative_url }}" alt="Figura F" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">O domínio fundamental do grupo modular, e as identificações das suas bordas.</figcaption></figure>

## Topologia: o gênero

Como as superfícies de Riemann compactas são orientáveis, o teorema de classificação das superfícies mostra que cada uma é homeomorfa a uma esfera com $$g\ge0$$ alças. O inteiro $$g$$ é o **gênero**, e a característica de Euler é $$\chi=2-2g$$.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/riemann/figC.svg' | relative_url }}" alt="Figura C" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">Superfícies compactas orientáveis de gênero 0, 1 e 2.</figcaption></figure>

## Os teoremas principais

**Teorema (Riemann–Hurwitz).** Seja $$f\colon X\to Y$$ uma aplicação holomorfa não constante entre superfícies de Riemann compactas, de grau $$d$$. Então

$$2g(X)-2=d\,\big(2g(Y)-2\big)+\sum_{p\in X}(e_p-1).$$

*Demonstração.* Triangule $$Y$$ de modo que os valores de ramificação sejam vértices e levante a triangulação a $$X$$. Cada face, aresta ou vértice não ramificado de $$Y$$ tem exatamente $$d$$ pré-imagens, e cada vértice ramificado $$q$$ tem $$d-\sum_{p\mapsto q}(e_p-1)$$ pré-imagens. Contando, $$\chi(X)=d\,\chi(Y)-\sum_p(e_p-1)$$, e basta usar $$\chi=2-2g$$. ∎

**Exemplo (curvas hiperelípticas).** Para $$y^2=f(x)$$ com $$f$$ sem raízes múltiplas e de grau $$2g+1$$ ou $$2g+2$$, a projeção em $$x$$ tem grau 2, $$Y=\mathbb P^1$$, e há $$2g+2$$ pontos de ramificação, cada um com $$e_p=2$$. Assim $$2g(X)-2=2(-2)+(2g+2)$$, isto é, $$g(X)=g$$. Em particular, uma curva elíptica $$y^2=x^3+ax+b$$ tem gênero 1, o que justifica a figura do toro.

**Exemplo (curva de Fermat).** A curva $$x^n+y^n=z^n$$ em $$\mathbb P^2$$ projeta-se em $$\mathbb P^1$$ por $$(x:y:z)\mapsto(x:z)$$, com grau $$n$$. A ramificação ocorre nos $$n$$ pontos onde $$y=0$$, todos com $$e_p=n$$, e portanto $$2g-2=n(-2)+n(n-1)$$, que fornece $$g=(n-1)(n-2)/2$$. Para $$n=3$$ obtém-se um toro, e para $$n=4$$ uma superfície de gênero 3. Uma curva plana lisa de grau $$d$$ tem sempre gênero $$(d-1)(d-2)/2$$.

**Teorema (Riemann–Roch).** Seja $$X$$ uma superfície de Riemann compacta de gênero $$g$$, $$K$$ um divisor canônico, isto é, o divisor de uma forma meromorfa não nula, e $$D$$ um divisor. Então

$$\ell(D)-\ell(K-D)=\deg D+1-g,$$

em que $$\ell(D)$$ é a dimensão do espaço das funções meromorfas $$f$$ com $$\operatorname{div}f+D\ge0$$. Esse teorema calcula, de forma exata, quantas funções meromorfas existem com polos prescritos. Como $$\deg K=2g-2$$, uma consequência imediata é que, se $$g=0$$, existe uma função meromorfa com um único polo simples, e $$X\cong\mathbb P^1$$. Se $$g=1$$, o mesmo cálculo mostra que $$X\cong\mathbb C/\Lambda$$ e que a função de Weierstrass $$\wp$$ e a sua derivada satisfazem

$$\wp'^2=4\wp^3-g_2\wp-g_3,$$

o que identifica o toro $$\mathbb C/\Lambda$$ com uma curva cúbica no plano projetivo, e fecha o círculo entre os exemplos 3 e 5.

**Teorema (uniformização).** Toda superfície de Riemann simplesmente conexa é isomorfa a $$\mathbb P^1$$, a $$\mathbb C$$ ou a $$\mathbb H$$. Portanto, toda superfície de Riemann é um quociente de uma dessas três por um grupo de automorfismos que age livremente e de maneira propriamente descontínua. No caso compacto, isso fornece a trilogia

$$g=0:\ \mathbb P^1,\qquad g=1:\ \mathbb C/\Lambda,\qquad g\ge2:\ \mathbb H/\Gamma,$$

que corresponde às geometrias esférica, euclidiana e hiperbólica, de curvatura $$+1$$, $$0$$ e $$-1$$.

## Conexões

Uma superfície de Riemann compacta é o mesmo que uma curva projetiva lisa sobre $$\mathbb C$$. O funtor $$X\mapsto\mathbb C(X)$$, que associa a $$X$$ o corpo das suas funções meromorfas, é uma equivalência contravariante entre a categoria das superfícies de Riemann compactas, com as aplicações holomorfas não constantes como morfismos, e a dos corpos de funções de uma variável sobre $$\mathbb C$$ (extensões finitas de $$\mathbb C(t)$$), com os $$\mathbb C$$-homomorfismos de corpos. Uma aplicação $$f\colon X\to Y$$ de grau $$d$$ corresponde à inclusão $$f^*\colon\mathbb C(Y)\to\mathbb C(X)$$, que faz de $$\mathbb C(X)$$ uma extensão de grau $$d$$ de $$\mathbb C(Y)$$.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/riemann/figH.svg' | relative_url }}" alt="O funtor entre superfícies de Riemann compactas e corpos de funções, e o seu inverso" style="max-width:100%;height:auto"><figcaption style="font-size:.9rem;color:#6b7080">O funtor \(X\mapsto\mathbb C(X)\), o seu inverso \(K\mapsto X_K\) e alguns exemplos correspondentes.</figcaption></figure>

O funtor inverso associa a um corpo $$K$$ o conjunto $$X_K$$ dos seus lugares, isto é, das valorações discretas de $$K$$ que são triviais em $$\mathbb C$$. Cada lugar $$P$$ tem corpo residual $$\mathbb C$$, e por isso toda função $$f\in K$$ tem um valor $$f(P)\in\mathbb C\cup\{\infty\}$$. Um parâmetro local em $$P$$, isto é, um elemento de valoração 1, fornece a carta, e as funções de $$K$$ tornam-se as funções meromorfas de $$X_K$$. Nos exemplos, $$\mathbb P^1$$ corresponde a $$\mathbb C(z)$$, o toro $$\mathbb C/\Lambda$$ ao corpo gerado por $$\wp$$ e $$\wp'$$ e a curva hiperelíptica $$y^2=f(x)$$ ao corpo $$\mathbb C(x)[y]/(y^2-f)$$.

Essa equivalência é a primeira versão do dicionário entre análise, geometria e álgebra, que levou depois à geometria algébrica. O espaço de moduli das superfícies de gênero $$g\ge2$$ tem dimensão complexa $$3g-3$$, e o de gênero 1 tem dimensão 1, parametrizado pelo invariante $$j$$. As formas cuspidais de peso 2 correspondem às formas diferenciais holomorfas das curvas compactas associadas a $$\mathbb H/\Gamma$$, o que liga as superfícies de Riemann à teoria dos números.

## Referências

- B. Riemann, *Grundlagen für eine allgemeine Theorie der Functionen einer veränderlichen complexen Grösse*, tese, Göttingen, 1851.
- B. Riemann, *Theorie der Abel'schen Functionen*, Journal für die reine und angewandte Mathematik 54 (1857), 115–155.
- G. Roch, *Über die Anzahl der willkürlichen Constanten in algebraischen Functionen*, Journal für die reine und angewandte Mathematik 64 (1865), 372–376.
- A. Hurwitz, *Ueber Riemann'sche Flächen mit gegebenen Verzweigungspunkten*, Mathematische Annalen 39 (1891), 1–61.
- H. Weyl, *Die Idee der Riemannschen Fläche*, Teubner, 1913.
- O. Forster, *Lectures on Riemann Surfaces*, Springer, GTM 81.
- R. Miranda, *Algebraic Curves and Riemann Surfaces*, American Mathematical Society, GSM 5.
- H. M. Farkas e I. Kra, *Riemann Surfaces*, Springer, GTM 71.






 














