# 1) Funzione convessa
$$f(\lambda x+(a-\lambda)\leq\lambda f(x)+(1-\lambda)f(y)~~~\forall x,y \in \mathbb{R}^n, \forall\lambda\in[0,1]$$
==🔴Nota:== Questa è una **definizione costruttiva** che non permette di far comprendere **se una funzione è convessa o no**

Graficamente una funzione si dice convessa, se tracciata la corda ((x,f(x)),(y,f(y)), in questo intervallo la funzione è **tutta sotto la corda.**

# 2) Funzione Lagrangiana 

$$L(x,\lambda,\mu)\triangleq f(x)=\sum_{i=1}^n \lambda_{i}g_{i(x)}+ \sum_{j=1}^p \mu_{j}h_{j(x)} \\ \\ L:\mathbb{R}^n+m+p \to \mathbb{R} \\ \\ \nabla xL= \nabla f(x)+\sum_{i=1}^n \lambda_{i}\nabla g_{i}(x)+\sum_{j=1}^p \mu_{j}\nabla h_{j(k)}\\ \\ \begin{cases}
\nabla f(\overline{x})+\sum_{i=1}^n \overline{\lambda_{i}} 1\nabla g_{i}(\overline{x}) + \sum_{j=1}^p F_{j}\nabla h_{j}(\overline{x})=0 \\ \overline{\lambda_{i}}g_{i} (\overline{x})=0 \to Molto~inportante~ma~è~ad~albero \\ h_{j}(\overline{x})=0 \\ \overline{x} \in D
\end{cases}$$

Ottimo $\to$ Il vincolo $\leq 0$ è verificato e $g(\overline{x})<0 \implies \lambda_{i}=0 \\ g(\overline{x})=0$

# 3) Matrice della proiezione
$$(I-M^T(M*M^T)^{-1} M)v$$
# 4) Funzione lipshitziana e costante di lipschitz
Una funzione $f:\mathbb{R} \to \mathbb{R}$ si dice lipshitziana se $\exists ~ L>0text{tale che} ~~(*) ~~\ |f(y) -f(x)|\leq L|y-x|$
Si chiama **costante di lipshitz** il più piccolo L per cui vale $(*)$

$$||\nabla f(y) - \nabla f (x)|| \leq || y-x||$$

==🔴Nota:== Il metodo non funziona se la costante è "troppo grande", meglio favorire passettini brevi 

L per le quadratiche è il **massimo autovalore dell'Hessiana** 