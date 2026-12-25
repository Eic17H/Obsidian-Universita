---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Filtri/Sharpening|Teoria]]

## Sharpening con Laplaciano

Per un Laplaciano con centro negativo, il costo di sharpening è $g=f-c\nabla^2f$ oppure, nel caso già visto a lezione, si usa il segno opposto.

```MatLab
I = imread('moon.tif');

Hlap = fspecial('laplacian', 0.2);
laplacian = imfilter(im2double(I), Hlap, 'replicate');
sharp = im2double(I) - laplacian;
sharp = mat2gray(sharp);

figure;
subplot(1,3,1), imshow(I), title('Originale');
subplot(1,3,2), imshow(mat2gray(laplacian)), title('Laplaciano');
subplot(1,3,3), imshow(sharp), title('Sharpened');

fprintf('Deviazione standard originale: %.4f\n', std(double(I(:))));
fprintf('Deviazione standard sharpened: %.4f\n', std(sharp(:)));
```

## Sharpening con Sobel

Il risultato del Sobel deve essere convertito in intensità coerente con l'immagine originale prima della somma.

```MatLab
I = im2double(imread('moon.tif'));
Sx = fspecial('sobel');
Sy = Sx';

Gx = imfilter(I, Sx, 'replicate');
Gy = imfilter(I, Sy, 'replicate');
G = hypot(Gx, Gy);
G = mat2gray(G);

sharp = mat2gray(I + G);
figure;
subplot(1,3,1), imshow(I), title('Originale');
subplot(1,3,2), imshow(G), title('Modulo del gradiente');
subplot(1,3,3), imshow(sharp), title('Sharpened con Sobel');
```
