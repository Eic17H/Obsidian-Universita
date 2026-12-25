---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Trasformata di Fourier|Teoria]]

## Trasformata 2D e visualizzazione

```MatLab
f = imread('cameraman.tif');

F = fft2(f);
S = abs(F);

Fc = fftshift(F);
Sc = abs(Fc);
Se = log(1 + Sc);

figure;
subplot(2,2,1), imshow(f), title('Immagine');
subplot(2,2,2), imshow(S, []), title('Spettro');
subplot(2,2,3), imshow(Sc, []), title('Spettro centrato');
subplot(2,2,4), imshow(Se, []), title('Spettro logaritmico');
```

Il punto centrale dello spettro contiene il termine a frequenza nulla. Nelle immagini è utile usare `fftshift` per visualizzare le basse frequenze al centro.

## Trasformata inversa

```MatLab
f = imread('cameraman.tif');
F = fft2(f);
fr = real(ifft2(F));

figure;
subplot(1,2,1), imshow(f), title('Originale');
subplot(1,2,2), imshow(fr, []), title('Dopo FFT e IFFT');
```

Si può usare `real(ifft2(F))` perché la parte immaginaria dell'antitrasformata è dovuta agli errori numerici quando l'ingresso è reale.

## Confronto convoluzione spaziale e filtraggio in frequenza

Il filtraggio nel dominio spaziale e nel dominio delle frequenze usa lo stesso filtro solo dopo averlo convertito con `freqz2`.

```MatLab
f = imread('cameraman.tif');
h = fspecial('sobel')';

[P, Q] = deal(2*size(f,1)-1, 2*size(f,2)-1);
H = fftshift(freqz2(h, P, Q));

F = fft2(f, P, Q);
G = H .* F;
g_freq = real(ifft2(G));
g_freq = g_freq(1:size(f,1), 1:size(f,2));

g_spatial = imfilter(f, h, 'replicate');

figure;
subplot(1,3,1), imshow(f), title('Originale');
subplot(1,3,2), imshow(g_freq, []), title('Dominio delle frequenze');
subplot(1,3,3), imshow(g_spatial, []), title('Dominio spaziale');

fprintf('MSE: %.6f\n', immse(g_spatial, im2uint8(g_freq)));
```