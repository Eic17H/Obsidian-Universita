---
cssclasses:
  - ip
---
Esercizio: data un'immagine, fai un'immagine per ogni componente connessa usando la morfologia matematica.

```MatLab
f = imread("Desktop/ten-objects.tif");
figure
imshow(f);
l = bwlabel(f);
figure;
for i = 1:max(l(:))
    subplot(4,3,i + (i>3) + (i>4));
    imshow(l == i);
end
```

![[Pasted image 20261119122433.png]]

Immagine originale:

![[Pasted image 20261119122512.png]]

## Soglia globale iterativa

```MatLab
function [g, T] = iter_thresh(f)
T = 0.5 * (double(min(f(:))) + double(max(f(:))));

for k = 1:100
    g = f >= T;
    Tnext = 0.5 * (mean(f(g)) + mean(f(~g)));
    if abs(T - Tnext) < 0.5
        T = Tnext;
        break;
    end
    T = Tnext;
end

g = f >= T;
T = uint8(T);
end
```

## Otsu e soglia adattiva

```MatLab
f = imread('rice.png');

t_otsu = graythresh(f);
g_otsu = imbinarize(f, t_otsu);

g_adaptive = imbinarize(f, adaptthresh(f, 0.5));

se = strel('disk', 15);
f_top = imtophat(f, se);
g_top = imbinarize(f_top, graythresh(f_top));

figure;
subplot(2,2,1), imshow(f), title('Originale');
subplot(2,2,2), imshow(g_otsu), title('Otsu');
subplot(2,2,3), imshow(g_adaptive), title('Adattiva');
subplot(2,2,4), imshow(g_top), title('Top-hat + Otsu');
```

## Region growing

```MatLab
function [g, NR, SI, TI] = regiongrow(f, S, T)
f = double(f);

if isscalar(S)
    SI = f == S;
else
    SI = bwmorph(S, 'shrink', Inf);
end

J = find(SI);
seedValues = f(J);
TI = false(size(f));

for k = 1:numel(seedValues)
    S = abs(f - seedValues(k)) <= T;
    TI = TI | S;
end

SI = imreconstruct(SI, TI);
[g, NR] = bwlabel(SI, 8);
end

f = imread('defective_weld.tif');
[g, NR] = regiongrow(f, 255, 1);

figure;
subplot(1,3,1), imshow(f), title('Originale');
subplot(1,3,2), imshow(g > 0), title('Regione rilevata');
subplot(1,3,3), imshow(im2double(f)/2 + im2double(g > 0)/2), title('Sovrapposizione');
```

## Watershed con marker

```MatLab
I = imread('rice.png');
BW = imbinarize(I);
BW = imclearborder(BW);

D = bwdist(~BW);
mask = imextendedmax(D, 1);
D2 = imimposemin(-D, mask);
L = watershed(D2);

result = BW;
result(L == 0) = 0;

figure;
subplot(1,3,1), imshow(BW), title('Binaria');
subplot(1,3,2), imshow(mask), title('Marker interni');
subplot(1,3,3), imshow(result), title('Watershed controllata');

[~, count] = bwlabel(result, 8);
fprintf('Oggetti: %d\n', count);
```

