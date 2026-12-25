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

## Soglia iterativa e Otsu

```MatLab
I = imread('noisy_fingerprint.tif');
[g, T] = iter_thresh(I);

TOtsu = graythresh(I);
gOtsu = imbinarize(I, TOtsu);

figure;
subplot(2,2,1), imshow(I), title('Originale');
subplot(2,2,2), imhist(I), title('Istogramma');
subplot(2,2,3), imshow(g), title(sprintf('Iterativa, T=%d',T));
subplot(2,2,4), imshow(gOtsu), title('Otsu');
```

`iter_thresh` deve essere nel percorso MATLAB. Una soglia locale è preferibile quando l'illuminazione non è uniforme.

## Soglia adattativa e top-hat

```MatLab
I = imread('rice.png');

BWotsu = imbinarize(I, graythresh(I));
BWadaptive = imbinarize(I, adaptthresh(I));

se = strel('disk', 50);
Itop = imadjust(imsubtract(I, imopen(I, se)));
BWtop = imbinarize(Itop, graythresh(Itop));

figure;
subplot(2,2,1), imshow(I), title('Originale');
subplot(2,2,2), imshow(BWotsu), title('Otsu');
subplot(2,2,3), imshow(BWadaptive), title('Soglia adattativa');
subplot(2,2,4), imshow(BWtop), title('Top-hat e Otsu');
```

## Pipeline completa per contare i chicchi di riso

```MatLab
I = imread('rice.png');
I = imadjust(I);

se = strel('disk', 10);
BW = imbinarize(imtophat(I, se));
BW = bwareaopen(BW, 50);
BW = imclearborder(BW);

[labels, objectCount] = bwlabel(BW);
fprintf('Oggetti completamente contenuti nell immagine: %d\n', objectCount);

figure;
subplot(1,3,1), imshow(I), title('Originale');
subplot(1,3,2), imshow(BW), title('Segmentazione pulita');
subplot(1,3,3), imshow(label2rgb(labels, 'jet', 'k')), title('Oggetti');
```

