---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Segmentazione/Regioni|Teoria]]

## Region growing

La regione cresce includendo i pixel per cui la differenza dal seme è entro una tolleranza.

```MatLab
I = imread('defective_weld.tif');
[BW, N, seedImage, testImage] = regiongrow(I, 255, 1);

figure;
subplot(2,2,1), imshow(I), title('Originale');
subplot(2,2,2), imhist(I), title('Istogramma');
subplot(2,2,3), imshow(BW), title('Region growing');
subplot(2,2,4), imshow(im2double(I)/2 + im2double(BW)/2), title('Sovrapposizione');

fprintf('Numero di regioni: %d\n', N);
```

Se i semi sono più punti si può passare una maschera binaria al posto dello scalare.

## Watershed con marker

Per separare oggetti che si toccano si usa prima la trasformata distanza, poi marker interni ed esterni per limitare l'over-segmentazione.

```MatLab
I = imread('rice.png');
se = strel('disk', 10);
BW = imbinarize(imtophat(I, se));
BW = bwareaopen(BW, 50);

D = bwdist(~BW);
internalMarkers = imextendedmax(D, 1);
externalMarkers = bwdist(BW) > 3;
markers = internalMarkers | externalMarkers;

D2 = imimposemin(-D, markers);
L = watershed(D2);
BWmarked = BW;
BWmarked(L == 0) = 0;
BWmarked = imclearborder(BWmarked);

[labels, count] = bwlabel(BWmarked);
fprintf('Oggetti con watershed marker-controlled: %d\n', count);

figure;
subplot(1,3,1), imshow(BW), title('Segmentazione iniziale');
subplot(1,3,2), imshow(markers), title('Marker');
subplot(1,3,3), imshow(BWmarked), title('Watershed');
```

## Descrittori di regione

```MatLab
I = imread('coins.png');
BW = imfill(imbinarize(I), 'holes');
[labels, count] = bwlabel(BW, 8);

D = regionprops(labels, I, ...
    'Area', 'ConvexArea', 'Solidity', 'Circularity', ...
    'Eccentricity', 'MeanIntensity', 'Centroid');

centroids = cat(1, D.Centroid);
areas = cat(1, D.Area);
circularities = cat(1, D.Circularity);
eccentricities = cat(1, D.Eccentricity);

figure;
imshow(I);
hold on;
plot(centroids(:,1), centroids(:,2), 'r*');
text(centroids(:,1), centroids(:,2), num2str(areas), ...
    'Color','red','HorizontalAlignment','center','FontSize',8);
hold off;

T = table((1:count)', areas, circularities, eccentricities, ...
    'VariableNames', {'Object','Area','Circularity','Eccentricity'});
disp(T);
```

Per separare gli oggetti grandi da quelli piccoli si può confrontare ogni area con la media.
