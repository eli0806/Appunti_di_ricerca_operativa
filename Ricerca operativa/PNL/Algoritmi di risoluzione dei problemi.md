
# Funzionamento generale degli algoritmi
$f:\mathbb{R}^2 \to \mathbb{R}$

Abbiamo $x^*$che può essere minimo locale, minimo globale, massimo locale, massimo globale o punto di sella.

{$x^*$}$\to$ Gli algoritmi di PNL trovano **sequenze di ricorsione**.

Insomma , dato $x^k$ si cerca $x^{k+1}$

![[Funzionamento algoritmi PNL.png]]

Quindi l'algoritmo ricorsivo è di tipo:
![[Tipo di algoritmo ricorsivo.png]]

## Per cosa si differenziano gli algoritmi?

Gli algoritmi si differenziano per: 
- **Scelta della direzione**
- **Scelta del passo**

==Nota:== Il gradiente è una direzione di salita, ha più ripida.

# Metodo del gradiente

Se scelgo come direzione il gradiente
$d^k=\nabla f(x^k)$ allora $\varphi'(0)=||\nabla f (x^k)||^2$

Il primo criterio di STOP $\nabla f (x^k)=0$ $\to$ $||\nabla f(x^k)||\leq\epsilon$

==🔴Nota:== Negli algoritmi i salita sicuramente non possiamo aver trovato il minimo, poichè il valore **migliora**/sale ad ogni passo.

Per le funzioni concave, la natura dei punti stazionari si riconosce così:
- massimo globale $\iff \nabla f=0$
- minimo  globale $\iff \nabla f(\overline{x}) \to$ funzione convessa
  
Possiamo considerare invece la direzione di massima discesa $-\nabla f$ :
1) $d_{k}=\nabla f(\overline{x}^k)$
2) $t_k \in argmax_{{t}\geq 0} \varphi(t)=argmax_{t \geq 0} f(x^k +td^k)$

## Metodo del gradiente con passo ideale

Prendiamo come esempio la funzione $f(x)=-x_{1}^2-3x_{2}^2+x_{1}x_{2}+x_{1}$ e $x^k=(0,0)$

==Nota:== In questo caso l'hessiana è costante, poichè la funzione di riferimento **è una** [[PNL/Altre cose importanti#Le funzioni quadaratiche|funzione quadratica]].

Primo passaggio:
$\varphi (t)=-t^2 +t \\ x^{k+1}=(0,0) +\frac{1}{2}(1,0)$ 

Secondo passaggio:
$\varphi(t)=-\frac{1}{4}-\frac{3t^2}{4}+\frac{t}{4}+\frac{1}{2} \\ =\frac{3t^2}{4}+\frac{t}{4} +\frac{1}{4}\\ x^{k+1}=x^k+t_{k}d^k$

## Come mai le $\varphi(t)$ sono venute parabole?

Perchè la funzione era un polinomio di II° grado, ossia **una quadratica**.

Per il teorema degli zeri sappiamo inoltre che **c'è almeno un punto che annulla la derivata**, lo possiamo trovare **attraverso l'algoritmo di bisezione** che dimezza l'intervallo ad ogni passo.


In generale **l'algoritmo è dato dalla mescolanza di approssimazioni** , insomma facciamo tanti passi finchè la soluzione non è migliorata abbastanza.

# Altri cenni sugli algoritmi 
$$\begin{cases}
max~~f(x)\to Facendo~riferimento~ai~vincoli~lineari\\ x \in P \to P~poliedro~limitato 
\end{cases} $$
## Costruzione della successione di convergenza 
$$x^{k+1}=x^k+t_{k}d^k$$ dove $t_k$ rappresenta il passo e $d_k$ la direzione

![[Anticipazione di Frank-Wolfee.png]]

Per mettere in atto ciò abbiamo bisogno di :
1) un teorema di convergenza
2) alcuni criteri di stop 
3) sapere come trattare $\varphi(t)$ 

# Algoritmo di Frank-Wolfee (o dei gradienti condizionati)
$$f(x) \simeq f(x^k)+\nabla f(x^k)(x-x^k)$$Dove f(x) rappresenta il massimo , mentre $f(x^k)\nabla f(x^k)$ le condizioni di primo ordine.

Ricordiamoci che $max [f(x)+k]=k+max[f(x)]$

## Problema linearizzato in $x^k$ 
$$PL(x^k)=\begin{cases}
max ~~~\nabla f(x^k)*x \\ x \in P
\end{cases}$$
Chiamiamo $PL(x^k)$ , $y_k$ , ossia **il vertice ottimo**.$$\varphi(t)\triangleq f(x^k+t(y^k-x^k)) \\ t_{k} \in argmax_{t\in[0,1]} \varphi(t)$$Dove l'intervallo $[0,1]$ è $y^k$ 

==🔵Osservazione:==$$x^k+t(y^k-x^k)=x^k+ty^k-tx^k=(1-t)x^k+ty^k$$
quadratiche $\to$ II° grado $\to$ Parabole

Rispondendo ai criteri in [[#Altri cenni sugli algoritmi|altri cenni sugli algoritmi]] :
1) La condizione di salita $\nabla f(x^k)d^k=0$ è verificata.
### Perché cerchiamo la direzione di salita? 

Perché  ad ogni passo abbiamo una soluzione migliore , e lo spieghiamo con il seguente [[PNL/Teoremi#12) Teorema (PL)|teorema]].

==Nota:== $y^{k+1}$ potrebbe coincidere con $y^k$ , ossia **la direzione potrebbe non esistere** $\to$ Si tratta di **uno stop dell'algoritmo.** 

# Algoritmo del gradiente proiettato 
$$\begin{cases}
max ~~f(x) \\ x \in P =\{Ax \leq b\}
\end{cases}$$Dove p è un poliedro limitato.

![[Metodo del gradiente proiettato.png]]

Supponiamo che questa sia la matrice dei vincoli attivi $\to$ Le righe di A soddisfatte con condizione di eguaglianza da $x^k$ 

Applico poi il [[PNL/Teoremi#13) Teorema|teorema]].

## Scelta di $t_{k}$ 

Calcolo $\hat{t_{k}}$, ossia il massimo spostamento possibile.$$\begin{cases}
max~t  \\ A(x^k +td^k)\leq b \to è~un~sistema~di~equazioni~lineari~ad~una~variabile(è~banale)
\end{cases}$$ Trovato il massimo spostamento, a questo punto calcolo: $$\varphi(t)=f(x^k+td^k)$$e calcolo$$t_{k} \in argmax_{t \in[0,\hat{t_{k}}]} \varphi(t)$$
E applico il [[PNL/Teoremi#14) Teorema della convergenza|teorema della convergenza]].

$\nabla f (x^k)d>0$ , è l'unica condizione che ci garantisce **che è un fronte di salita** e forma un angolo tra 0 e $\frac{\pi}{2}$ **con il gradiente**

Ma potrebbe occorrere un problema: il gradiente ortogonale al vincolo ossia $d^k=0$ 

==🔵Osservazioni:== Se fosse linearizzato saremmo già al massimo (ma non è detto che lo sia).

$$\begin{cases}
In ~A~ogni~vincolo~è~lineare \\ 0~deve~essere~soluzione~del~max~t
\end{cases}$$
- Non possono ==🔴mai== comparire soluzioni con t negativo
- I termini noti devono **essere assolutamente positivi**.

## Soluzione operativa:
Calcolo i moltiplicatori LKKT in forma chiusa:$$\lambda = -(M*M^T)^{-1}M\nabla f(x^k)$$ Se $\lambda_i\leq 0$ allora stop $\implies x^k$  è un **punto stazionario**

altrimenti, seleziono un valore j come "il più positivo"(dal valore maggiore) dei $\lambda_j$ e lo **elimino da M** (ossia ne elimino tutta la riga che lo contiene ) 

Questo metodo implica che **non c'è un massimo locale** e che quindi **posso proseguire in quella direzione**
