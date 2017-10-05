# 簡介  
Emgu CV is a cross platform .Net wrapper to the OpenCV image processing library.  
總之EmguCV就是 .NET的 OpenCV.
# 下載  
[EmguCV wiki](http://www.emgu.com/wiki/index.php/Main_Page)  
可以到裡面的download下載Emgu  
[download link](https://sourceforge.net/projects/emgucv/files/)  
  
# 安裝  
* 電腦設定
使用跟OpenCV有點像 要設[環境參數]  
`C:\Emgu\emgucv-windesktop 3.2.0.2682\bin`  
`C:\Emgu\emgucv-windesktop 3.2.0.2682\bin\x64`  
* 參考設定
方案總管 右鍵 加入參考  
把bin中的 .dll 都加進去  
  
# 使用  
## webcam範例  
### include  
`using Emgu.CV`  
`using Emgu.Util`  
`using Emgu.CV.Structure`  
`using Emgu.CV.CvEnum`  

### code  

    ICapture webCam = null;
    webCam = new VideoCapture(0);
    imageBox1.Image = webCam.QueryFrame();

### notes  
EmguCV 3.x 主要是使用`Mat`的格式  
所以不要再使用`image<byte,rbg>`這種格式了  
