---
cssclasses:
  - ip
---
#empty 

[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Filtri/Filtri non lineari|Teoria]]

## Filtri di rango

`ordfilt2(I, order, domain)` ordina i pixel nel vicinato definito da `domain` e prende il pixel in posizione `order`.

```MatLab
I = imread('eight.tif');
J = imnoise(I, 'salt & pepper', 0.02);
K = medfilt2(J, [3 3]);

figure;
subplot(1,3,1), imshow(I), title('Originale');
subplot(1,3,2), imshow(J), title('Rumore sale e pepe');
subplot(1,3,3), imshow(K), title('Mediano 3x3');
```

Equivalenti: minimo `ordfilt2(I,1,ones(3,3))`, massimo `ordfilt2(I,9,ones(3,3))` e mediana `ordfilt2(I,5,ones(3,3))`.

## Confronto dei filtri con diversi rumori

```MatLab
I = imread('cameraman.tif');
Ngauss = imnoise(I, 'gaussian', 0, 0.01);
Nsalt = imnoise(I, 'salt & pepper', 0.05);
Nspeckle = imnoise(I, 'speckle', 0.04);

Hmean = fspecial('average', [3 3]);
Hgauss = fspecial('gaussian', [3 3]);

F_gauss_mean = imfilter(Ngauss, Hmean);
F_gauss_gauss = imfilter(Ngauss, Hgauss);
F_gauss_med = medfilt2(Ngauss, [3 3]);

F_salt_mean = imfilter(Nsalt, Hmean);
F_salt_gauss = imfilter(Nsalt, Hgauss);
F_salt_med = medfilt2(Nsalt, [3 3]);

F_speckle_mean = imfilter(Nspeckle, Hmean);
F_speckle_gauss = imfilter(Nspeckle, Hgauss);
F_speckle_med = medfilt2(Nspeckle, [3 3]);

figure;
subplot(4,4,1), imshow(I), title('Originale');
subplot(4,4,5), imshow(Ngauss), title('Gaussiano');
subplot(4,4,6), imshow(F_gauss_mean), title('Media');
subplot(4,4,7), imshow(F_gauss_gauss), title('Gaussiano');
subplot(4,4,8), imshow(F_gauss_med), title('Mediano');
subplot(4,4,9), imshow(Nsalt), title('Sale e pepe');
subplot(4,4,10), imshow(F_salt_mean), title('Media');
subplot(4,4,11), imshow(F_salt_gauss), title('Gaussiano');
subplot(4,4,12), imshow(F_salt_med), title('Mediano');
subplot(4,4,13), imshow(Nspeckle), title('Speckle');
subplot(4,4,14), imshow(F_speckle_mean), title('Media');
subplot(4,4,15), imshow(F_speckle_gauss), title('Gaussiano');
subplot(4,4,16), imshow(F_speckle_med), title('Mediano');
```