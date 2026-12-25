---
cssclasses:
  - ip
---
Tre parti principali:
- [[Magistrale/Anno 1/Semestre 1/IP/Teoria/Descrizione/Bordi|Descrittori basati sui bordi]]
- [[Magistrale/Anno 1/Semestre 1/IP/Teoria/Descrizione/Regioni|Descrittori basati sulle regioni]]
- [[Riconoscimento|Riconoscimento degli oggetti]]

Dato un oggetto, cioè una forma, un'immagine binaria (binaria perché abbiamo già [[Magistrale/Anno 1/Semestre 1/IP/Teoria/Segmentazione|segmentato]]), vogliamo rappresentarne la forma. Possiamo farlo in due modi, cioè rappresentando il bordo o la regione in sé, e nei due casi rappresentiamo proprietà diverse della forma. 

Dato un oggetto, vogliamo rappresentarne certe proprietà. Possiamo farlo in due modi, cioè partendo dal bordo o dalla regione in sé, e i due metodi ci permettono di descrivere proprietà diverse dell'oggetto.

Il bordo (caratteristiche esterne) ci permette di rappresentarne la forma. Un problema possibile è riconoscere che ruotando un oggetto la forma rimane la stessa.

I pixel che compongono la regione (caratteristiche interne) ci permettono di rappresentarne il colore, la tessitura (*texture*), e certe proprietà geometriche.