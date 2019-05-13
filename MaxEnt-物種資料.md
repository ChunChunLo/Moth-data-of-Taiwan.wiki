# 資料來源  
**Moth data :** EnjoyMothforPBI20180809.xlsx  >>> 190028筆紀錄  
**Moth list :** Moth checklist.xlsx  
**Grid :** 台灣本島以及離島澎金馬(含東沙) 1 km<sup>2</sup> 陸域網格 (g1km_epsg4326)  


# 資料庫現況 
* 現況：[蛾類資料時空間尺度](https://github.com/ChunChunLo/Moth-data-of-Taiwan/wiki/%E8%9B%BE%E9%A1%9E%E8%B3%87%E6%96%99%E6%99%82%E7%A9%BA%E9%96%93%E5%B0%BA%E5%BA%A6)
* 資料清理  
    1. 對照物種資訊：  
            將蛾類資料庫對上蛾類名錄，僅保留已鑑定之紀錄(鑑定至種)  
                >>> 98918筆紀錄  
    2. 刪除跳海點位:  
            將紀錄套入台灣 1 km<sup>2</sup> 陸域網格  
            >>> 無紀錄跳海  
    3. 匯入網格  
            spatial join 網格，將紀錄套入網格編號  
