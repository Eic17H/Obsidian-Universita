---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Descrizione/Bordi|Teoria]]

Data un'immagine binaria `BW`, usiamo `bwboundaries(BW)` per tracciare i bordi degli oggetti. La funzione rende `B`, un array di posizioni dei pixel lungo il bordo. Prende anche un secondo parametro opzionale, che può essere `"holes"` (di default) o `"noholes"`.

Usiamo anche `regionprops` [[Magistrale/Anno 1/Semestre 1/IP/Teoria/Descrizione|come visto]].

## Rilevazione dei bordi

```MatLab
I = imread('cameraman.tif');

sobel = edge(I, 'sobel');
prewitt = edge(I, 'prewitt');
roberts = edge(I, 'roberts');
canny = edge(I, 'canny');

figure;
subplot(2,3,1), imshow(I), title('Originale');
subplot(2,3,2), imshow(sobel), title('Sobel');
subplot(2,3,3), imshow(prewitt), title('Prewitt');
subplot(2,3,4), imshow(roberts), title('Roberts');
subplot(2,3,5), imshow(canny), title('Canny');
```

Prima di rilevare i bordi si può ridurre il rumore:

```MatLab
N_gauss = imfilter(imnoise(I, 'gaussian', 0, 0.01), ...
    fspecial('gaussian', [3 3], 1));
N_sp = medfilt2(imnoise(I, 'salt & pepper', 0.05), [3 3]);

figure;
subplot(1,2,1), imshow(edge(N_gauss, 'canny')), title('Gaussiano + Canny');
subplot(1,2,2), imshow(edge(N_sp, 'canny')), title('Sale e pepe + Canny');
```

## Rilevazione dei punti

```MatLab
I = imread('test_pattern_with_single_pixel.tif');
h = [-1 -1 -1; -1 8 -1; -1 -1 -1];

R = abs(imfilter(double(I), h));
T = max(R(:));
BW = R >= T;

figure;
subplot(1,3,1), imshow(I), title('Originale');
subplot(1,3,2), imshow(BW), title('Punti rilevati');
subplot(1,3,3), imshow(imadd(I, im2uint8(BW))), title('Sovrapposizione');
```

