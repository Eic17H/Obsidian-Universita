---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Lab/Descrizione/Bordi]]
[[Magistrale/Anno 1/Semestre 1/IP/Lab/Descrizione/Regioni]]

La funzione che usiamo per entrambi è `regionprops`:
- `regionprops(L, properties)`, dove `L` è la matrice delle etichette (il risultato di `bwlabels`) e `properties` è una o più stringhe, come `"Area"`, `"Centroid"` etc.
- `regionprops(BW, properties)`.
- `regionprops(A, I, properties)`, per passare sia la matrice delle etichette che l'immagine originale (per l'intensità media di ogni regione per esempio).