---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Descrizione/Bordi|Teoria]]

Data un'immagine binaria `BW`, usiamo `bwboundaries(BW)` per tracciare i bordi degli oggetti. La funzione rende `B`, un array di posizioni dei pixel lungo il bordo. Prende anche un secondo parametro opzionale, che può essere `"holes"` (di default) o `"noholes"`.

Usiamo anche `regionprops` [[Magistrale/Anno 1/Semestre 1/IP/Teoria/Descrizione|come visto]].

## Point and line detection

```MatLab
I = imread('test_pattern_with_single_pixel.tif');
H = [-1 -1 -1; -1 8 -1; -1 -1 -1];
R = abs(imfilter(im2double(I), H));
T = max(R(:));
points = R >= T;

figure;
subplot(1,2,1), imshow(I), title('Originale');
subplot(1,2,2), imshow(points), title('Punti rilevati');
```

## Edge detection

MATLAB dispone dei metodi Sobel, Prewitt, Roberts, Canny e Laplaciano del Gaussiano.

```MatLab
I = imread('cameraman.tif');

Esobel = edge(I, 'sobel');
Eprewitt = edge(I, 'prewitt');
Eroberts = edge(I, 'roberts');
Ecanny = edge(I, 'canny');

figure;
subplot(2,3,1), imshow(I), title('Originale');
subplot(2,3,2), imshow(Esobel), title('Sobel');
subplot(2,3,3), imshow(Eprewitt), title('Prewitt');
subplot(2,3,4), imshow(Eroberts), title('Roberts');
subplot(2,3,5), imshow(Ecanny), title('Canny');
```

Prima dell'edge detection conviene ridurre rumore gaussiano con un filtro gaussiano e rumore sale e pepe con un filtro mediano.

```MatLab
I = imread('cameraman.tif');
In = imnoise(I, 'gaussian', 0, 0.01);
Is = imnoise(I, 'salt & pepper', 0.05);

InFiltered = imfilter(In, fspecial('gaussian', [3 3]));
IsFiltered = medfilt2(Is, [3 3]);

figure;
subplot(2,2,1), imshow(edge(In, 'sobel')), title('Sobel su rumore gaussiano');
subplot(2,2,2), imshow(edge(InFiltered, 'canny')), title('Canny dopo filtro gaussiano');
subplot(2,2,3), imshow(edge(Is, 'sobel')), title('Sobel su sale e pepe');
subplot(2,2,4), imshow(edge(IsFiltered, 'canny')), title('Canny dopo mediana');
```

