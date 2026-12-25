---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Morfologia matematica|Teoria]]

## Elemento strutturante

In MATLAB un elemento strutturante si crea con `strel`.

```MatLab
se = strel('disk', 5);
e = imerode(I, se);
d = imdilate(I, se);
o = imopen(I, se);
c = imclose(I, se);
```

Le formule sono:

- apertura: $A\circ B=(A\ominus B)\oplus B$;
- chiusura: $A\bullet B=(A\oplus B)\ominus B$;
- gradiente morfologico: $(A\oplus B)-(A\ominus B)$;
- top-hat: $A-(A\circ B)$;
- bottom-hat: $(A\bullet B)-A$.

## Rimozione di quadrati piccoli

```MatLab
I = imread('small-squares.tif');
se = strel('square', 13);
Ieroded = imerode(I, se);
Iopened = imdilate(Ieroded, se);

figure;
subplot(1,3,1), imshow(I), title('Originale');
subplot(1,3,2), imshow(Ieroded), title('Erosione');
subplot(1,3,3), imshow(Iopened), title('Opening');
```

## Morphological smoothing in scala di grigio

```MatLab
I = imread('dowels.tif');
se = strel('disk', 5);
smoothed = imclose(imopen(I, se), se);

figure;
subplot(1,2,1), imshow(I), title('Originale');
subplot(1,2,2), imshow(smoothed), title('Closing dell apertura');

smoothedSequence = I;
for r = 1:5
    se = strel('disk', r);
    smoothedSequence = imclose(imopen(smoothedSequence, se), se);
end

figure;
subplot(1,2,1), imshow(I), title('Originale');
subplot(1,2,2), imshow(smoothedSequence), title('Smoothing sequenziale');
```

## Granulometria

La superficie rimossa a ogni dimensione dell'elemento strutturante permette di stimare la distribuzione delle dimensioni degli oggetti.

```MatLab
I = imread('dowels.tif');
surface = zeros(1,36);
for r = 0:35
    se = strel('disk', r);
    opened = imopen(I, se);
    surface(r+1) = sum(opened(:));
end

figure;
subplot(1,2,1), plot(0:35, surface);
xlabel('Raggio'), ylabel('Surface area');
subplot(1,2,2), plot(-diff(surface));
xlabel('Raggio'), ylabel('Riduzione della surface area');
```
