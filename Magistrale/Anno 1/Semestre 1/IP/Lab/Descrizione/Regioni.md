---
cssclasses:
  - ip
---
[[Magistrale/Anno 1/Semestre 1/IP/Teoria/Segmentazione/Regioni|Teoria]]

## Segmentatione e descrittori

```MatLab
I = imread('coins.png');

BW = imbinarize(I);
BW = imfill(BW, 'holes');
BW = imclearborder(BW);
[L, n] = bwlabel(BW, 8);

D = regionprops(L, I, ...
    'Area', 'ConvexArea', 'Solidity', 'Circularity', ...
    'Eccentricity', 'MeanIntensity', 'Centroid');

area = [D.Area]';
convexArea = [D.ConvexArea]';
solidity = [D.Solidity]';
circularity = [D.Circularity]';
eccentricity = [D.Eccentricity]';
meanIntensity = [D.MeanIntensity]';
centroids = cat(1, D.Centroid);

T = table((1:n)', area, convexArea, solidity, circularity, ...
    eccentricity, meanIntensity, 'VariableNames', ...
    {'Object', 'Area', 'ConvexArea', 'Solidity', ...
     'Circularity', 'Eccentricity', 'MeanIntensity'});
disp(T);

figure;
imshow(I);
hold on;
plot(centroids(:,1), centroids(:,2), 'r*');
for k = 1:n
    text(centroids(k,1), centroids(k,2), sprintf('A=%d', round(area(k))), ...
        'Color', 'r', 'HorizontalAlignment', 'center', ...
        'BackgroundColor', [1 1 1]);
end

figure;
scatter(area, circularity, 'filled');
xlabel('Area');
ylabel('Circularity');
grid on;
```

Per separare gli oggetti lungo le dimensioni, si può confrontare `Area` con la sua media:

```MatLab
largeObjects = area > mean(area);
```
