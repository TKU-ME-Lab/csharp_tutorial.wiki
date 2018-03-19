# 使用  
工具箱chart  
在 屬性→Series→chartType 可以改變圖表型態(圓餅圖、直方圖...等)  
# 程式  
## column  
在屬性Series中可以增加更多的資料集  
若現在有Series1跟Series2  

    chart1.Series["Series1"].Points.Add(1000);
    chart1.Series["Series1"].Points.Add(2000);

    chart1.Series["Series2"].Points.Add(500);
    chart1.Series["Series2"].Points.Add(1000);


