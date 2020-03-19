### 攝影機使用方法前面提過([link](https://github.com/TKU-ME-Lab/csharp_tutorial/wiki/EmguCV-3.x#webcam%E7%AF%84%E4%BE%8B))   
     
### 若要使用OpenCV的東西可以參考[阿洲OpenCV](http://monkeycoding.com/?page_id=12)    
使用時只需要加上CvInvoke就可以做到跟OpenCV幾乎一樣的東西    
### Mat 格式     
Mat_<uchar>對應CV_8U    
Mat_<char>對應CV_8S  
Mat_<short>對應CV_16S  
Mat_<int>對應CV_32S  
Mat_<float>對應CV_32F  
Mat_<double>對應CV_64F  
### WPF顯示在imagebox  
need using Emge.CV  
and參考system.drawing  

    public static class BitmapSourceConvert
    {
        [DllImport("gdi32")]
        private static extern int DeleteObject(IntPtr o);

        public static BitmapSource ToBitmapSource(IImage image)
        {

            using (System.Drawing.Bitmap source = image.Bitmap)
            {
                IntPtr ptr = source.GetHbitmap(); //obtain the Hbitmap

                BitmapSource bs = System.Windows.Interop.Imaging.CreateBitmapSourceFromHBitmap(
                    ptr,
                    IntPtr.Zero,
                    Int32Rect.Empty,
                    System.Windows.Media.Imaging.BitmapSizeOptions.FromEmptyOptions());

                DeleteObject(ptr); //release the HBitmap
                return bs;
            }
        }
    }
