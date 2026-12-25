---
cssclasses:
  - ip
---
# Filtri non lineari

[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Filtri/Filtri non lineari|Teoria]]

I filtri rank ordinano i valori dei pixel della finestra e scelgono un elemento dell'ordine:

- mediana: elemento centrale;
- minimo: primo elemento;
- massimo: ultimo elemento.

```MatLab
I = imread('eight.tif');
J = imnoise(I, 'salt & pepper', 0.02);

mediana = medfilt2(J, [3 3]);
minimo = ordfilt2(J, 1, ones(3));
massimo = ordfilt2(J, 9, ones(3));

figure;
subplot(2,2,1), imshow(I), title('Originale');
subplot(2,2,2), imshow(J), title('Sale e pepe');
subplot(2,2,3), imshow(mediana), title('Mediana 3x3');
subplot(2,2,4), imshow(massimo), title('Max 3x3');
```

## Rumore e filtraggio

```MatLab
I = imread('cameraman.tif');

N_gauss = imnoise(I, 'gaussian', 0, 0.01);
N_sp = imnoise(I, 'salt & pepper', 0.05);
N_speckle = imnoise(I, 'speckle', 0.04);

w_avg = fspecial('average', [3 3]);
w_gauss = fspecial('gaussian', [3 3], 1);

% Applicazione dei filtri a ciascun tipo di rumore
G_avg = imfilter(N_gauss, w_avg);
G_gauss = imfilter(N_gauss, w_gauss);
G_med = medfilt2(N_gauss, [3 3]);

SP_avg = imfilter(N_sp, w_avg);
SP_gauss = imfilter(N_sp, w_gauss);
SP_med = medfilt2(N_sp, [3 3]);

S_avg = imfilter(N_speckle, w_avg);
S_gauss = imfilter(N_speckle, w_gauss);
S_med = medfilt2(N_speckle, [3 3]);

figure;
montage({I, N_gauss, N_sp, N_speckle}, 'Size', [1 4]);
title('Originale, gaussiano, sale e pepe, speckle');

figure;
montage({G_avg, G_gauss, G_med, SP_avg, SP_gauss, SP_med, S_avg, S_gauss, S_med}, ...
    'Size', [3 3]);
```