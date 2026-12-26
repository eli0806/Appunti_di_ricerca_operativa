
# Utilità del gradiente nel [[PNL/Teoremi#1) Teorema di Fermat|teorema di Fermat]]

Porre $\nabla f (\overline{x})=0$ che corrisponde a $\begin{cases}\frac{\delta f}{\delta x_{1}}(\overline{x})=0 \\ \dots \\ \frac{\delta f}{\delta x_{2}}(\overline{x})=0\end{cases}$ è **assolutamente necessario** ma **non sufficiente** al fine di trovare il minimo locale. 
Lavoriamo con un sistema non lineare a n equazioni in n incognite, le cui soluzioni prendono il nome di **punti stazionari** .

# A che cosa serve e come si utilizza il [[PNL/Teoremi#2) Secondo teorema della PNL|secondo teorema della PNL]]?

![[Utilità del secondo teorema della PNL.png]]

Consideriamo : $$\det(A-\lambda I)=0 $$ dove $\lambda$ autovalore. $$\implies \begin{pmatrix}
2&1\\ 1&5 
\end{pmatrix} \to \begin{pmatrix}  2-\lambda&1\\ 1&5-\lambda\end{pmatrix}$$Allora il determinante:$$det=(2-\lambda)(5-\lambda)-1=0 \\ \\ \frac{\lambda=7 \pm \sqrt{13}}{2} $$

Nonostante tutto **è possibile ricadere nel caso in cui tutti gli autovalori sono nulli.**

Se dovessimo avere **autovalori di segno diverso**$\to$ Il punto stazionario è **un punto di sella**.

# Conetto di restrizione 

Considerando una funzione, è possibile restringerla lungo un dominio ben specifico. Ad esempio , con l'equazione non lineare $x_{1}^2+x_{1}x_{2}-x_{2}^2$ , possiamo considerare la restrizione:$$\begin{cases}
x_1=1+1t \\ x_2=1+0t
\end{cases}$$Dove i primi termini determinano **il punto in cui è situata la semiretta** (o meglio la sua origine) e i secondi(quelli in funzione di t ), **la direzione puntata dalla semiretta**.


Sostituiamo la restrizione nell'equazione precedentemente definita:$$(1+t)^2+(1+t)-1=t^2+2t+1+t=t^2+3t+1$$
Da ciò:
- Se f ha minimo assoluto $\implies$ Le sue restrizioni hanno minimo assoluto 
- se f ha massimo assoluto $\implies$ Le sue restrizioni hanno massimo assoluto

Se usassi ad esempio la parametrizzazione $\begin{cases}x_{1}=0\\ x_{2}=t\end{cases}$ la funzione **non avrebbe minimo**.

Generalizzando, una restrizione è definita così:$$\begin{cases}
x_1=a+bt \\ x_2=c+dt
\end{cases}$$
==🔵Osservazione:== $A \subset B \subset \mathbb{R}^n$ , se $f:A \to \mathbb{R}$ (la restrizione) è **illimitata inferiormente** allora $f:B\to \mathbb{R}^n$ è illimitata inferiormente.

A è **una semiretta** mentre $B=\mathbb{R}^2$ .


# Funzioni importanti nella PNL

## Le funzioni quadaratiche 

Le funzioni quadratiche sono **polinomi di II° grado** , e hanno la forma:$$f(x)=\frac{1}{2}x^T(Qx)+C^Tx$$con$$Q~~n*n \\ \\ C~~n$$
Q corrisponde alla **parte quadratica**, mentre C **alla parte lineare**.

Su matlab vengono risolte esattamente secondo questo formato con il comando **quadprog**: 

quadprog(Q , C, A, b, Aeq, beq, LB,UB) e trova: $$\begin{cases}
min~~\frac{1}{2}xQx+Cx \\ Ax\leq b \\ Aeq=beq \\ LB\leq x \leq UB
\end{cases}$$
==🔴Nota:== Purtroppo **non c'è corrispondenza buonivoca** tra le matrici e la forma quadratica.

Forma quadratica $\to$ Infinite matrici 
Matrice $\to$ Una e una sola forma quadratica $\to$ E' inoltre la matrice simmetrica.

# [[PNL/Definizioni#1) Funzione convessa|Le funzioni convesse e concave]] e [[PNL/Teoremi#4) I° teorema della PN|i loro teoremi]]

## Le funzioni coercive e anticoercive:

### Coercive:
Una funzione si dice **coerciva** se vale $$\lim_{ ||x|| \to \infty } f(x)=+\infty $$ossia "se la funzione va a $+\infty$ dapperutto " (in tutte le direzioni del piano ).
Insomme se le componenti vanno a + o - infinito.

Abbiamo di nuovo a che fare con le [[#Conetto di restrizione|restrizioni]].

Aggiungiamo che una restrizione è **un'equazione parametrica** di :
1) segmenti
2) semirette $\to$ La più usata negli algoritmi
3) rette
   
e che quindi consiste nel **combinare una funzione ad un sottinsieme di $\mathbb{R}^n$ .

[[PNL/Teoremi#5) Teorema per le coercive|Teorema per le coercive]]
### Anticoercive:
- f è coerciva
  $$\lim_{ ||x|| \to \infty } f(x)=-\infty $$
[[PNL/Teoremi#6) Teorema bis per le anticoercive | Teorema bis per le anticoercive]]

## Come si definisce una funzione che genera una retta?
Una funzione che genera una retta è **sia convessa che concava** , ma sicuramente **non è coerciva** , 
essendo le equazioni lineari un sottoinsieme di quelle quadratiche.

## In una variabile, chi sono le quadratiche?

Solo le parabole.

## E in $\mathbb{R}^2$ ?

Ci sono tantissime possibilità.


# Cos'è una direzione di salita (rispetto a $x^k$) ?
$d^k$ si dice **di salita**
- Se $\exists~~\overline{t}\geq 0 : \forall~~t^k\in[0,t]$
- localmente
per :
f in $x^k$ se $f(x^k)+ t_kd^k>f(x^k)$ 

Ogni volta **miglioro anche di poco la soluzione**.

==🔴Nota:== Vale per tutte le funzioni ad eccezione delle concave/convesse.


# Dato un fronte di salita, siamo in grado di determinare una direzione in cui la funzione obbiettivo cresce?
![[fronte di salita.png]]

$\varphi(t) \triangleq f(x^k +td^k)$   $t\geq 0$

$t^r \to x^k +td^k \to^f f(x^k+td^k) \\ \varphi:\mathbb{R}\to \mathbb{R} \\ \\ \mathbb{R}_{r} \to \mathbb{R}^n \to \mathbb{R}$

Faccio la derivata della composta $(f \circ g)'=f'(g)g'$:$$\varphi'(t)=\nabla f(x^k+td^k)*dk$$
==🔴Nota:== Non è detto che una funzione differenziabile sia anche continua.

Vogliamo che $\varphi'(0)=\nabla f(x^k)d^k$  sia positiva poichè:
- >0 $\implies$ Fronte di salita
- <0 $\implies$ Fronte di discesa
- ...=0? $\implies$ E' ortogonale al gradiente.

# ([[PNL/Teoremi#7) Teorema di convergenza|Teorema di convergenza]]) Come si fa a vedere che una successione sta convergendo ad un punto?

Distanza di iterate successive: $$||x^{k+1} -x^k|| \leq 10^{-6} \\ STOP_~~\overline{x}=x^{k+1}$$Dunque si accumula $x^k$ , là dove c'è il massimo. 
Posso tassellare il mio dominio e scegliere un punto iniziale **sempre diverso.**

# Consideriamo i domini per i problemi di $\begin{cases}min~~f(x) \\ x \in D\end{cases}$
Domini di $\mathbb{R}^n (D \subseteq \mathbb{R}^n)$
Ci interessa sapere se sono:
- Chiusi
- Convessi 
- limitati 
- qualificati ( dalla costraint qualification)

Studiamo domini così:

$D=\{x \in \mathbb{R}^n, g_{1}(x)\leq 0,\dots,g_{n}(x),h_{1}(x)=0,\dots,h_{p}(x)=0\} \triangleq \{x\in \mathbb{R}^m: g(x)\leq 0, h(x)\leq 0 \}$

Dove **l'insieme delle funzioni g rappresenta l'insieme delle uguaglianze** , mentre **l'insieme delle funzioni h, quello delle disuguaglianze**.$$g_{1}: \mathbb{R} \to \mathbb{R}^n (i) ~~~h_{ij}:\mathbb{R}^n \to \mathbb{R} ~~con~(i=1,\dots,m) ~e~(j=1,\dots,p)$$
$P=\{Ax \leq b\}~~p?$ $$Ax\leq b \begin{cases}
A_1x <=b_1 \to g_1(x)=A_1x-b_1\leq 0 \\
A_mx\leq b_m
\end{cases}$$Insomma abbiamo **n funzioni in m variabili**.
$h(x)=(h_1(x),\dots,h_p(x))$ 
==Nota:== Posso avere **un numero qualsiasi di vincoli**, non vale lo stesso però con le variabili, altrimenti non sarebbero diseganbili.

Esempio:$$g_{1}(x)=g_{1}(x_{1},x_{2})=x_{1}^2+x_{2}^2-y\leq 0 \\ g_{2}(x_{1},x_{2})=x_{1}\leq 0 \\
g(x)=(g_1(x),g_2(x))$$![[Dominio non lineare chiuso e convesso.png]]

## E se avessi aggiunto un II° vincolo $h_1(x_1,x_2)=x_2-2$?

Sicuramente il dominio si sarebbe ristretto a 

$If:f,g,h \in C^2$ 

==🔴Nota:== E' assolutamente necessario che il bordo ci sia $\implies$ Presenza del minimo assoluto 
==🔴Nota:== Esistono pochissimi vincoli coil minore stretto (<) in ricerca operativa. 

Quindi , se:
- un domino è limitato  e chiuso $\to$ Per Weierstrass il minimo $\exists$
- un domino è convesso $\to$ E' ottimale se il minimo c'è , ma è comunque possibile ricavarlo

# Come si fa a vedere se una funzione ha domino convesso ? 

==🔵Osservazione:== Se le $g(x)$ sono **tutte convesse** e le $h_j(x)$ sono **tutte lineari** (affine), allora D è convesso.
Consideriamo la funzione$$g_{1}(x_{1},x_{2})=5-x_1^2 -x{2}^2 \leq 0$$
Il lato destro della disequazione indica **la parte esterna** della figura.
Considero il vincolo $x^2_2$ come =0.

![[Dominio 1.png]]

Altro esempio avviene studiando una funzione che **divide il piano in due parti**:$$\begin{cases}
g_1(x_1,x_2)=x_1-x_2^2\leq 0 \\
g_2(x_1,x_2)=x_1-6
\end{cases} \\ \\ \nabla g_1=1-2x_2 \\ H_{g_{1}}=\begin{pmatrix} 0& 0 \\ 0& -1 \end{pmatrix}$$
==🔴Nota:== La funzione **non è convessa** , ma **non posso dedurre che non è convesso il dominio**.![[Immagini/Dominio 2.png]]

![[dominio 2 1.png]]

# E invece che significa qualificato ? 

**Vincoli qualificati:** un vincolo si dice qualificato (Q)  se una delle seguenti condizioni è verificata:
1) g, h lineari 
2) g convesse, h lineari $\exists ~\overline{x}$    $g(x)<0$ (Q. di Slater)
3) I gradienti dei vincoli **attivi** sono **linearmente indipendenti** . m ogni $\overline{x}\in D$ (Q. di Morgan)

==Nota:== Un vincolo si definisce **attivo** su $\overline{x}$ quando vale con l'uguaglianza.
==Nota:== I vincoli in h **sono sempre attivi**

# Introduzione all'idea della funzione obbiettivo: 
$$min (max) \\ f(x_{1}) \\ g(x_{1},x_{{2}})=x_{2}-x_{1}^3\\ g(x_{1},x_{{2}})=-x_{2}$$(è la risoluzione geometrica di un problema di PNL).

# Divisione tra condizioni sufficienti e necessarie per la determinazione dei minimi e dei massimi nei problemi di PNL

## Condizione sufficiente
La condizione sufficiente $$\begin{cases}
\nabla f(\overline{x})=0 \\
H_f(\overline{x})>0
\end{cases}$$ la possiamo considerare come "un test", infatti **può essere inverificabile**

## Condizione necessaria
La condizione necessaria$$\nabla f(\overline{x})=0$$ viene usata **nei problemi vincolati** e trovata **attraverso algoritmi**

# ==🔴Nota:== Non serve a niente calcolare l'hessiana dei punti sul bordo di un dominio
# Insieme LKKT 
![[Insieme LKKT.png]]

# Schema riassuntivo per la risoluzione dei problemi di ottimizzazione
![[Schema di risoluzione dei problemi.png]]
# Ripassando:

$min~~f:\mathbb{R}^m\to\mathbb{R}$ 
1) f convessa?          $\nabla f(\overline{x})=0 \iff \overline{x}$ è minimo globale, condizione necessaria
2) $\nabla f(\overline{x})$?                 $\nabla f(\overline{x})=0$     condizione necessaria  per il **minimo locale**
3) $H:f(\overline{x})$?              $H_f(\overline{x}) \geq0$     condizione necessariaper **il minimo locale** ,                                                              $Hf(\overline{x}$ )>0 condizione sufficiente per il **minimo locale**
   
Se invece:
$max ~f:\mathbb{R}^m \to \mathbb{R}$

4) f convessa? $\nabla f(\overline{x})=0 \iff$ massimo globale 
5) $\nabla f(\overline{x})$? $\nabla f(\overline{x})=0$ condizione necessaria per massimo locale
6) $H:f(\overline{x})$?              $H_f(\overline{x}) \leq0$     condizione necessariaper **il minimo locale** ,                                                              $Hf(\overline{x} )<0$condizione sufficiente per il **minimo locale**
   
   
   

# Altri cenni sulla risoluzione dei problemi di PNL
 $min:\mathbb{R}^n\to\mathbb{R}$, D dominio (chiuso + qualificato), ma anche convesso e limitato ?

1) Funzione f convessa ,  dominio D convesso
2) $\nabla xL? \to \nabla xL=0$ condizione necessaria per il minimo locale (anche se più complessa)
3) $H_{xx}L$? Può essere usato Lagrange?
4) f convessa e D qualificato e limitato?

# Come si fa a vedere se un dominio è convesso?
Se $g_i$ sono convesse e le $h_j$ sono lineari, 
allora D è convesso 

Rifancendo le considerazioni: 
1) f convesso + D convesso $\implies$ Problema (P) convesso 
2) D convesso 
3) D limitato $\to -M\leq\overline{x}\leq M$
   
==Nota:== I punti con $\lambda\geq 0$ sono minimi locali/globali. (Sicuramenre ==🔴non possono essere massimi==)

## E per un problema di massimo : 
$max ~~ f:\mathbb{R}^n \to \mathbb{R}$ con D chiuso e qualificato, convesso e limitato 
1) f concavo e D concavo $\to$ Il problema è concavo , quindi $\overline{x}$ risolve LKKT con $\lambda <0 \iff \overline{x}$ è massimo globale (per il [[PNL/Teoremi#10) Teorema 3|Teorema 2 bis]]) 
2) $\nabla xL$? $\nabla xL=0$ condizione necessaria 
3) $H_{xx}L$?

==Nota:== Ogni condizione che metto in più "mi aiuta a risolvere il sistema". 
==Nota:== Se non sono capace di risolvere ci arrivo per approssimazione
==Nota:== Se una restrizione non è coerente con le altre (ad esempio una resituisce un massimo locale, mentre l'altra un minimo globale), significa che i punto stazionario in questione **è un punto di sella.**

# Le condizioni del II° ordine

Sia $(x^*,\lambda^*,\mu^*)$ è una soluzione di [[PNL/Teoremi#8) Teorema di Lagrange-Karash-Kuhm-Tucker (LKKT)|LKKT]] e $A(x^*)=\{i_{c}:g_{i}(x^*)=0\}$ i **vincoli attivi

Prendiamo in considerazione **il cono critico di** $x^*$ :$$C(x^*,\lambda^*,\mu^*)=\begin{cases}
d \in \mathbb{R}^n ~~~ \nabla_{g_i} (x^*)d \leq 0, i \in A(x^*), \lambda_{i}^*=0 \\
\nabla_{g_i} (x^*)d =0, i \in A(x^*), \lambda_{i}^*>0 \\
\nabla_{h_j} (x^*)d = 0 ~~~j=1,\dots,p
\end{cases}$$  
# Torniamo al problema basilare:

$$min~f(x) \\ x \in \mathbb{R}^n$$Tutto è iniziato dai concetti di funzioni:
- Convesse
- Quadratiche
- Coercive
  
Insomma volevamo assicurarci che il minimo esistesse.

Allora si costruiscono metodi iterativi:$$x^{k+1}=x^k+t_{k}d^k$$
Allora applico il [[PNL/Teoremi#15) Teorema|teorema]], ma abbiamo **un grande svantaggio**:$$\nabla f(x^*)d<0 \implies d^k\to \text{direzione di discesa}$$**Non esistono condizioni necessarie e sufficienti di discesa** $\implies$ Potrebbero essere problemi difficili.

La minimizzazione libera (ossia non sui bordi) è **molto più diffusa** quindi dobbiamo aggiungere informazioni al [PNL/Teoremi#15) Teorema|teorema]]

## Gradiente con ricerca esatta:
$$argmin_{t\geq 0}~f(x^k+td^k) \to T^k$$

o ancora in maniera più forte attraverso il :
## Gradiente a passo costante $\gamma$ 
==Nota:== questo metodo si può usare anche senza consocere la costante di Lipshitz (ossai scegliendo $\gamma$ e diminuendolo iterativamente)

Per il teorema di convergenza:
$x^{k+1}=x^k-\gamma\nabla f(x^k)$ 

Questo metodo però presenta un importante **problema matematico**:

### Ipotesi:
$o<\gamma<\frac{L}{2}$ dove L è la **costante di Lipshitz** di $\nabla f(x)$ 

### [[PNL/Definizioni#4) Funzione lipshitziana|Definizione]] 

## Il metodo di Newton
Il metodo di Newton è un ulteriore metodo per la scelta del passo di un algoritmo .
Esso presenta come vantaggi:
- passo più veloce del gradiente
e come svantaggi:
- la necessità di calcolare anche **l'inversa dell'Hessiana** 
- la necessità di conoscere la curvatura del gradiente
e consiste nel dire che : $$x_{k+1}=x^k-[H_{f(x^k)}]^{-1}\nabla f(x^k)$$ ossia avere il passo quando la [[PNL/Definizioni#4) Funzione lipshitziana e costante di lipschitz|costante lipshitziana]] è uguale a 1 (ricordando che la costante lipshitziana è **il massimo della derivata**).

==Nota:== Se scelgo $\gamma$ non opportuno, mi sono necessarie queste considerazioni per **ridurre il passo**

### Cosa si intende per punto vicino?
$$\exists ~\epsilon>0 ~ \text{tale che}~ \forall x^k,||x^0-x^k||<\epsilon$$ (condizione comunque insoddisfacente perchè non ci è dato sapere $\epsilon$) ed esiste$$H_{f(x^0)}>0$$Allora $$x^k \to x^* \text{è un minimo globale}$$
### Conclusioni:
La risoluzione consiste nel fare un passo di uno dei tre metodi e fare alcuni calcoli 