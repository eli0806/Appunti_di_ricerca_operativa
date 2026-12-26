# 1) Teorema di caratterizzazione

Alberi di copertura $\iff$ Matrici invertibili 

Gli alberi di copertura rappresentano **tutte e sole le basi**.

# 2) Secondo teorema di caratterizzazione 

Supponiamo di avere un albero di copertura che generi un flusso ammissibile.ù
Se le condizioni di Bellman sono rispettate, allora siamo all'ottimo.

(condizioni di Bellman $\implies$ Ammissibilità del complementare)

# 3) Terzo teorema della PLI su reti 
$$C^Tx(\theta)=C^T\overline{x} + \theta~C_{ij}^\pi$$
# 4) Quarto teorema della PLI su reti 

Il rango della matrice $\begin{pmatrix}E&0 \\ I&I\end{pmatrix}$  è $m+n-1$ 
e allora le basi hanno dimensione:$(m+n-1)*(m+n-1)$

![[Teorema 4.jpg]]

# 5) Teorema della caratterizzazione delle basi 

## Tecnica: 

Insieme : T,L,U (dimensione m)

dove T= albero di copertura , L=archi saturi della rete , U=archi vuoti della rete.

## Tripartizione(significato matematico):
$$T~\cap~L=\emptyset \\ T~\cap~U=\emptyset \\ L~\cap~U=\emptyset \\ T~\cup~L~\cup~U=A $$

Definisco: 

$x \to T,L,U \\ w\to T',L',U'$

![[Equipartizione del teorema dei flussi.png]]

(che l'equipartzione delle colonne del poliedro dei flussi)

# 6) Teorema dei flussi "vuoto":

1) Rete non bilanciata $\to$ produzione minore di quanto richiesto .
2) Sorgenti che **non hanno archi uscenti**.
3) Pozzi che **non hanno archi entranti**.
4) Portare **non sufficienti**.
bonus: (soluzioni di base **tutte** inammissibili)

# 7) Teorema di Bellman

Sia data una tripartizione T,L,U che genera una base ammissibile, **se i costi ridotti di L sono positivi** e **i costi ridotti degli archi di $\mu$ sono negativi** , allora **siamo all'ottimo**

**Dimostrazione:**
Discende dal teorema della  **dualità forte** perchè $(i,j) \in U$ sono le condizioni di ammissibilità  $C_{ij} \geq 0~ ~ ~(i,j)\in L$ e $C_{ij} \leq0$  

# 8) Teorema di Bellman bis
Supponiamo di avere una tripartizione che generi un potenziale ammissibile. Se il flusso associato in tale bipartizione è ammissibile $(x_{T} \in [0,U_{T}])$, abbiamo l'ottimo.

# 9) Nono teorema della PLI su reti 

$Cx(\theta)=C\overline{x}+\theta C_{ij}^\pi$

# 10) Teorema di max flow -min cut

Il **flusso massimo** coincide con **la portata del taglio minimo** $\to$ L'uno è il duale dell'altro
$\to$ Scatta il teorema della dualità forte (Ma duale e primale sono comunque indipendenti..)

