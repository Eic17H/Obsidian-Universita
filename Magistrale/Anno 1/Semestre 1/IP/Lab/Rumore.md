---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Rumore|Teoria]]

## Generazione dei rumori

```MatLab
I = imread('cameraman.tif');

Jg = imnoise(I, 'gaussian', 0, 0.01);
Jsp = imnoise(I, 'salt & pepper', 0.05);
Jspk = imnoise(I, 'speckle', 0.04);
Jp = imnoise(I, 'poisson');

figure;
subplot(2,3,1), imshow(I), title('Originale');
subplot(2,3,2), imshow(Jg), title('Gaussiano');
subplot(2,3,3), imshow(Jsp), title('Sale e pepe');
subplot(2,3,4), imshow(Jspk), title('Speckle');
subplot(2,3,5), imshow(Jp), title('Poisson');
```

Per rumore gaussiano di media e varianza variabile si usa `localvar`; Poisson dipende direttamente dai livelli dell'immagine.