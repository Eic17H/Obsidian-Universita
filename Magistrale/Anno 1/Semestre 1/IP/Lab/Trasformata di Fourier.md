---
cssclasses:
  - ip
---
#empty 
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Trasformata di Fourier|Teoria]]

## Trasformata 2D e spettro centrato

```MatLab
I = imread('cameraman.tif');
F = fft2(im2double(I));
Fc = fftshift(F);
S = log(1 + abs(Fc));

figure;
subplot(1,3,1), imshow(I), title('Immagine');
subplot(1,3,2), imshow(mat2gray(S)), title('Spettro centrato');
subplot(1,3,3), imshow(real(ifft2(F)), []), title('Ricostruita');
```

Le basse frequenze rappresentano variazioni globali dell'immagine; le alte frequenze rappresentano bordi e dettagli fini.

## Verifica del teorema della convoluzione

Per confrontare il filtraggio spaziale e frequenziale si usa lo stesso padding.

```MatLab
f = im2double(imread('cameraman.tif'));
h = fspecial('gaussian', [9 9], 1);

[rows, cols] = size(f);
[Mr, Nr] = size(h);
PQ = [rows + Mr - 1, cols + Nr - 1];

H = fft2(h, PQ(1), PQ(2));
F = fft2(f, PQ(1), PQ(2));
gFreq = real(ifft2(H .* F));
gFreq = gFreq(1:rows, 1:cols);

gSpatial = imfilter(f, h, 'conv', 'replicate');

figure;
subplot(1,3,1), imshow(f), title('Originale');
subplot(1,3,2), imshow(gFreq, []), title('Dominio delle frequenze');
subplot(1,3,3), imshow(gSpatial, []), title('Dominio spaziale');

d = abs(gFreq - gSpatial);
fprintf('MSE: %.8f\n', mean(d(:).^2));
```

## Filtri passa-basso e passa-alto

Le funzioni forniture durante il corso richiedono che i file `.m` siano nel percorso MATLAB.

```MatLab
f = imread('moon.tif');
[M, N] = size(f);
PQ = [2*M-1, 2*N-1];
D0 = 0.05 * PQ(2);

Hlp = lowpass_filter('gaussian', PQ(1), PQ(2), D0);
Hhp = highpass_filter('gaussian', PQ(1), PQ(2), D0);

flow = freq_dom_filter(f, fftshift(Hlp));
fhigh = freq_dom_filter(f, fftshift(Hhp));

figure;
subplot(1,3,1), imshow(f), title('Originale');
subplot(1,3,2), imshow(flow, []), title('Passa-basso');
subplot(1,3,3), imshow(fhigh, []), title('Passa-alto');
```