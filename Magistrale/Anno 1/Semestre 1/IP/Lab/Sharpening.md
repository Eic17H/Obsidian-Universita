---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Filtri/Sharpening|Teoria]]

## Laplaciano nel dominio spaziale

Per il kernel fornito da `fspecial`, il segno al centro è negativo. Si sottrae quindi il laplaciano dall'immagine originale.

```MatLab
I = imread('moon.tif');
I = im2double(I);

h = fspecial('laplacian', 0.2);
lap = imfilter(I, h, 'replicate');
sharp = I - lap;

figure;
subplot(1,3,1), imshow(I), title('Originale');
subplot(1,3,2), imshow(lap, []), title('Laplaciano');
subplot(1,3,3), imshow(sharp, []), title('Sharpening');

fprintf('Deviazione standard originale: %.4f\n', std(I(:)));
fprintf('Deviazione standard sharpened: %.4f\n', std(sharp(:)));
```

Si usa `I - lap` se il centro del kernel è negativo. Se si usa un kernel con centro positivo, si usa `I + lap` con i coefficienti opportuni.

## Sobel

```MatLab
I = imread('moon.tif');
I = im2double(I);

Sx = fspecial('sobel');
Sy = Sx';

Gx = imfilter(I, Sx, 'replicate');
Gy = imfilter(I, Sy, 'replicate');
G = hypot(Gx, Gy);

sharp = I + G;
sharp = min(max(sharp, 0), 1);

figure;
subplot(1,3,1), imshow(I), title('Originale');
subplot(1,3,2), imshow(G, []), title('Modulo gradiente Sobel');
subplot(1,3,3), imshow(sharp), title('Sharpened');
```
