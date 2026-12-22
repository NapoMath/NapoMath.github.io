---
layout: post
lang: pt
title: "A árvore de Berggren e as ternas pitagóricas primitivas"
---
## Contexto histórico

Todas as ternas pitagóricas primitivas cabem numa única árvore ternária de raiz $$(3,4,5)$$, publicada por B. Berggren em 1934. Essa árvore é um capítulo recente de um problema muito antigo.

A tabuleta babilônica [Plimpton 322](https://en.wikipedia.org/wiki/Plimpton_322), escrita por volta de 1800 a.C., tem 15 linhas em base 60 ligadas a triângulos retângulos de lados inteiros. Uma delas envolve os números 12709 e 18541, de uma terna cujo terceiro lado é 13500. A sua finalidade ainda é discutida. Neugebauer e Sachs (1945) viram nela um estudo de teoria dos números, E. Robson a lê como material escolar baseado em pares recíprocos, e [Mansfield e Wildberger](https://forums.parallax.com/uploads/FileUpload/59/6f2d9ff24942bc1392564462a19686.pdf) a interpretam como uma tabela trigonométrica exata.

Na matemática grega, o livro X dos *Elementos* de Euclides contém a construção geral das ternas a partir de dois parâmetros. Diofanto, no problema II.8 da *Arithmetica*, decompõe um quadrado em soma de dois quadrados racionais. Foi à margem desse problema que Fermat anotou o enunciado do seu último teorema.

Berggren publicou o artigo *Pytagoreiska trianglar* numa revista sueca de ensino. Conforme relata [K. Conrad](https://kconrad.math.uconn.edu/blurbs/linmultialg/descentPythag.pdf), ele chegou às matrizes algebricamente, procurando um número $$k\neq 0$$ tal que $$(a+k,\,b+k,\,c+k)$$ também resolvesse a equação. As mesmas três matrizes foram redescobertas por F. J. M. Barning em 1963 e por A. Hall em 1970. Por isso a árvore também é chamada de árvore de Barning–Hall.

## Ternas primitivas e pontos racionais no círculo

Uma terna pitagórica é uma tripla $$(a,b,c)$$ de inteiros positivos com $$a^2+b^2=c^2$$. Ela é **primitiva** quando $$\operatorname{mdc}(a,b,c)=1$$. Nesse caso os três números são primos entre si dois a dois.

**Lema 1.** Numa terna primitiva, exatamente um dos catetos é par, e $$c$$ é ímpar.

*Demonstração.* Os catetos não são ambos pares, pela primitividade. Se fossem ambos ímpares, teríamos $$c^2\equiv 2 \pmod 4$$, o que é impossível. Logo um é par, o outro é ímpar e $$c$$ é ímpar. ∎

Daqui em diante, $$a$$ é o cateto ímpar e $$b$$ o par. Dividindo por $$c^2$$, cada terna corresponde ao ponto racional $$(x,y)=(a/c,\,b/c)$$ do círculo unitário no primeiro quadrante.

**Teorema 1 (Euclides).** As ternas primitivas com $$a$$ ímpar são exatamente

$$(a,b,c)=(m^2-n^2,\;2mn,\;m^2+n^2),$$

com $$m>n>0$$ primos entre si e de paridades opostas.

*Demonstração.* A reta que liga $$(-1,0)$$ a $$(x,y)$$ tem inclinação $$t=b/(a+c)$$, um racional entre 0 e 1. Reciprocamente, a reta de inclinação $$t$$ corta o círculo novamente no ponto

$$x=\frac{1-t^2}{1+t^2},\qquad y=\frac{2t}{1+t^2}.$$

Escrevendo $$t=n/m$$ em forma irredutível, obtemos $$a/c=(m^2-n^2)/(m^2+n^2)$$ e $$b/c=2mn/(m^2+n^2)$$. Se $$m$$ e $$n$$ fossem ambos ímpares, poríamos $$m=p+q$$ e $$n=p-q$$, com $$p$$ e $$q$$ primos entre si e de paridades opostas. Então $$a/c=2pq/(p^2+q^2)$$, já irredutível, e $$a$$ seria par. Logo $$m$$ e $$n$$ têm paridades opostas. O mdc de $$m^2-n^2$$ e $$m^2+n^2$$ divide $$2m^2$$ e $$2n^2$$ e é ímpar, portanto vale 1. Assim as frações são irredutíveis e valem as fórmulas. A recíproca é uma verificação direta. ∎

## As matrizes e a reflexão H

As três matrizes de Berggren são uma única reflexão composta com trocas de sinal. Elas são

$$A=\begin{pmatrix}1&-2&2\\2&-1&2\\2&-2&3\end{pmatrix},\quad B=\begin{pmatrix}1&2&2\\2&1&2\\2&2&3\end{pmatrix},\quad C=\begin{pmatrix}-1&2&2\\-2&1&2\\-2&2&3\end{pmatrix}.$$

Considere em $$\mathbb R^3$$ a forma bilinear $$\langle v,w\rangle=v_1w_1+v_2w_2-v_3w_3$$. As ternas pitagóricas são vetores de coordenadas positivas com $$\langle v,v\rangle=0$$. Para $$u=(1,1,1)$$ temos $$\langle u,u\rangle=1$$, e a reflexão associada a $$u$$ é

$$Hv=v-2\langle v,u\rangle u=v-2(a+b-c)\,(1,1,1).$$

Em coordenadas,

$$H=\begin{pmatrix}-1&-2&2\\-2&-1&2\\-2&-2&3\end{pmatrix}.$$

**Proposição.** $$H$$ preserva a forma, $$H^2=I$$, e

$$A=H\,\mathrm{diag}(-1,1,1),\quad B=H\,\mathrm{diag}(-1,-1,1),\quad C=H\,\mathrm{diag}(1,-1,1).$$

*Demonstração.* Expandindo $$\langle Hv,Hv\rangle$$ com $$\langle u,u\rangle=1$$, os termos em $$\langle v,u\rangle^2$$ se cancelam e resta $$\langle v,v\rangle$$. Além disso, $$\langle Hv,u\rangle=-\langle v,u\rangle$$, donde $$H(Hv)=v$$. As três identidades seguem trocando os sinais das colunas de $$H$$. ∎

Como as trocas de sinal também preservam a forma, $$A$$, $$B$$ e $$C$$ levam soluções de $$a^2+b^2=c^2$$ em soluções. Elas pertencem ao grupo das transformações de Lorentz com entradas inteiras.

## O teorema de Berggren

**Teorema 2.** Toda terna primitiva $$(a,b,c)$$ com $$a$$ ímpar se obtém de $$(3,4,5)$$ por um produto de matrizes $$A$$, $$B$$, $$C$$, e esse produto é único.

**Lema 2.** Se $$p$$ é uma terna primitiva com cateto ímpar primeiro, então $$Ap$$, $$Bp$$ e $$Cp$$ também são, e têm hipotenusa maior que a de $$p$$.

*Demonstração.* Para $$p=(a,b,c)$$ temos $$a<c$$ e $$b<c$$, o que torna positivas todas as coordenadas das três imagens, e a terceira supera $$c$$. A equação é preservada. As inversas são inteiras, pois $$H^2=I$$, e por isso a primitividade se mantém. Módulo 2, a primeira coordenada é congruente a $$a$$ e a segunda a $$b$$. ∎

**Lema 3.** Seja $$v=(a,b,c)$$ uma terna primitiva com $$a$$ ímpar, diferente de $$(3,4,5)$$, e escreva $$Hv=(a',b',c')$$. Então $$0<c'<c$$, $$a'$$ e $$b'$$ são não nulos e não são ambos positivos.

*Demonstração.* Temos $$c'=3c-2a-2b$$. A desigualdade $$c'<c$$ equivale a $$c<a+b$$. Como $$(a+b)^2\le 2c^2$$, vale $$4(a+b)^2\le 8c^2<9c^2$$, donde $$c'>0$$.

Agora $$a'=2c-a-2b$$ e $$b'=2c-2a-b$$. Elevando ao quadrado, $$a'>0$$ equivale a $$3a>4b$$, e $$b'>0$$ equivale a $$3b>4a$$. As duas desigualdades são incompatíveis. A igualdade $$a'=0$$ exigiria $$3a=4b$$, ou seja $$(a,b)=(4,3)$$, com $$a$$ par. A igualdade $$b'=0$$ só ocorre em $$(3,4,5)$$. ∎

*Demonstração do Teorema 2.* Procedemos por indução em $$c$$. Seja $$v\neq(3,4,5)$$ e ponha $$p=(\lvert a'\rvert,\lvert b'\rvert,c')$$. Pelo Lema 3, $$p$$ tem coordenadas positivas e hipotenusa menor. Ela é primitiva, com cateto ímpar primeiro, pelas mesmas razões do Lema 2. Seja $$D=\mathrm{diag}(\operatorname{sinal} a',\operatorname{sinal} b',1)$$. Então $$Hv=Dp$$, logo $$v=HDp$$. O Lema 3 deixa apenas três possibilidades para $$D$$:

| Sinal de $$a'$$ | Sinal de $$b'$$ | Conclusão | Região de $$v$$ |
|:--:|:--:|:--:|:--:|
| − | + | $$v=Ap$$ | $$b/a>4/3$$ |
| − | − | $$v=Bp$$ | $$3/4<b/a<4/3$$ |
| + | − | $$v=Cp$$ | $$b/a<3/4$$ |

Por indução, $$p$$ vem da raiz, e portanto $$v$$ também.

Para a unicidade, suponha $$v=Mp$$ com $$M\in\{A,B,C\}$$ e $$p$$ terna positiva. Pela Proposição, $$Hv=Dp$$, onde $$D$$ é a matriz de sinais associada a $$M$$. Assim os sinais de $$Hv$$ determinam $$M$$, e $$p=DHv$$ fica determinado. A raiz não é filha de ninguém, pois não há terna com hipotenusa menor que 5. ∎

**Exemplo.** Aplicando $$H$$ a $$(39,80,89)$$ obtemos $$(-21,20,29)$$. Os sinais $$(-,+)$$ indicam a matriz $$A$$, e a terna anterior é $$(21,20,29)$$. Portanto $$(39,80,89)=A(21,20,29)=AB(3,4,5)$$.

## Geometria no círculo e no cone

As ternas são os pontos inteiros do cone $$a^2+b^2=c^2$$, e dividir por $$c$$ projeta esse cone no círculo unitário. A primeira figura mostra a parametrização usada no Teorema 1.

<figure style="margin:1.5rem 0;text-align:center"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 220" role="img" aria-label="Parametrização racional do círculo" font-family="Inter,Helvetica,Arial,sans-serif" style="width:100%;max-width:460px;height:auto"><path d="M40,190 A130,130 0 0 1 300,190" fill="none" stroke="#1f2430" stroke-width="1.6"/><line x1="20.5" y1="190" x2="319.5" y2="190" stroke="#8a8f9c" stroke-width="1"/><line x1="170" y1="190" x2="170" y2="47.0" stroke="#8a8f9c" stroke-width="1"/><line x1="40" y1="190" x2="293.5" y2="63.25" stroke="#c2570c" stroke-width="1.6"/><line x1="248.0" y1="86.0" x2="248.0" y2="190" stroke="#8a8f9c" stroke-dasharray="4 3"/><line x1="170" y1="86.0" x2="248.0" y2="86.0" stroke="#8a8f9c" stroke-dasharray="4 3"/><circle cx="40" cy="190" r="4.5" fill="#1f2430"/><circle cx="248.0" cy="86.0" r="4.5" fill="#c2570c"/><text x="34" y="210" font-size="13" fill="#1f2430">(−1, 0)</text><text x="256.0" y="80.0" font-size="13" fill="#1f2430">(a/c, b/c)</text><text x="234.0" y="208" font-size="12" fill="#8a8f9c">a/c</text><text x="140" y="90.0" font-size="12" fill="#8a8f9c">b/c</text><text x="105.0" y="178.3" font-size="13" fill="#c2570c">inclinação t = b/(a+c)</text></svg><figcaption style="font-size:.9rem;color:#6b7080">Parametrização racional do círculo: a reta de inclinação t pelo ponto (−1, 0).</figcaption></figure>

A reflexão $$H$$ também tem um significado plano. Como $$Hv=v-k(1,1,1)$$, o ponto correspondente a $$Hv$$ está na reta que liga o ponto de $$v$$ a $$U=(1,1)$$. Portanto $$H$$ age no círculo como a **segunda interseção** da reta que passa por $$U$$. Os filhos de $$P$$ se obtêm refletindo $$P$$ nos eixos e na origem, e depois projetando a partir de $$U$$.

<figure style="margin:1.5rem 0;text-align:center"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 290" role="img" aria-label="Os três ramos no círculo" font-family="Inter,Helvetica,Arial,sans-serif" style="width:100%;max-width:340px;height:auto"><line x1="40" y1="230" x2="252.8" y2="230" stroke="#8a8f9c"/><line x1="40" y1="230" x2="40" y2="17.19999999999999" stroke="#8a8f9c"/><path d="M230.0,230.0 L230.0,228.0 L230.0,225.9 L229.9,223.9 L229.8,221.9 L229.7,219.8 L229.6,217.8 L229.5,215.7 L229.3,213.7 L229.1,211.7 L228.9,209.7 L228.7,207.6 L228.4,205.6 L228.2,203.6 L227.9,201.6 L227.5,199.6 L227.2,197.6 L226.9,195.5 L226.5,193.5 L226.1,191.6 L225.6,189.6 L225.2,187.6 L224.7,185.6 L224.2,183.6 L223.7,181.6 L223.2,179.7 L222.7,177.7 L222.1,175.7 L221.5,173.8 L220.9,171.9 L220.2,169.9 L219.6,168.0 L218.9,166.1 L218.2,164.1 L217.5,162.2 L216.8,160.3 L216.0,158.4 L215.2,156.6 L214.4,154.7 L213.6,152.8 L212.8,151.0 L211.9,149.1 L211.0,147.3 L210.2,145.4 L209.2,143.6 L208.3,141.8 L207.3,140.0 L206.4,138.2 L205.4,136.5 L204.4,134.7 L203.3,132.9 L202.3,131.2 L201.2,129.4 L200.1,127.7 L199.0,126.0 L197.9,124.3 L196.7,122.6 L195.6,120.9 L194.4,119.3 L193.2,117.6 L192.0,116.0" fill="none" stroke="#6d4aa8" stroke-width="4" stroke-linecap="round"/><path d="M192.0,116.0 L191.5,115.3 L190.9,114.6 L190.4,113.9 L189.8,113.1 L189.3,112.4 L188.7,111.7 L188.1,111.0 L187.6,110.3 L187.0,109.6 L186.4,108.9 L185.9,108.2 L185.3,107.6 L184.7,106.9 L184.1,106.2 L183.5,105.5 L182.9,104.8 L182.4,104.2 L181.8,103.5 L181.2,102.8 L180.6,102.2 L179.9,101.5 L179.3,100.8 L178.7,100.2 L178.1,99.5 L177.5,98.9 L176.9,98.2 L176.2,97.6 L175.6,96.9 L175.0,96.3 L174.4,95.6 L173.7,95.0 L173.1,94.4 L172.4,93.8 L171.8,93.1 L171.1,92.5 L170.5,91.9 L169.8,91.3 L169.2,90.7 L168.5,90.1 L167.8,89.4 L167.2,88.8 L166.5,88.2 L165.8,87.6 L165.2,87.1 L164.5,86.5 L163.8,85.9 L163.1,85.3 L162.4,84.7 L161.8,84.1 L161.1,83.6 L160.4,83.0 L159.7,82.4 L159.0,81.9 L158.3,81.3 L157.6,80.7 L156.9,80.2 L156.1,79.6 L155.4,79.1 L154.7,78.5 L154.0,78.0" fill="none" stroke="#c2570c" stroke-width="4" stroke-linecap="round"/><path d="M154.0,78.0 L152.4,76.8 L150.7,75.6 L149.1,74.4 L147.4,73.3 L145.7,72.1 L144.0,71.0 L142.3,69.9 L140.6,68.8 L138.8,67.7 L137.1,66.7 L135.3,65.6 L133.5,64.6 L131.8,63.6 L130.0,62.7 L128.2,61.7 L126.4,60.8 L124.6,59.8 L122.7,59.0 L120.9,58.1 L119.0,57.2 L117.2,56.4 L115.3,55.6 L113.4,54.8 L111.6,54.0 L109.7,53.2 L107.8,52.5 L105.9,51.8 L103.9,51.1 L102.0,50.4 L100.1,49.8 L98.1,49.1 L96.2,48.5 L94.3,47.9 L92.3,47.3 L90.3,46.8 L88.4,46.3 L86.4,45.8 L84.4,45.3 L82.4,44.8 L80.4,44.4 L78.4,43.9 L76.5,43.5 L74.5,43.1 L72.4,42.8 L70.4,42.5 L68.4,42.1 L66.4,41.8 L64.4,41.6 L62.4,41.3 L60.3,41.1 L58.3,40.9 L56.3,40.7 L54.3,40.5 L52.2,40.4 L50.2,40.3 L48.1,40.2 L46.1,40.1 L44.1,40.0 L42.0,40.0 L40.0,40.0" fill="none" stroke="#1f7a5c" stroke-width="4" stroke-linecap="round"/><circle cx="230" cy="40" r="4.5" fill="#1f2430"/><text x="216" y="31" font-size="13" fill="#1f2430">U = (1, 1)</text><circle cx="154.0" cy="78.0" r="4.5" fill="#1f2430"/><circle cx="113.07692307692308" cy="54.61538461538461" r="4.5" fill="#1f7a5c"/><circle cx="177.58620689655172" cy="98.9655172413793" r="4.5" fill="#c2570c"/><circle cx="207.64705882352942" cy="140.58823529411765" r="4.5" fill="#6d4aa8"/><line x1="230" y1="40" x2="113.07692307692308" y2="54.61538461538461" stroke="#8a8f9c" stroke-dasharray="4 3"/><text x="162.0" y="74.0" font-size="12" fill="#1f2430">(3/5, 4/5)</text><text x="200.0" y="108.0" font-size="12" fill="#1f2430">(4/5, 3/5)</text><circle cx="192.0" cy="116.0" r="4.5" fill="#1f2430"/><text x="62.8" y="93.2" font-size="14" fill="#1f7a5c">ramo A</text><text x="116.0" y="140.7" font-size="14" fill="#c2570c">ramo B</text><text x="157.8" y="197.7" font-size="14" fill="#6d4aa8">ramo C</text></svg><figcaption style="font-size:.9rem;color:#6b7080">Os três ramos no primeiro quadrante do círculo, separados pelos pontos (3/5, 4/5) e (4/5, 3/5).</figcaption></figure>

Os pontos $$(3/5,4/5)$$ e $$(4/5,3/5)$$ dividem o quarto de círculo em três arcos. Pela tabela do Teorema 2, cada arco contém um dos três ramos, e a árvore subdivide o arco indefinidamente.

No parâmetro $$t=b/(a+c)=n/m$$ a mesma estrutura fica muito simples. A raiz é $$t=1/2$$, e os três filhos são

$$t_A=\frac{1}{2-t},\qquad t_B=\frac{1}{2+t},\qquad t_C=\frac{t}{1+2t}.$$

Eles ficam nos intervalos $$(1/2,1)$$, $$(1/3,1/2)$$ e $$(0,1/3)$$. Em termos dos parâmetros de Euclides, $$(m,n)$$ passa a $$(2m-n,\,m)$$, $$(2m+n,\,m)$$ e $$(m+2n,\,n)$$. Assim a árvore de Berggren é também uma árvore dos racionais de $$(0,1)$$ cujos numerador e denominador têm paridades opostas, parente próxima das árvores de Stern–Brocot e Calkin–Wilf.

## Os três ramos

<figure style="margin:1.5rem 0;text-align:center"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 830 300" role="img" aria-label="A árvore de Berggren até o segundo nível" font-family="Inter,Helvetica,Arial,sans-serif" style="width:100%;height:auto"><line x1="415.0" y1="70" x2="145.0" y2="110" stroke="#1f7a5c" stroke-width="1.5"/><text x="288.0" y="90.0" font-size="13" fill="#1f7a5c" font-weight="600">A</text><line x1="145.0" y1="192" x2="57.0" y2="226" stroke="#1f7a5c" stroke-width="1.2"/><line x1="145.0" y1="192" x2="145.0" y2="226" stroke="#c2570c" stroke-width="1.2"/><line x1="145.0" y1="192" x2="233.0" y2="226" stroke="#6d4aa8" stroke-width="1.2"/><line x1="415.0" y1="70" x2="415.0" y2="110" stroke="#c2570c" stroke-width="1.5"/><text x="425.0" y="90.0" font-size="13" fill="#c2570c" font-weight="600">B</text><line x1="415.0" y1="192" x2="327.0" y2="226" stroke="#1f7a5c" stroke-width="1.2"/><line x1="415.0" y1="192" x2="415.0" y2="226" stroke="#c2570c" stroke-width="1.2"/><line x1="415.0" y1="192" x2="503.0" y2="226" stroke="#6d4aa8" stroke-width="1.2"/><line x1="415.0" y1="70" x2="685.0" y2="110" stroke="#6d4aa8" stroke-width="1.5"/><text x="558.0" y="90.0" font-size="13" fill="#6d4aa8" font-weight="600">C</text><line x1="685.0" y1="192" x2="597.0" y2="226" stroke="#1f7a5c" stroke-width="1.2"/><line x1="685.0" y1="192" x2="685.0" y2="226" stroke="#c2570c" stroke-width="1.2"/><line x1="685.0" y1="192" x2="773.0" y2="226" stroke="#6d4aa8" stroke-width="1.2"/><path d="M401.2,58.4 L428.8,58.4 L401.2,21.6 Z" fill="#1f2430" fill-opacity=".22" stroke="#1f2430" stroke-width="1.3"/><text x="457.0" y="44" font-size="12" fill="#1f2430">(3, 4, 5)</text><path d="M136.2,161.2 L153.8,161.2 L136.2,118.8 Z" fill="#1f7a5c" fill-opacity=".22" stroke="#1f7a5c" stroke-width="1.3"/><text x="145.0" y="180" font-size="12" text-anchor="middle" fill="#1f2430">(5, 12, 13)</text><path d="M52.2,266.3 L61.8,266.3 L52.2,233.7 Z" fill="#1f7a5c" fill-opacity=".22" stroke="#1f7a5c" stroke-width="1.3"/><text x="57.0" y="280" font-size="10.5" text-anchor="middle" fill="#1f2430">(7, 24, 25)</text><path d="M132.2,261.2 L157.8,261.2 L132.2,238.8 Z" fill="#c2570c" fill-opacity=".22" stroke="#c2570c" stroke-width="1.3"/><text x="145.0" y="280" font-size="10.5" text-anchor="middle" fill="#1f2430">(55, 48, 73)</text><path d="M218.6,259.0 L247.4,259.0 L218.6,241.0 Z" fill="#6d4aa8" fill-opacity=".22" stroke="#6d4aa8" stroke-width="1.3"/><text x="233.0" y="280" font-size="10.5" text-anchor="middle" fill="#1f2430">(45, 28, 53)</text><path d="M398.3,155.9 L431.7,155.9 L398.3,124.1 Z" fill="#c2570c" fill-opacity=".22" stroke="#c2570c" stroke-width="1.3"/><text x="415.0" y="180" font-size="12" text-anchor="middle" fill="#1f2430">(21, 20, 29)</text><path d="M319.6,265.3 L334.4,265.3 L319.6,234.7 Z" fill="#1f7a5c" fill-opacity=".22" stroke="#1f7a5c" stroke-width="1.3"/><text x="327.0" y="280" font-size="10.5" text-anchor="middle" fill="#1f2430">(39, 80, 89)</text><path d="M403.0,262.1 L427.0,262.1 L403.0,237.9 Z" fill="#c2570c" fill-opacity=".22" stroke="#c2570c" stroke-width="1.3"/><text x="415.0" y="280" font-size="10.5" text-anchor="middle" fill="#1f2430">(119, 120, 169)</text><path d="M487.6,257.2 L518.4,257.2 L487.6,242.8 Z" fill="#6d4aa8" fill-opacity=".22" stroke="#6d4aa8" stroke-width="1.3"/><text x="503.0" y="280" font-size="10.5" text-anchor="middle" fill="#1f2430">(77, 36, 85)</text><path d="M664.7,150.8 L705.3,150.8 L664.7,129.2 Z" fill="#6d4aa8" fill-opacity=".22" stroke="#6d4aa8" stroke-width="1.3"/><text x="685.0" y="180" font-size="12" text-anchor="middle" fill="#1f2430">(15, 8, 17)</text><path d="M588.4,264.6 L605.6,264.6 L588.4,235.4 Z" fill="#1f7a5c" fill-opacity=".22" stroke="#1f7a5c" stroke-width="1.3"/><text x="597.0" y="280" font-size="10.5" text-anchor="middle" fill="#1f2430">(33, 56, 65)</text><path d="M673.6,262.6 L696.4,262.6 L673.6,237.4 Z" fill="#c2570c" fill-opacity=".22" stroke="#c2570c" stroke-width="1.3"/><text x="685.0" y="280" font-size="10.5" text-anchor="middle" fill="#1f2430">(65, 72, 97)</text><path d="M756.9,255.5 L789.1,255.5 L756.9,244.5 Z" fill="#6d4aa8" fill-opacity=".22" stroke="#6d4aa8" stroke-width="1.3"/><text x="773.0" y="280" font-size="10.5" text-anchor="middle" fill="#1f2430">(35, 12, 37)</text></svg><figcaption style="font-size:.9rem;color:#6b7080">A árvore até o segundo nível, com triângulos desenhados em escala de forma.</figcaption></figure>

Repetir uma mesma matriz a partir da raiz produz famílias clássicas. Cada uma se explica por um invariante, verificado diretamente nas linhas da matriz.

| Ramo | Invariante | Termos | Parâmetros $$(m,n)$$ |
|:--:|:--:|:--:|:--:|
| A | $$c-b=1$$ | (3,4,5), (5,12,13), (7,24,25) | $$(k+1,k)$$ |
| B | catetos diferem em 1 | (3,4,5), (21,20,29), (119,120,169) | números de Pell consecutivos |
| C | $$c-a=2$$ | (3,4,5), (15,8,17), (35,12,37) | $$(2k,1)$$ |

A matriz $$A$$ preserva $$c-b$$, a matriz $$C$$ preserva $$c-a$$, e a matriz $$B$$ troca o sinal de $$a-b$$. No ramo B, as hipotenusas 5, 29, 169, … são números de Pell, os mesmos que aparecem num ramo da árvore de Markov.

O Teorema 2 tem ainda uma leitura algébrica. O monoide gerado por $$A$$, $$B$$ e $$C$$ é livre, e a aplicação $$M\mapsto M(3,4,5)$$ é uma bijeção dele sobre as ternas primitivas com cateto ímpar primeiro. No nível $$k$$ da árvore há exatamente $$3^k$$ ternas.

## Referências

- B. Berggren, *Pytagoreiska trianglar*, Tidskrift för Elementär Matematik, Fysik och Kemi 17 (1934), 129–139.
- F. J. M. Barning, relatório em holandês sobre triângulos pitagóricos e matrizes unimodulares, Mathematisch Centrum, Amsterdam, ZW-011 (1963).
- A. Hall, *Genealogy of Pythagorean Triads*, The Mathematical Gazette 54 (1970), 377–379.
- R. C. Alperin, *The Modular Tree of Pythagoras*, American Mathematical Monthly 112 (2005), 807–816.
- K. Conrad, [*Pythagorean descent*](https://kconrad.math.uconn.edu/blurbs/linmultialg/descentPythag.pdf).
- [Plimpton 322](https://en.wikipedia.org/wiki/Plimpton_322), Wikipedia.
