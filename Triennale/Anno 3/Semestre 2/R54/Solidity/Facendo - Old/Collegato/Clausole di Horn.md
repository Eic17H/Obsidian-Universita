Una clausola di Horn è una clausola (formula proposizionale formata solo da disgiunzioni) in cui tutti i termini sono negati tranne uno, per esempio:$$¬A \lor ¬B \lor C$$Si possono riscrivere sotto forma di congiunzioni e implicazioni:$$(A \land B) \to C$$

L'equivalenza tra le due forme è facile da dimostrare:$$\dfrac{\dfrac{¬A \lor ¬B \lor C}{¬(A \land B) \lor C}\text{De Morgan}}{A \land B \to C}\text{Definizione}$$
Impostare $A$ e $B$ a vere equivale ad affermare $C$. Impostare $C$ a falso equivale ad affermare $A$ e $B$ (e tutti gli altri termini negati, se presenti). La prima è detta *fatto*, la seconda è detta *clausola obiettivo* (*goal clause*).

A quanto pare sono importanti per la programmazione logica (come Prolog) perché *il "risolvente" di due clausole di Horn è una clausola di Horn, e il "risolvente" di una clausola obiettivo e una clausola definita è una clausola obiettivo*. Non ho capito cosa sia il "risolvente".