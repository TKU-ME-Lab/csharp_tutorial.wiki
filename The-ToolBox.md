# 工具箱  
## Button  
## CheckBox  
## ComboBox  
## Label  
## ListBox  
### basic 
增加到最後一行  
`listbox1.Items.Add("string")`  
插入  
`listbox1.Items.Insert([int 位置], "string")`  
## ListView  
[link](https://github.com/TKU-ME-Lab/csharp_tutorial/wiki/ListView)  
## TextBox  
## ImageBox  
### Introduction  
ImageBox是用來顯示圖片用的  
`ImageBox1.image = new Mat();`  
### Properties  
* SizeMode 
  * Normal:影像尺寸不變，框框從左上開始。(所以可能只顯示左上的影像)  
  * StretchImage:影像縮放到整個fit框框。  
  * AutoSize:框框變成影像大小。  
  * CenterImage:  
  * Zoom:影像會維持比例縮放去fit框框。  

# Contrul用法  
## 尋找control  

    string findText = "label_" + row.ToString() + col.ToString() + "U";
    Label labelFind = (Label)this.Controls.Find(findText, false).FirstOrDefault();


