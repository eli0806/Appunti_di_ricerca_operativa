# 1) Il problema di flusso 

Il problema di flusso consiste nel **collegamento di produttori a consumatori** mantenendo il **minimo costo**.

Un esempio di soluzione è dato da :$$x=(3,5,6,4,0,0,0)$$ Dove le soluzioni sono ordinate secondo **l'ordine lessicografico degli archi che la generano.**

# 2) Problema del flusso di costo minimo 

Il problema di costo minimo, ha modello: $$\begin{cases}
min~C^Tx \\ Ex=b \\ x \geq0
\end{cases}$$
Esso consiste nello **scegliere un albero di copertura** al fine di minimizzare i costi di una rete. 
Le variabili si dividono in T (di base ) ed L (non di base).

Essendo un problema posto in **formato duale standard** è possibile riscriverlo **in formato primale** :

Indico con $\pi$ l'insieme delle **variabili del duale**. 

Allora:$$\begin{cases}
max~b^T\pi \to Ossia~C^Tx \\ -\pi_i+\pi_j\leq C_{ij}
\end{cases}$$
Considerando che $-\pi_i +\pi_j \in A$

# 3) Il problema dei cammini minimi

Il problema dei cammini mini consiste nel ricercare il **cammino minimo tra due nodi**.

Se si considerasse di **attraversare gli archi** attraverso le permutazioni, avremmo esattamente $n!$ archi da attraversare.

Consideriamo ogni nodo **come un unità di flusso** , i nodi intermedi tra la sorgente e la destinazione sono **nodi di transito.**

Il modello matematico di questo problema ha forma: $$\begin{cases}
min~C^Tx \\ Ex=b \\ x \geq 0
\end{cases} \to b_1=\begin{cases} -1 ~~i=s\\ 0~~i\neq s,t \\ 1~~i=t\end{cases}$$O in maniera più generalizzata, b1 può essere espresso così:$$b_1=\begin{cases} -(n-1)~~i=r \\ 1~~i\neq r\end{cases} \to Che~è~l'albero~dei~cammini~minimi$$

Il problema del flusso di costo minimo genera sempre un albero **ma esso non è l'albero dei cammini minimi** (che sarebbe orientato), ma un albero non orientato.

==🔴Nota:== Non conviene risolvere il problema con il [[Algorimi di risoluzione dei problemi#Il simplesso per flussi | simplesso per flussi]] oppure con il simplesso duale, poichè sarebbe ridontante.

==🔵Osservazione:== L'albero dei cammini minimi ha solo **un arco entrante per ogni nodo**. 

L'arco viene trovato **immdeiatamente** quindi non è necessario trovare $C^+$ e $C^-$. 

**Potrei avere anche soluzioni degeneri ?**

No, poichè si contano **i discendenti dell'albero** e per la [[PL/Algoritmi di risoluzione dei problemi#Regola dell'anticiclo di Bland|regola dell'anticiclo di Bland]] $\to$ Anzichè **il primo** degli archi che violano Bellman, è meglio prendere **quello con potenziale più negativo** $\implies$ Miglioramento drastico ad ogni passo.

# 4) Problema del flusso massimo
Consiste nel trovare il flusso massimo dal nodo 1 ad un nodo N. 

**Modello matematico:**$$\begin{cases}
max~~~v \\
Ex=b \to  \begin{cases} 0~~~i\neq s.t \\ -v~~~i=s \\ v~~~i=t \end{cases}\\
0 \leq x \leq \mu
\end{cases}$$
Possiamo notare che si tratta di una rete bilanciata e che siano presenti tutti i vincoli

==🔴Nota:== L'unico blocco che abbiamo è dato dalle **portate**.

Le soluzioni di base sono tutti a componenti intere per cui **vale il** [[PLI/Teoremi#2) Teorema dell'interezza|teorema dell'interezza]]

==🔴Nota== Questo problema può  essere vuoto.