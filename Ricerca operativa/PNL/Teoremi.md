# 1) Teorema di Fermat
$$f:\mathbb{R}^n \to \mathbb{R},~~f\in C'$$
$\overline{x}$ è **minimo locale** $\implies \nabla f(\overline{x})=0$.

# 2) Teorema

Se le due derivate vengono considerate scisse, ossia:$$f:\mathbb{R}^n \to \mathbb{R},~~f\in C' \\ Sia~~ \overline{x}:\nabla f(\overline{x})=0$$
1) $\overline{x}~~minimo~locale \implies Hf(\overline{x})\geq 0$
   Ossia la matrice Hessiana è **semi-definita positiva** $\iff$  $A \geq 0  \to <Ax,x> \geq 0~~\forall x$ 
   ==Nota:== E' da tenere a mente che l'Hessiana è la matrice delle derivate seconde e perciò:$$H_f={\begin{pmatrix}
   \frac{\delta^2f}{\delta x_1}&\frac{\delta^2f}{\delta x_1\delta x_2} \\ \frac{\delta^2f}{\delta x_1\delta x_2}&
   \frac{\delta^2f}{\delta x_2}
   \end{pmatrix}}$$ Per il **teorema di Shwartz**  il secondo e il terzo termine sono uguali $\implies$ La matrice **è simmetrica**.
2) Se $H_f(\overline{x})>0 \implies \overline{x}$ minimo locale
3) $\overline{x} \implies H_{f}(\overline{x})\leq 0$
4) $H_{f}(\overline{x})<0 \implies \overline{x}$ massimo locale

# 3) Teorema
$f \in C^2, f$ è convessa $\iff H_f \geq 0$ 

# 4) I° teorema della PN

1) $f:\mathbb{R}^n \to \mathbb{R}$ convessa
   se $\nabla f(x^*)=0$ allora $x^*$ è **minimo globale** (se esiste)
   ==🔴Nota:== Queste funzioni non hanno massimi, nè locali, nè tantomeno globali,
   ==🔴Nota:== La funzione esponenziale è convessa ma **non ha minimo**.
2) Supponiamo che f sia **concava** .$$f \in C^2 \to f~concava \iff H_{f}\leq 0$$
   Se $\nabla f(x^*)=0$ allora $x^*$ è massimo globale.
   
   ==Nota:== Gli algoritmi solitamente convergono a minimi locali ma non a minimi globali (tranne dove non ci sono minimi locali).


# 5) Teorema per le coercive

Se f **coerciva** e **continua** $\implies$ f ha minimo Globale

# 6) Teorema bis per le anticoercive

se f **anticoerciva** e **continua** $\implies$ f ha  massimo globale

# 7) Teorema di convergenza

Supponiamo che f sia **anticoerciva** (ossia che il massimo globale $\exists$) e **concava**(da [[#6) Teorema bis per le anticoercive]], $\exists$ il limite e rappresenta il massimo globale).
Allora {$x^k$}  massimo globale. 
Con **ricerca esatta** ha almeno un punto di accumulazione e ogni punto di accumulazione è massimo locale.$$x^k \to \overline{x} \\ \\ \overline{x}\to massimo~locale$$
# 8) Teorema di Lagrange-Karash-Kuhm-Tucker (LKKT)
## Orale:
Se la forma duale complementare è ammissibile , allora abbiamo un caso **non degenere** , la condizione diventa **sia sufficiente che necessaria** e abbiamo a che fare con **un teorema di caratterizzazione.**

## Problema: $$\begin{cases}
min ~~f(x) \\ g(x)\leq0 \\
h(x)=0
\end{cases}$$
I vincoli restituiscono entrambi 0.

## Enunciato:
Sia $\overline{x}$ minimo locale e supponiamo:
1) Che i vincoli siano "qualificati". 
   Allora $\overline{\lambda} \in \mathbb{R}^m,\overline{\lambda}\geq0,\exists ~ \overline{\mu} \in \mathbb{R}^p$ tale che:
![[Condizione necessaria.png]]

m+n+p equazioni $\to$ Sistema quadrato $\to (m+n+p)*(m+n+p)$
m+n+p incognite


Se risultano 0 soluzioni $\implies \nexists$ minimo $\to$ non è possibile **se il dominio è compatto**

2) Sia $\overline{x} \in D$ massimo locale e che i vincoli siano qualificati,
   Allora $\exists ~ \overline{lambda} \in \mathbb{R}^m, \overline{\lambda}\leq 0, \exists~\overline{\mu} \in \mathbb{R}^p$ tale che :
   ![[condizioni 2.png]]
   Tendenzialmente deve avere **minimo 2 soluzioni.**
   
   
Supponiamo che il sistema sia stato risolto e che sia risultata questa soluzione:
(5, -2, -3, 1) $\to$ è **un punto stazionario**
$(\overline{x_{1}},\overline{x_{2}},\overline{\lambda}_{1},\overline{\lambda}_{2})$
I vincoli di $\lambda$ sono **vincoli di disuguaglianza**.

## E se avessi avuto (5, -2, 3, 1)?
Non è **sicuramente un massimo locale** $\to$ Perchè i moltiplicatori ( i vincoli con $\lambda$) devono essere entrambi negativi

Algoritmo $\implies$ Ho **una singola soluzione del sistema.**

con **(6,1,0,0)** non si potrebbe definire facilmente,
cons (6,1,4,-3) sappiamo che **sicuramente non è un massimo , nè locale nè globale**.

## 9) Teorema 2 :
Sia (P) convesso 
Sia ($\overline{x},\overline{\lambda},\overline{\mu}$) soluzione di LKKT  $\to$ (P)=$\begin{cases}min ~f(x) \\ g(x)\leq 0 \\ h(x)=0\end{cases}$
Se $\lambda\geq0$ allora $\overline{x}$ è minimo globlae

## 10) Teorema 3: 
Se almeno uno dei vertici è un minimo , esso è il minimo globale.


$\overline{x}$ risolve LKKT con $\overline{\lambda}\geq0 \iff \overline{x}$ minimo globale $\to$ ma solo se il minimo $\exists$ 

# 11) Teorema 4 

Sia $(x^*,\lambda^*,\mu^*)$ soluzione di [[#8) Teorema di Lagrange-Karash-Kuhm-Tucker (LKKT)|LKKT]] , ossia che : 
1) LKKT $\to$ Condizioni necessarie di I° ordine
2) Condizione sufficiente del I° ordine 
3) max convesse sui poliedri 
4) $H_f$ condizione necessaria II° ordine
5) Condizioni sufficienti II° ordine.

Allora:

1) Se $x^*$ è minimo locale, allora $H_{x x}L(x^*,\lambda^+,\mu^+)$ è **semi-definita positiva** (necessariamente e **solo sul cono critico**) su $C(x^*,\lambda^*,\mu^*)$
2) Se $H_{x x}L(x^*,\lambda^*,\mu^*)$ è definita positivamente (basta sul cono critico , ma può essere applicato a tutto il problema ) su $C(x^*,\lambda^*,\mu^*)$ allora $\overline{x}$ è minimo locale.
## Schema del teorema 4
![[Schema teorema 4.png]]
   
**A che serve questo teorema?** 
E' uno strumento per dirimere se **un punto stazionario è minimo locale, massimo locale o sella**.

# 12) Teorema (PL)
$x^k \to x^*$ e $x^*$ è stazionario .
Dalla prima condizione **ho la certezza che $x^k$ converga** , dalla seconda che $x^*$:
- Si accumuli
- Abbia limite
  
==🔴Nota:== Gli algoritmi (nei problemi non vincolati) trovano **punti che annullano il gradiente**.
Nei problemi vincolati soluzioni [[#8) Teorema di Lagrange-Karash-Kuhm-Tucker (LKKT)|LKKT]] ( o punti che **annullano l'hessiana**).

1.1) Se f concava, allora $x^*$ è massimo globale
2) Come possiamo trovare $argmax_{t \in [0,1]} \varphi(t) (con~t \geq 0)$ ? E il $max_{t \in[0,1]} \varphi(t)$?
   
   E' possibile sfruttare due metodi, che "trovano"  gli zeri di una funzione, partendo dal presupposto che $f(x)~concava\implies\varphi(t)~concava$:
	   1) Il metodo di bisezione 
	   2) Il metodo di Newton:
	      $x^{k+1}=x^k-\frac{g(x^*)}{g'(x^k)}$ con $g'(x) \neq 0$

# 13) Teorema

La proiezione di un vettore c sulla varietà definita da M è: $$(I-M^T(M*M^T)^{-1}Mv)$$$$x^{k+1}=x^k+t_{k}d^k$$Definito da:$$H=\begin{cases}
I & se~M=\emptyset  \\ 
I-M^T(M*M^T)^{-1}& se~M\neq 0
\end{cases} \to I-M^T(M*M^T)^{-1}M$$ Che è una matrice **sempre invertibile** perché di **rango massimo** .

determina la scelta di $d^k=H\nabla f(x^*)$ .

# 14) Teorema della convergenza
1) $x^k \to x^*$ e $x^*$ è un punto stazionario.
   ==🔴Nota:== Non potrai mai essere un minimo , nè locale, nè tantomeno globale, poichè questo teorema rappresenta un **fronte di salita** .
2) Se f converge, $x^*$ è massimo globale.
   

# 15) Teorema
1) I punti di accumulazione $\{x^k\}$ sono stazionari 
2) Se f è convessa $x^k \to x^*$ 
   
# 16) Teorema per l'uso del metodo di Newton 
## Teorema :
f convessa $\to x^*$ è **minimo globale**

## Ipotesi : 
$$\begin{cases}
x^0 & \text{deve essere vicino a } x^* \\ H_{f(x^*)>0} &\to \text{è semi-definita positiva, per cui il fronte non deve essere piatto e per cui non può avere come autovalore 0}
\end{cases}$$

==🔴Nota:== Questo metodo non funziona **per qualsiasi** punto iniziale 