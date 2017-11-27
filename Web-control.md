# IE
舊版IE的程式大概這樣就可以了

     private void button_login2_Click(object sender, EventArgs e)
        {          
            object missing = null; //開起IE navigate用
            SHDocVw.InternetExplorer IE_AUTO_OPEN_IE = null; //IE 視窗
         
            IE_AUTO_OPEN_IE.Visible = true;
            IE_AUTO_OPEN_IE.Navigate("https://www.google.com.tw/", ref missing, ref missing, ref missing, ref missing);

            Thread.Sleep(2000);//data-initial-value
            mshtml.HTMLDocument doc = IE_AUTO_OPEN_IE.Document;      
                      
            doc.getElementById("gb_70").click();
            doc.getElementById("lst-ib").setAttribute("value", "hello world");
        }
        public static SHDocVw.WebBrowser getWebBrowser(string url)
        {
            var shell = new Shell32.Shell();
            var windows = (SHDocVw.IShellWindows)shell.Windows();
            SHDocVw.WebBrowser ie;
            foreach (object window in windows)
            {
                ie = window as SHDocVw.WebBrowser;//MicrosoftEdge
                if (ie != null && string.Equals(System.IO.Path.GetFileName(ie.FullName), "iexplore.exe", StringComparison.CurrentCultureIgnoreCase))
                {
                    if (ie.LocationURL == url)
                    {
                        return ie;
                    }
                }
            }
            return null;
        }

詳細看這裡 再改一改
[壹讀](https://read01.com/zh-tw/kzaPP.html#.Whw5_EqWaUk)


# 安裝WebDriver
[WebDriver](https://docs.microsoft.com/en-us/microsoft-edge/dev-guide/tools/webdriver)
下載 然後網站上有C#範例  

[安裝指南](https://automatetheplanet.com/microsoft-edge-webdriver-what-everybody-ought-know-about/)  
所以在NuGet要加入 Selenium.WebDriver或是要多安裝Firefox跟Chrome版的      
後面我用fireFox  
因為edge目前失敗  