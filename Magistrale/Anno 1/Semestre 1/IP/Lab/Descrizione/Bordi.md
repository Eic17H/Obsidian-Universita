---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Descrizione/Bordi|Teoria]]

Data un'immagine binaria `BW`, usiamo `bwboundaries(BW)` per tracciare i bordi degli oggetti. La funzione rende `B`, un array di posizioni dei pixel lungo il bordo. Prende anche un secondo parametro opzionale, che può essere `"holes"` (di default) o `"noholes"`.

Usiamo anche `regionprops` [[Magistrale/Anno 1/Semestre 1/IP/Teoria/Descrizione|come visto]].

