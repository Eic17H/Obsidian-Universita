---
cssclasses:
  - ip
---
## Erosione, dilatazione, apertura e chiusura

```MatLab
I = imread('shapes.tif');
se = strel('square', 50);

eroded = imerode(I, se);
dilated = imdilate(I, se);
opened = imopen(I, se);
closed = imclose(I, se);

figure;
subplot(2,3,1), imshow(I), title('Originale');
subplot(2,3,2), imshow(eroded), title('Erosione');
subplot(2,3,3), imshow(dilated), title('Dilatazione');
subplot(2,3,4), imshow(opened), title('Apertura');
subplot(2,3,5), imshow(closed), title('Chiusura');
```

## Rimozione di piccoli quadrati

```MatLab
I = imread('small-squares.tif');
se = strel('square', 13);
I_open = imopen(I, se);

figure;
subplot(1,2,1), imshow(I), title('Originale');
subplot(1,2,2), imshow(I_open), title('Apertura 13x13');
```

## Morfologia in scala di grigio

```MatLab
I = imread('dowels.tif');
I_smooth = I;

figure;
subplot(1,6,1), imshow(I), title('Originale');

for r = 1:5
    se = strel('disk', r);
    I_smooth = imclose(imopen(I_smooth, se), se);
    subplot(1,6,r+1), imshow(I_smooth), title(sprintf('r=%d', r));
end
```

## Granulometria

La superficie residua dopo aperture progressive indica quali dimensioni degli oggetti sono state eliminate.

```MatLab
I = imread('dowels.tif');
sumpixels = zeros(1,36);

for k = 0:35
    se = strel('disk', k);
    I_open = imopen(I, se);
    sumpixels(k+1) = sum(I_open(:));
end

figure;
subplot(1,2,1);
plot(0:35, sumpixels);
xlabel('Raggio');
ylabel('Area');

subplot(1,2,2);
plot(0:34, -diff(sumpixels));
xlabel('Raggio');
ylabel('Riduzione della superficie');
```
