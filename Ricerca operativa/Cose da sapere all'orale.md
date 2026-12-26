1) Come fare l'algoritmo dei piani di taglio di Gomory a livello matematico
2) Una base B è ammissibile nel formato primale? Anche nel suo corrispettivo duale? $\to$ Ragionare "al contrario"
   **Risposta:**
   Disegnare tutti i vettori $\to$ Formiamo il **cono di competenza della base** ( ossia la porzione di un angolo giro identificata univocamente da una base per lo specificon problema in analisi). 
   Una base ammissibile per il duale non è per forza ammissibile nel primale (allora possiamo dire che non è ottima) $\to$ Possiamo trovare l'indice entrante (attraverso il simplesso) da sostiture all'interno del primale
3) Come si risolve (avendo a disposizione un software che fa il [[PLI/Algoritmi di risoluzione dei problemi#Il Branch and Bound|Branch and Bound]]) , un problema di zaino intero dove **non dobbiamo considerare solo il peso , ma peso e volume**?
   - Attraverso il metodo dei [[PLI/Algoritmi di risoluzione dei problemi#Il metodo dei piani di taglio di Gomory|Metodo dei piani di taglio di Gomory]]
   - Attraverso l'algoritmo del [[PLI/Algoritmi di risoluzione dei problemi#Il Branch and Bound|Branch and Bound]]
   
   A prescindere è necessario calcolare $V_I$ e $V_s$ , $V_s$ attraverso il rilassato continuo e $V_I$ con soluzioni ammissibili **greedy e facili da calcolare** 
   
   ==🔴Nello zaino non conta il valore o il peso ma il rapporto ( o rendimento).==
   
   Al fine di calcolare il rendimento è necessario fare **la media ponderata** creando un "**super rendimento".
4) Se un problema non ammette la possibilità di Branch and Bound, cosa dovremmo modificare al fine di poterlo utilizzare
5)  Se una rete ha una soluzione di base, ammissibile, degenere o unica , o di disegnare una rete con le caratteristiceh da lui specificate.

# Domande per la lode: 
## 1) ![[Tabelle.png]]
**E' necessario ricavare un assegnamento di costo minimo che con abbia un consumo maggiore di 280.**

## Costruzione del modello : 
$$ \begin{cases}
min~C^Tx \\
x_{11}+x_{12}+x_{13}=1 \\
x_{21}+x_{22}+x_{23}=1 \\
x_{31}+x_{32}+x_{33}=1 \to Abbiamo~6~vincoli~di~assegnamento\\ 
x_{11}+x_{21}+x_{31}=1 \\
x_{12}+x_{22}+x_{32}=1 \\
x_{13}+x_{23}+x_{33}=1 \\
86x_{11}+84x_{12}+85x_{13}+91x_{21}+92x_{22}+90x_{23}+78x_{31}+35x_{32}+77x_{33}\leq 280
\end{cases}$$
## Domande
1) **Il problema gode di interezza?** 
   No, per natura dei vertici che permettono la soluzione del problema 
2) **Come andrebbe ottenuta una $V_I$?**
   Mantenendo i vincoli di interezza , ma **eliminando il vincolo del consumo delle risorse**.
3) **Potrebbe essere un problema vuoto per 280?** Sì.


# Domande PLI su reti

1) **Gli alberi che determinante hanno?**
   Risposta: 1 o -1 , SEMPRE $\to$ Teorema dell'interezza $\to$ Problemi di PL
2) **Perchè il simplesso per flussi viene considerato un simplesso? Cosa lo contraddistingue?**
   Il simplesso per flussi si definisce tale perchè si compone di **basi amissibili** adiacenti ad ulteriori basi ammissibili **che non valgono di più** , secondo la logica del formato duale.
3) Disegnare un albero dei cammini minimi ammissibile non ottimo.
4) **Come si vede se un flusso è ammissibile?**
   Si applica [[PLI su reti/Teoremi#7) Teorema di Bellman|teorema di Bellman]].
5) **Quando un potenziale è degenere?**
   Quando le condizioni di base non sono soddisfatte (con l'uguaglianza) ossia
   $C_{ij} \in U$ o $C_{ij} \in L$ è 0 e $C_{ij} \in T$ è 0
   (e si applica il [[PLI su reti/Teoremi#8) Teorema di Bellman bis|teorema di Bellman bis]])
6) Riconoscere se un istanza del problema del trasporto possa essere ricondotta ad un **problema sulle reti ammissibile** e se la soluzione è di base, ammissibile e ottima.
   Se ha n soluzioni positive $\implies$ La soluzione non è soluzione di base.
7) **E' possibile minimizzare il costo e la lunghezza di una rete data contemporaneamente?** 
   Tutto dipende dalle **soluzioni ottime**, se entrambe forniscono **lo stesso percorso** ==🔴non è possibile== poichè **il piano non si può ordinare** . Nei problemi reali **si trasforma l'obbiettivo secondario in vincolo**.
   
   **Modello matematico:**$$\begin{cases}
   min~~~l^T*x \\ E*x=b \to \begin{cases} -1~(nodo~1) \\ 0~(nodi~intermedi)  \\ 1 ~(nodo ~N)\end{cases} \\ x\geq0 \\ C^T*x \leq C~(1~vincolo) \\ x_{ij}\in\{0,1\}
   \end{cases}$$
   L'ultimo vincolo è dato dal fatto che la matrice E **non è più unimodulare**
   
   **Quale algoritmo risolutivo andrebbe usato?**
   [[PLI/Algoritmi di risoluzione dei problemi#Il Branch and Bound| Il branch and bound]] dove consideriamo come :
   
   - $V_I$: problema a cui è stato tolto il vincolo "del budget"
   - $V_S:\begin{cases}min~~~C^T*x \\ Ex=b \\ x\geq 0\end{cases}$ dove ignoro la lunghezza e **considero solamente il costo minimo.
1) Riconoscere quale flusso non è di base.
2) Nel problema del flusso massimo , la soluzione è un vertice?
   Sì, ed inoltre è una soluzione di base (si dimostra cercando la tripartizione) ed è anche ottima per l'algoritmo di [[Algorimi di risoluzione dei problemi#Algoritmo di Ford-Falkerson (un'alternativa al simplesso) |Ford-Falkestorn]] , altrimenti avrei osservato **il potenziale** e **i costi ridotti**.