
# Come si compone una rete?

Una rete è composta da una coppia (N,A), dove N ha dimensione n e rappresenta **l'insieme dei nodi** e A ha dimensione m e rappresenta **l'insieme degli archi della rete**.

## Parliamo degli archi di una rete

Gli archi  di una rete sono **una coppia di nodi** e sono **orientati** (ossia vi è definito il nodo di partenza e di destinazione) e hanno dimensione $(N*N)$.

## ... e i nodi ?

I nodisono detti **nodi di ricerca del flusso**.


# Le **reti bilanciate** 

Un esempio di rete bilanciata:$$c=(4,5,2,4,9,6,7) \in \mathbb{R}^7 \to La~funzione~obbiettivo~è~lineare$$
(dove m=7, il numero degli archi) $$b=(-8,-7,6,4,5) \in \mathbb{R}^5$$
(dove n=5, il  numero dei nodi ). 


La rete è bilanciata poichè la somma dei potenziali su b è uguale a 0, altrimenti sarebbe necessario **aggiungere un nodo deposito** denominato **nodo di stoccaggio**.


I nodi si dividono in : 
- **Nodi sorgente:** contrassegnati dal segno - , forniscono il flusso .
- **Pozzi:** contrassegnati dal segno +, ricevono il flusso.

Una rete bilanciata può essere considerata come un problema in **formato duale standard.**

# Cos'è una matrice di incidenza della rete ?

Una matrice di incidenza della rete è una matrice che ha **tante righe quanti sono gli archi** 
ossia ($n*m$), ed è molto importante poichè **fornisce informazioni topologiche sulla rete**.

Essa è nella seguente forma: $$E=\begin{pmatrix}
-1&-1&0&0&0&0&0 \\ 1& 0&-1&-1&0&1&0 \\ 0&0&1&0&-1&0&0\\ 0&0&0&1&1&0&1 \\ 0&1&0&0&0&-1&-1
\end{pmatrix}\begin{pmatrix} x_{12} \\ x_{15} \\ x_{23} \\x_{24} \\ x_{34} \\ x_{52} \\ x_{54} \end{pmatrix}=\begin{pmatrix} -x_{12}-x_{15} \\ x_{12}-x_{23}-x_{24}+x_{52}\\ x_{24}+x_{34}+x_{54} \\ x_{15} -x_{52}-x_{54} \end{pmatrix}$$
Ogni colonna $\to$ deve contenere sempre almeno un 1 e un -1, le restanti posizioni sono riempite da 0.

==🔴Nota:== Le righe **non sono linearmente indipendenti** . $\implies$ Il poliedro **non ha vertici** poichè, essendo che la matrice **non ha rango massimo**, non contiene sottomatrici quadrate invertibili $\to$ **Non posso applicare il simplesso duale.** 
$\implies$ Un'equazione è **sovrabbondante** $\implies$ rango **n-1**

Il corrispettivo modello matematico è:$$\begin{cases}
min~C^Tx \\ Ex=b \\ x\geq 0
\end{cases}$$

## Ma perchè il rango è n-1?

Partiamo da un albero di copertura:

![[Albero di copertura.png]]

E' necessario ricavarsi la sottomatrice quadrata:

![[Matrice da incidenza ( da albero di.png]]
Che è la **matrice di incidenza** , che è una matrice **traingolare inferiore e ha** determinante 1. 
E' una **matrice di basi.** 

## Cosa succede se permuto righe e colonne?

Il determinante **cambia segno**.


# Le condizioni di Bellman:

$-\pi_{i}+\pi_{j}\leq C_{ij}~~\forall (i,j)\in L$


# Cardinalita di L nella [[PLI su reti/Teoremi#Tripartizione(significato matematico)|tripartizione]] 

Non si ha un valore ben specificato per la cardinalità di L nella tripartizione, ma esso è un valore che sta tra 0 e m-n+1.

**Perchè?**

Perchè abbiamo m-1 archi , di cui n-1 sono in T $\implies$ m-(n-1)=m-n+1

# Come si determina l'ottimo?

Partiamo dal modelllo matematico del problema : $$\begin{cases}
min~~~C^Tx+0*w \\ \begin{pmatrix} E&0 \\ I&I \end{pmatrix} \begin{pmatrix} x \\ w \end{pmatrix}=\begin{pmatrix} b \\ u \end{pmatrix}
\end{cases}$$ e $\overline{x}$ **flusso di base ammissibile**

$(\overline{x_T}, \overline{x_L}, \overline{x_u}, \overline{w_T'}, \overline{w_L'}, \overline{x_u'})$ dove $\overline{x_T}, \overline{x_u}, \overline{w_T'}~~ e~~\overline{w_L'}$  sono **variabili di base** $\geq 0$ .


**Scrivo il duale del problema:** $$\begin{cases}
	max~~(b,\mu)\begin{pmatrix} \pi \\ \mu\end{pmatrix} \\
	\begin{pmatrix} E^t&I \\ 0&I \end{pmatrix} \begin{pmatrix} \pi \\ \mu \end{pmatrix} \leq \begin{pmatrix} C \\ 0 \end{pmatrix}
\end{cases}$$

Definisco la **matrice dei potenziali:**$$\begin{matrix}
	T \\ L \\ U \\ T' \\ L' \\ U' 
\end{matrix} \begin{pmatrix} E^T_T&I \\ 0 & I \end{pmatrix} \begin{pmatrix}\pi \\ \mu_{T'}  \\ \mu_{L'} \\ \mu_{U'}\end{pmatrix} \leq \begin{pmatrix} C_T \\ C_L \\ C_U \\ 0T' \\ 0L' \\ oU' \end{pmatrix} \to  \begin{matrix} T \\ U \\ T' \\ L' \end{matrix}\begin{cases}E^T_T \pi + \mu T =CT\end{cases}$$
==Nota:==L'equazione $E^T_T \pi + \mu T =CT$ è come quella delle **reti non capacitate** ma vengono calcolate in modi diversi.
$$\begin{matrix}
L \\U'
\end{matrix} \begin{cases}
E^T_{L}\pi+\mu_{L}\leq C_{L} \\ \mu_{U'}\leq 0
\end{cases} \to \begin{cases}
E^T_{L}\pi \leq C_{L} \\ C_{w}-E^T_{U}\leq 0
\end{cases} \to \begin{cases}
-\pi_{i}+\pi_{j}\leq c_{ij} ~ ~ ~\forall(i,j) \in L \\ c_{ij} \leq -\pi_{i}+\pi_{j} ~ ~ ~\forall(i,j) \in U
\end{cases} \\ \\\to \begin{cases}
C_{ij}^\pi \geq 0 ~ ~ ~\forall(i,j) \in L \\ C_{ij}^\pi\leq 0~ ~ ~\forall(i,j) \in U
\end{cases}$$

Dall'ultimo sistema possiamo dedurre che **solo dai potenziali possiamo capire se la soluzione é ottima**.

# ==Nota:== Il **potenziale** si applica **solo ai nodi**, mentre **il flusso** solo **agli archi**

# E' più importante il vettore $\pi$ o il vettore P nel [[Algorimi di risoluzione dei problemi#Algoritmo di Dijkstra e perchè lo usiamo al posto del simplesso per cammini | algoritmo di Dijkstra]]?

E' più importante il vettore P poiché ci fornisce il cammino tra i nodi .
# Se dovessero esserci più archi che violano [[#Le condizioni di Bellman |le condizioni di Bellman]] quale dovrei prendere?

Dovrei prendere **il primo arco in ordine lessicografico**.

# Rappresentazione grafica della [[PLI su reti/Definizioni#2) Taglio della rete e portata del taglio.|portata del taglio]]

Il taglio viene posto sopra i nodi che si vuole tagliare, così: 

![[Portata del taglio.png]]

# Ma se dovessi avere una soluzione del genere                       $x=(0,\dots,0)$ e $\pi=(0,\dots,0)$ ?

E' comunque **una soluzione di base** ma **rappresentata da un vertice superdegenere**.

Converrebbe allora calcolare il costo ridotto dell'arco 