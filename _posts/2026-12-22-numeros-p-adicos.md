---
layout: post
lang: pt
title: "Os números p-ádicos: origens, propriedades, aplicações e o caminho até os perfeitoides"
---
Os números $$p$$-ádicos surgiram há mais de um século como uma ferramenta para estudar congruências e hoje estão no centro da teoria dos números, da geometria aritmética e, desde 2011, da teoria dos espaços perfeitoides. Este texto percorre essa história em quatro etapas: de onde vêm os números $$p$$-ádicos, quais são as suas propriedades básicas, onde eles são usados e como a sua teoria conduz naturalmente aos perfeitoides.

## Origens

**A analogia com as funções.** Em 1882, Dedekind e Weber mostraram que a teoria dos corpos de números e a dos corpos de funções de curvas algébricas seguem o mesmo modelo. Em uma curva, a informação local em torno de um ponto $$a$$ é codificada pela expansão de uma função em potências de $$(x-a)$$. Kurt Hensel, em 1897, perguntou o que acontece se, para um primo $$p$$, um número inteiro for expandido em potências de $$p$$. A resposta são as séries

$$a_0+a_1p+a_2p^2+\cdots,\qquad a_i\in\{0,1,\dots,p-1\},$$

que não convergem em $$\mathbb R$$, mas definem um objeto sensato em uma topologia diferente, na qual $$p^n$$ tende a zero.

**Valorizações.** Em 1913, Kürschák axiomatizou as funções de valor absoluto em um corpo e apresentou a topologia $$p$$-ádica como um exemplo entre outros. Em 1916, Ostrowski provou que, sobre $$\mathbb Q$$, essa lista é completa: todo valor absoluto não trivial é equivalente ao valor absoluto usual ou a um valor absoluto $$p$$-ádico. Assim, $$\mathbb R$$ e os $$\mathbb Q_p$$ aparecem em pé de igualdade como as completações de $$\mathbb Q$$.

**Princípio local-global.** Nos anos 1920, Hasse mostrou que um problema sobre $$\mathbb Q$$ pode ser decomposto em problemas sobre $$\mathbb R$$ e sobre cada $$\mathbb Q_p$$. Chevalley (1936) organizou esses dados nos idèles, e Tate (1950) reescreveu a teoria dos corpos de classes e as funções $$L$$ como análise de Fourier sobre os adèles. Daí em diante, os corpos $$\mathbb Q_p$$ ficaram no coração da teoria dos números.

## A construção

Para $$x\in\mathbb Q^\times$$, escreva $$x=p^n\,a/b$$ com $$a,b$$ inteiros não divisíveis por $$p$$, e ponha $$v_p(x)=n$$ e $$\lvert x\rvert_p=p^{-n}$$, com $$\lvert 0\rvert_p=0$$. O corpo $$\mathbb Q_p$$ é a completação de $$\mathbb Q$$ para a distância $$\lvert x-y\rvert_p$$, e $$\mathbb Z_p=\{x:\lvert x\rvert_p\le1\}$$ é o anel dos inteiros $$p$$-ádicos. Equivalentemente,

$$\mathbb Z_p=\varprojlim_n \mathbb Z/p^n\mathbb Z,$$

isto é, um inteiro $$p$$-ádico é uma sequência compatível de classes de congruência módulo $$p^n$$. Todo elemento de $$\mathbb Q_p$$ se escreve de modo único como $$\sum_{i\ge -m}a_ip^i$$, com $$a_i\in\{0,\dots,p-1\}$$.

## Propriedades

**Ultrametricidade.** O valor absoluto satisfaz a desigualdade forte

$$\lvert x+y\rvert_p\le\max\{\lvert x\rvert_p,\lvert y\rvert_p\},$$

com igualdade se $$\lvert x\rvert_p\ne\lvert y\rvert_p$$. As consequências geométricas são surpreendentes: todo triângulo é isósceles, todo ponto de uma bola é centro dessa bola, e as bolas abertas são também fechadas. Assim, $$\mathbb Q_p$$ é totalmente desconexo. Além disso, $$\mathbb Z_p$$ é compacto, o que torna $$\mathbb Q_p$$ localmente compacto, e uma série $$\sum a_n$$ converge se e somente se $$a_n\to0$$.

**Lema de Hensel.** É o resultado que justifica a utilidade dos números $$p$$-ádicos para resolver equações.

**Teorema (Hensel).** Seja $$f\in\mathbb Z_p[x]$$ e $$a_0\in\mathbb Z_p$$ com $$f(a_0)\equiv0\pmod p$$ e $$f'(a_0)\not\equiv0\pmod p$$. Então existe uma única raiz $$a\in\mathbb Z_p$$ de $$f$$ com $$a\equiv a_0\pmod p$$.

*Demonstração.* Construímos $$a_n$$ com $$f(a_n)\equiv0\pmod{p^{n+1}}$$ e $$a_n\equiv a_0\pmod p$$. Dado $$a_n$$, pomos $$t=-f(a_n)/f'(a_n)$$, que pertence a $$p^{n+1}\mathbb Z_p$$ porque $$f'(a_n)\equiv f'(a_0)$$ é uma unidade. Pela fórmula de Taylor,

$$f(a_n+t)=f(a_n)+t f'(a_n)+t^2 g=t^2 g,\qquad g\in\mathbb Z_p,$$

logo $$a_{n+1}=a_n+t$$ cumpre $$f(a_{n+1})\equiv0\pmod{p^{2n+2}}$$. A sequência $$(a_n)$$ é de Cauchy e converge para uma raiz $$a$$. Para a unicidade, se $$b$$ e $$c$$ são duas raízes congruentes a $$a_0$$ módulo $$p$$, então $$0=f(b)-f(c)=(b-c)h$$ com $$h\equiv f'(a_0)\pmod p$$ uma unidade, donde $$b=c$$. ∎

Esse é o método de Newton, que no mundo $$p$$-ádico sempre converge, e rápido. Dele decorrem fatos como os seguintes. O corpo $$\mathbb Q_p$$ contém as raízes $$(p-1)$$-ésimas da unidade, chamadas de representantes de Teichmüller. Se $$p$$ é ímpar, uma unidade $$u\in\mathbb Z_p^\times$$ é um quadrado se e somente se a sua redução módulo $$p$$ é um quadrado, e o grupo $$\mathbb Q_p^\times/(\mathbb Q_p^\times)^2$$ tem ordem 4. Além disso, $$\mathbb Z_p^\times\cong\mu_{p-1}\times(1+p\mathbb Z_p)$$, e para $$p$$ ímpar o logaritmo $$p$$-ádico fornece um isomorfismo $$1+p\mathbb Z_p\cong p\mathbb Z_p$$.

**O fecho algébrico.** O corpo $$\mathbb Q_p$$ não é algebricamente fechado, e o seu fecho algébrico $$\overline{\mathbb Q}_p$$ **não é completo**. Ao completá-lo, obtém-se um corpo $$\mathbb C_p$$, que, por um teorema de Krasner, é algebricamente fechado. O corpo $$\mathbb C_p$$ é o análogo $$p$$-ádico de $$\mathbb C$$, e é o ambiente natural da geometria analítica $$p$$-ádica.

## Modelos geométricos

Os números $$p$$-ádicos são difíceis de visualizar na reta, mas ficam transparentes em outros modelos. Em todos eles a ideia é a mesma: um elemento de $$\mathbb Z_p$$ é uma sequência de dígitos $$a_0,a_1,a_2,\dots\in\{0,\dots,p-1\}$$, e dois elementos estão próximos quando coincidem em muitos dígitos iniciais.

**A árvore de $$\mathbb Z_p$$.** Cada nível $$k$$ da árvore corresponde aos restos módulo $$p^k$$, e a aresta de um resto $$r$$ módulo $$p^k$$ para um resto $$r'$$ módulo $$p^{k+1}$$ existe quando $$r'\equiv r$$ módulo $$p^k$$. Um ponto de $$\mathbb Z_p$$ é um caminho infinito a partir da raiz. Inteiros comuns são caminhos que terminam em zeros, e $$-1/2$$ em $$\mathbb Z_3$$ é o caminho que sobe sempre pelo ramo $$1$$, pois $$-1/2=1+3+3^2+\cdots$$. A distância $$\lvert x-y\rvert_p$$ é $$p^{-k}$$, em que $$k$$ é o nível em que os dois caminhos se separam.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/padicos/figA.svg' | relative_url }}" alt="Árvore dos inteiros 3-ádicos" style="max-width:100%;height:auto"></figure>

**Bolas encaixadas.** As bolas de $$\mathbb Z_p$$ são exatamente os subconjuntos da forma $$r+p^k\mathbb Z_p$$, ou seja, os ramos da árvore. A figura mostra $$\mathbb Z_3$$ e as classes módulo 9. Aqui a geometria é bem diferente da usual: toda bola é aberta e fechada ao mesmo tempo, todo ponto de uma bola é centro dela, e duas bolas ou são disjuntas ou uma contém a outra. Em consequência, todo triângulo é isósceles, com os dois lados maiores iguais.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/padicos/figB.svg' | relative_url }}" alt="Bolas encaixadas em Z_3" style="max-width:100%;height:auto"></figure>

**O conjunto de Cantor.** Sem mudar a topologia, $$\mathbb Z_2$$ pode ser desenhado na reta real pela aplicação $$\varphi(a_0+2a_1+4a_2+\cdots)=\sum_i 2a_i/3^{i+1}$$, que leva $$\mathbb Z_2$$ homeomorficamente sobre o conjunto de Cantor. Cada divisão em duas metades corresponde a um dígito, e cada resto módulo $$2^k$$ vira um dos $$2^k$$ intervalos do passo $$k$$ da construção. Para um primo $$p$$ qualquer, $$\mathbb Z_p$$ também é homeomorfo ao conjunto de Cantor, o que o torna compacto, totalmente desconexo e sem pontos isolados.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/padicos/figC.svg' | relative_url }}" alt="Z_2 como conjunto de Cantor" style="max-width:100%;height:auto"></figure>

**A árvore de Bruhat–Tits.** Para enxergar todo $$\mathbb Q_p$$ e o grupo $$\mathrm{PGL}_2(\mathbb Q_p)$$, usa-se uma árvore em que cada vértice tem $$p+1$$ vizinhos. Os vértices são as classes de $$\mathbb Z_p$$-reticulados em $$\mathbb Q_p^2$$, a menos de homotetia, e o grupo age nela por automorfismos. O conjunto das extremidades infinitas é a reta projetiva $$\mathbb P^1(\mathbb Q_p)$$. A figura mostra o caso $$p=2$$, em que cada vértice tem três vizinhos. É o análogo $$p$$-ádico do semiplano de Poincaré, e muitas construções das formas modulares têm uma versão sobre essa árvore.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/padicos/figD.svg' | relative_url }}" alt="Árvore de Bruhat–Tits para p = 2" style="max-width:100%;height:auto"></figure>

**O lema de Hensel em ação.** Uma raiz em $$\mathbb Z_p$$ de uma equação polinomial é um caminho na árvore que passa, em cada nível, por uma solução módulo $$p^k$$. O lema de Hensel diz que, quando a raiz módulo $$p$$ é simples, esse caminho existe e é único. Para $$x^2=2$$ em $$\mathbb Z_7$$, as soluções módulo 7 são $$3$$ e $$4$$, e cada uma se levanta a uma única solução módulo $$7^k$$, para todo $$k$$. Assim, $$\sqrt2\in\mathbb Z_7$$ tem duas determinações, e a árvore das soluções, ao contrário da árvore inteira, é só uma união de dois caminhos.

<figure style="margin:1.5rem 0;text-align:center"><img src="{{ '/assets/padicos/figE.svg' | relative_url }}" alt="Levantamento de Hensel de x^2 = 2 em Z_7" style="max-width:100%;height:auto"></figure>

## Aplicações

- **Equações diofantinas.** Uma equação polinomial tem solução em $$\mathbb Z_p$$ se e somente se é solúvel módulo $$p^n$$ para todo $$n$$. Esse critério e o lema de Hensel transformam um problema infinito em verificações finitas.
- **Formas quadráticas.** O teorema de Hasse–Minkowski afirma que uma forma quadrática sobre $$\mathbb Q$$ tem um zero não trivial se e somente se tem zeros não triviais sobre $$\mathbb R$$ e sobre todos os $$\mathbb Q_p$$.
- **Funções $$L$$ e teoria de Iwasawa.** Kubota e Leopoldt (1964) construíram funções $$L$$ $$p$$-ádicas que interpolam valores da função zeta de Riemann. Isso levou à teoria de Iwasawa, cuja conjectura principal para $$\mathbb Q$$ foi provada por Mazur e Wiles (1984).
- **Geometria aritmética.** Dwork (1960) usou análise $$p$$-ádica para provar a racionalidade da função zeta de uma variedade sobre um corpo finito, um dos passos das conjecturas de Weil. As representações $$p$$-ádicas de Galois e a teoria de Hodge $$p$$-ádica, de Tate e Fontaine, estudam variedades sobre $$\mathbb Q_p$$ por meio de $$\mathbb Z_p$$-módulos.
- **Análise e física.** A análise de Fourier sobre $$\mathbb Q_p$$ é um caso particular de análise harmônica sobre grupos localmente compactos, e desde os anos 1980 há modelos de física matemática, como as cordas $$p$$-ádicas, baseados nesses corpos.

## O caminho até os perfeitoides

**O problema.** O corpo $$\mathbb Q_p$$ tem característica zero, e o corpo $$\mathbb F_p((t))$$ das séries de Laurent tem característica $$p$$. São muito parecidos, ambos locais, com anel de inteiros de valorização discreta e corpo residual $$\mathbb F_p$$, mas as suas aritméticas diferem. O anel de Witt $$W(\mathbb F_p)=\mathbb Z_p$$ e o anel $$\mathbb F_p[[t]]$$ são o análogo um do outro, e uma descrição concreta de $$\mathbb Z_p$$ como quociente de séries formais é $$\mathbb Z_p\cong\mathbb Z[[X]]/(X-p)$$. A pergunta é se existe uma maneira de **passar da característica zero para a característica $$p$$ sem perder a informação**.

**Fontaine–Wintenberger.** Em 1979, eles provaram que a resposta é sim, quando se adiciona ao corpo todas as raízes $$p$$-ésimas de um elemento. O grupo de Galois absoluto de $$\mathbb Q_p(\mu_{p^\infty})$$ é canonicamente isomorfo ao grupo de Galois absoluto de $$\mathbb F_p((t^{1/p^\infty}))$$, construído a partir do "corpo das normas". O mesmo vale para $$\mathbb Q_p(p^{1/p^\infty})$$. Essas extensões infinitas têm em comum uma propriedade, a de que o Frobenius $$x\mapsto x^p$$ é sobrejetivo módulo $$p$$.

**Perfeitoides.** Em 2011, Peter Scholze transformou essa observação em uma teoria geral. Um **corpo perfeitoide** é um corpo $$K$$, completo para um valor absoluto não arquimediano com grupo de valores não discreto e corpo residual de característica $$p$$, tal que o Frobenius

$$\Phi\colon \mathcal O_K/p\longrightarrow\mathcal O_K/p,\qquad x\mapsto x^p,$$

é sobrejetivo. Para um tal $$K$$ define-se o seu **tilt**

$$K^\flat=\varprojlim_{x\mapsto x^p}K,$$

que é um corpo perfeito de característica $$p$$, também perfeitoide. Exemplos são $$\widehat{\mathbb Q_p(p^{1/p^\infty})}$$ e $$\widehat{\mathbb Q_p(\mu_{p^\infty})}$$, que têm o mesmo tilt, o completado de $$\mathbb F_p((t^{1/p^\infty}))$$, e o próprio $$\mathbb C_p$$, cujo tilt $$\mathbb C_p^\flat$$ é um corpo algebricamente fechado de característica $$p$$.

**O teorema de equivalência.** A categoria das extensões finitas étale de $$K$$ é equivalente à das de $$K^\flat$$, e por isso $$\operatorname{Gal}(\overline K/K)\cong\operatorname{Gal}(\overline{K^\flat}/K^\flat)$$. Isso reproduz o teorema de Fontaine–Wintenberger e o generaliza. Scholze estendeu a equivalência aos espaços: um espaço perfeitoide em característica zero e o seu tilt em característica $$p$$ têm os mesmos sítios étale. Combinado com o teorema da pureza quase, de Faltings, ele permite transportar resultados que são fáceis em característica $$p$$, onde o Frobenius ajuda, para a característica zero. Foi assim que Scholze provou, por exemplo, a conjectura peso–monodromia para intersecções completas em variedades tóricas.

**O que veio depois.** O anel $$A_{\inf}=W(\mathcal O_{\mathbb C_p^\flat})$$, formado pelos vetores de Witt do anel de inteiros do tilt, e a sobrejeção $$\theta\colon A_{\inf}\to\mathcal O_{\mathbb C_p}$$, cujo núcleo é gerado por $$p-[p^\flat]$$, são a base da teoria de Hodge $$p$$-ádica integral de Bhatt, Morrow e Scholze (2018). A curva de Fargues–Fontaine, construída com esses ingredientes, é hoje a peça central de uma reformulação geométrica da correspondência de Langlands local. Em álgebra comutativa, os perfeitoides foram a chave da prova de André (2016) da conjectura do fator direto de Hochster em característica mista, e Bhatt mostrou em 2020 que o fecho integral absoluto de um anel local excelente de característica mista é Cohen–Macaulay. Em 2018, Scholze recebeu a Medalha Fields.

Assim, a ideia de Hensel de expandir números inteiros em potências de $$p$$, que parecia uma curiosidade, tornou-se a base de uma teoria que unifica a aritmética em característica zero e em característica $$p$$.

## Referências

- K. Hensel, *Über eine neue Begründung der Theorie der algebraischen Zahlen*, Jahresbericht der Deutschen Mathematiker-Vereinigung 6 (1897), 83–88.
- J. Kürschák, *Über Limesbildung und allgemeine Körpertheorie*, Journal für die reine und angewandte Mathematik 142 (1913), 211–253.
- A. Ostrowski, *Über einige Lösungen der Funktionalgleichung* $$\varphi(x)\varphi(y)=\varphi(xy)$$, Acta Mathematica 41 (1916), 271–284.
- B. Dwork, *On the rationality of the zeta function of an algebraic variety*, American Journal of Mathematics 82 (1960), 631–648.
- B. Mazur e A. Wiles, *Class fields of abelian extensions of* $$\mathbb Q$$, Inventiones Mathematicae 76 (1984), 179–330.
- J.-M. Fontaine e J.-P. Wintenberger, *Le "corps des normes" de certaines extensions algébriques de corps locaux*, Comptes Rendus de l'Académie des Sciences 288 (1979), 367–370.
- P. Scholze, *Perfectoid spaces*, Publications Mathématiques de l'IHÉS 116 (2012), 245–313.
- B. Bhatt, M. Morrow e P. Scholze, *Integral p-adic Hodge theory*, Publications Mathématiques de l'IHÉS 128 (2018), 219–397.
- L. Fargues e J.-M. Fontaine, *Courbes et fibrés vectoriels en théorie de Hodge p-adique*, Astérisque 406 (2018).
- Y. André, *La conjecture du facteur direct*, Publications Mathématiques de l'IHÉS 127 (2018), 71–93.
- F. Q. Gouvêa, *p-adic Numbers: An Introduction*, Springer.
- N. Koblitz, *p-adic Numbers, p-adic Analysis, and Zeta-Functions*, Springer.
- A. M. Robert, *A Course in p-adic Analysis*, Springer, GTM 198.

 
