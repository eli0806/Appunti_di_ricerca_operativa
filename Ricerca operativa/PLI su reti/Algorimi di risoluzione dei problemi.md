# Il simplesso per flussi 

Il simplesso per flussi consiste nel **riconoscere l'arco che viola le condizioni di Bellman** (arco entrante) e sostituirlo ad un arco in maniera tale da migliorare la soluzione ottima. 

In questo caso considero le condizioni:$$\overline{C_{ij}^\pi}\mu\in T?0$$

Inserendo l'arco entrante viene generato **un ciclo** in n archi ed n nodi.
Per continuare l'algoritmo è necessario scegliere, tra **gli archi che formano il ciclo** , l'**arco uscente**.

## Passi per ricavare l'arco uscente 

1) Dividere il ciclo in due gruppi:
	- $C^+$: archi con il **verso concorde all'arco entrante**
	- $C^-$ : archi con il **verso discorde all'arco entrante**
2) $$x(\theta)=\begin{cases}
	\overline{x_{ij}}+\theta~~~\forall(i,j)\in C^+ \\ \\
	\overline{x_{ij}}-\theta~~~\forall(i,j)\in C^- \\ \\
	\theta\geq 0
\end{cases}$$
### Tecnica di rottura del ciclo: come viene scelto $\theta$ 

Partiamo dalla domanda, quando $x(\theta)$ è ammissibile?
1) Rispetta i bilanci? (E' una condizione da controllare **nodo per nodo**)
   L'operazione certamente rispetta i bilanci poichè **non sbilancia la rete** .
2) Si sceglie **tra i flussi di $C^-$ il minore:$$\theta=min_{(i,j)\in C^-}\{\overline{x_{ij}}\}$$
   Questa espressione identifica la **massima quantità che può essere spedita** ed inoltre determina **che l'arco uscente di $C^-$ si è svuotato** .


Il simplesso può essere applicato per una seconda volta, a seguito del **ricalcolo dei potenziali**. 
Se un arco ha valore 0 allora:
- Abbiamo il **caso degenere**
- L'albero di copertura **è cambiato.**

## Riassumendo il simplesso per flussi:

1) Prendo $C^-$
2) Scelgo l'arco con il costo minore
3) Cambio il flusso su tutta la rete considerando che l'arco dal costo minore in $C^-$ è andato a 0.
   
**Potrebbe succedere che tutti gli archi fossero concordi ?**

Sì , e in tal caso, nell'applicare il simplesso sarebbe necesario considerare il minore tra gli archi in $C^+$ 


# Risolvere il problema dei cammini minimi

1) **Come si trova l'albero di copertura?**
   Si trova sfruttando **il problema ausiliario** MA:
   - **Il problema potrebbe essere vuoto e noi non ce ne accorgeremmo**:
     - ==🔴Mai vuoti:== Produzione, minimo costo (Produzione), Assegnamento, zaino, T.S.P
     - ==🔵All'occorrenza vuoti:==  Trasporto, Bin packing (necessità di trasportare tutti i beni),cammino minimo.
       
    Il cammino minimo potrebbe essere vuoto per: 
    - Sorgente senza archi uscenti 
    - Pozzo senza archi entranti
    - Rete non bilanciata
      

# Il "vero" modello del flusso di costo minimo su reti

![[Vero flusso.jpeg]]

Il modello corrispettivo è:

$\begin{cases}min~~~C^Tx \\ Ex=b \\ 0\leq x \leq \mu\end{cases} \to$ che significa **bilanci rispettati**.
$\iff$ 
$$\begin{cases}
min~~~C^Tx \\ Ex=b\\ x+W=\mu \\x,w \geq 0
\end{cases}$$Ora il problema è in formato duale standard e posso risolverlo con il simplesso.

Posso riscrivere il problema come:$$\begin{bmatrix}
E& 0 \\ I& I
\end{bmatrix} \begin{bmatrix}
x \\w
\end{bmatrix}=\begin{bmatrix}
b \\ \mu
\end{bmatrix} \to x,w\geq 0$$
Dove la prima matrice corrisponde ad $A^T$ della PLI ed è la matrice del poliedro dei flussi di dimensione $(m+n)*2n$ e su reti **non capacitate** è composta solamente da E. 
La seconda è $\in \mathbb{R}^2m$ e la terza ha dimensioni $m+n$.

## Calcolare il flusso data una tripartizione di archi

Partiamo da una tripartizione:$$(x,w)=(? ,0,U_{U},U_{T}-x_{T}, U_{L},0)$$dove gli indici corrispondenti sono:$$(x_{T}, x_{L},x_{U},w_{T'}, w_{L'},w_{U'})$$
==Nota:== L e U' **non sono** in base, $U_T-x_T$ è ottenuto dagli scarti di $U_T$ e $x_T$.

**E' necessario calcolare solo i flussi sugli alberi di copertura.**

Tenendo conto che alcuni archi sono saturi , scrivo:$$\begin{cases}
	x_T+w_T=U_T \\ x_L+w_L=U_L \\ x_U +w_U=U_U
\end{cases}~~~~~B=\{ T,U,T',L'\}~~~~~N=\{L,U'\}$$

Talora un flusso fosse **non ammissibile** sarebbe necessario modificare la portata di un arco, esso avviene attraverso la **visita posticipata per foglie**.

**Ma quando un flusso non è ammissibile?**

Un flusso non è ammissibile quando: 
- Ha **almeno** un arco **dal valore negativo**
- Ha **almeno** un arco che **supera la portata** (oppure è **saturato**)
  
  ==🔴Nota:== Più archi saturi ci sono in una rete, meno essa è stabile.

# Algoritmo di Dijkstra e perchè lo usiamo al posto del simplesso per cammini

Partire dal presupposto di avere una rete da n nodi e definisco:

$N=\{1,\dots,n\}$

costruire due vettori: 
- **Vettore delle etichette:** $\pi=(0,+\infty,+\infty,\dots,+\infty)$
- **Vettore dei predecessori:** $p=(1,\emptyset,\dots,\emptyset)$

L'algoritmo consiste nel:
1) Selezionare da N il nodo **con etichetta dal valore minore** ed estrarlo.
2) Per ogni $j \in F_s(i)$ , controllo se $\pi_{j} > \pi_{i} + c_{ij}$(ossia il costo ridotto):
	1) Nel caso non fosse verificato: passo al nodo successivo  $\to \begin{cases} \pi_{j}=\pi_{i}+C_{ij} \\ P(j)=i\end{cases} \to$ e ritorno al passo 1
	2) Aggiorno $\pi$ e p

Nel caso si presenti un uguaglianza nella disequazione $\pi_{j} > \pi_{i} + C_{ij}$ possiamo considerare (anche se l'algoritmo salta il nodo), la soluzione come parte di una soluzione alternativa. 

Insomma, l'algoritmo di Dijkstra genera **L'albero ottimo/ albero dei cammini minimi**, ed esso è **un arco orientato** poichè genera **solamente archi uscenti**. 

Lo scegliamo al posto del simplesso poichè il simplesso **non torna mai indietro sulle decisioni prese** e consideriamo solo la stella uscente . 

==Nota:== E' comunque necessario calcoalre  i potenziali del simplesso.

==Nota:== La soluzione trovata con Dijkstra e quella del simplesso potrebbero essere differenti.

# L'algoritmo del simplesso per problemi di flusso di costo minimo su reti capacitate
Supponiamo di avere la tripartizione (T,L,U) e $\overline{x}$ ammissibile ma $\overline{\pi}$ no.

Dividiamo i due casi per cui $\overline{\pi}$ non ammissibile:
1) $\exists (i,j) \in L~~~tale~che~C_{ij}^\pi <0$ 
2) $\exists(i,j) \in U~~~tale~che~C_{ij}^\pi>0$

Applichiamo Bellman per cui:
$C_{ij}\geq 0~~~\forall (i,j) \in L$
$C_{ij}\leq 0~~~\forall (i,j) \in U$

Consideriamo (i,j) come arco entrante , si genera un ciclo C :

$C=C^+ \cup C^-$ 

$\overline{x_{ij}}+\theta~~~\forall(i,j)\in C^+$
$x(\theta)=\begin{cases}\overline{x_{ij}}-\theta~~~\forall(i,j)\in C^- \\ \overline{x_{\theta}}~~~altrove\end{cases}$

## Controllo dell'ammissibilità: 

1) bilanci dei nodi del ciclo
2) $\overline{x_ij}+\theta$ rispetta la capacità? 
$$\theta^-=min_{(i,j)\in C^-}\{\overline{x_{ij}}\} \\ \\ \theta^+=min_{(i,j) \in C^+} \{\mu_{ij} -\overline{x_{ij}}\} \\ \\ \theta=min\{\theta^-,\theta^+\}$$

## Ricerca dell'arco uscente:
$$\theta=\theta^-$$
L'arco uscente si è svuotato $\implies$ Va in L

oppure : $$\theta=\theta^+$$
L'arco uscente si è saturato $\implies$ Va in U

## Rappresentazione grafica dell'algoritmo: 

Caso 1a:

![[Caso 1a rappresentazione grafica.png]]

Non può essere lo stesso arco perchè quello che va in T $(i,j) \in C^+$

Caso 1b:

![[Caso 1b rappresentazione grafica.png]]

Potrebbero essere lo stesso arco (in quel caso **la base rimane uguale, così come i potenziali**)

==🔴Possiamo avere anche $\theta$ =0?== 

Sì, perchè sia $\theta^-$ (caso degenere) che $\theta^+$ (caso degenere **saturo**) possono equivalere a 0

Caso 2 (verso discorde all'arco entrante):

![[Caso 2a rappresentazione grafica.png]]

Un arco di $C^-$ si è svuotato $\implies$ potrebbero essere lo stesso arco.

($C_{ij}$ rimane positivo ma **va in L**).

==Nota:== In questo caso **non cambia il numero di elementi della base**.
![[Non cambia il numero di elementi della base.png]]

Caso 2b:

![[Caso 2b rappresentazione grafica.png]]

Un arco di $C^+$ si satura , non possono essere lo stesso arco.

# Algoritmo di Ford-Falkerson (un'alternativa al simplesso)

L'algoritmo prevede l'introduzione del concetto di **cammino aumentante**.

Un **cammino aumentante**  è un cammino da s a t **orientato** con $r_{ij}>0$     $\forall(i,j)\in Cammino$ 

$\delta$ si dice **portata del cammino**$$\delta=min_{(i,j)\in Cammino} \{r_{ij}\}$$

Dividiamo l'algoritmo in passi:
1) Cerco il cammino 
2) Se lo trovo calcolo $\delta$ e lo aggiorno$$\overline{x}=\begin{cases}
\overline{x}+ \delta~~~(i,j)\in Cammino \\ \overline{x_{ij}}~~~altrove
\end{cases}$$ e aggiornare $r_{ij}$
3) (si attiva nel caso in cui non abbia trovato il cammino): Cerco un **cammino residuo**
	   1) Se non lo trovo $\implies$ STOP , perchè $\overline{x}$ è ottimo 
	   2) Se lo trovo, calcolo $\delta$ e aggiorno x e r come nel passo 1
	    (insomma cerco di mandare su questi cammini, il minimo flusso che posso mandare)
	    $\to$ Spedisco $\delta$ unità di flusso

# Algoritmo di Edmonds-Korp per la ricerca di cammini (o algoritmo della croce)

Al fine di applicare questo algoritmo è necessario lavorare su due vettori: 
- **Vettore dei nodi da visitare**
- **Vettore dei nodi visitabili da quel nodo**
- ($\delta$)
  
E' basato tutto sull'estrazione First In First Out (FIFO), ad ogni passo estraggo il nodo con indice minore e ri-stilo il vettore dei nodi visitabile a partire dal nodo appena estratto.

==Nota:== Se già ho visitato un nodo, esso **non viene riscritto nel vettore dei nodi visitabili**.

In poche parole **aumentiamo v** finchè non raggiungiamo il massimo.

Ci permette inoltre, in casi particolari di ricpnoscere tagli di portata per [[PLI su reti/Teoremi#10) Teorema di max flow -min cut|il teorema di Max flow , min cut]]