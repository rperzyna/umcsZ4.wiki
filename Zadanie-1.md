W tym zadaniu chciałbym aby do Waszych projektów zostały dodane 3 moduły - opierając się na dokumentacji i przykładach z developers.arcgis.com

***


**1. Moduł wyboru mapy podkładowej**

Dokumentacja: 

https://developers.arcgis.com/javascript/latest/guide/select-a-basemap/

Po dodaniu - zakomentować w script.js wszystkie mapy (map1,map2,map3) oprócz WebMap (map4). Mamy widget do zmiany map podkładowych.

![](https://github.com/rperzyna/umcsZ4/blob/master/3c.PNG)

***

**2. Moduł rysowania na mapie**

Dokumentacja:

https://developers.arcgis.com/javascript/latest/guide/draw-graphics/

Mapą na której rysujemy będzie nasza webMapa. W przykładzie jest odwołanie do zwykłej map. Zwróćcie uwagę gdzie dodajecie
```javascript
layers: [layer]
```
jest trochę inaczej niż w przykładzie

![](https://github.com/rperzyna/umcsZ4/blob/master/3b.PNG)

***

**3. Moduł dodawania warstwy shp z AGOL**

Dokumentacja: 

https://developers.arcgis.com/javascript/latest/guide/add-layers-to-a-map/

Warstwa do dodania: 
```
https://services3.arcgis.com/GVgbJbqm8hXASVYi/ArcGIS/rest/services/USA%20States/FeatureServer/0
```

![](https://github.com/rperzyna/umcsZ4/blob/master/3a.PNG)