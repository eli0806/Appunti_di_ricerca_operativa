# 1) Flusso di base degenere:

Un flusso di base si dice **degenere** se uno dei flussi di t è 0. 
Per il potenziale, invece si osserva **uno dei vincoli non di base soddisfatto con la condizione d'eguaglianza**.  In termini matematici: $$-\pi_{i}+\pi_{j} \leq C_{ij}~~~\forall(i,j)\in L$$$$\iff$$ $$C_{ij} \geq 0~~~\forall(i,j)\in L$$
Che è **un costo ridotto all'arco L uguale a 0**.

# 2) Taglio della rete e portata del taglio.

Una **partizione di nodi** tali che $$S\in N_{s},~~t\in N_{t} \\  N_{s} \cup N_{t} \neq N \\ N_{s} \cap N_{t}=0$$ si chiama **taglio della rete**.

La quantità$$\mu(N_{s},N_{t})=\sum_{i \in N_{s} \\j\in N_{s}} \mu_{ij}$$ si chiama **portata del taglio.**

Ogni taglio rappresenta **un confine superiore** al flusso massimo.