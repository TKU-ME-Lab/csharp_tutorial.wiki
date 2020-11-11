`using System.IO;`
# 讀取部分  
## 利用SteamReader  

    StreamReader sr = new StreamReader("data.txt", Encoding.Default);
    String line;
    while ((line = sr.ReadLine()) != null)
       Console.WriteLine(line.ToString());
    sr.Close();

## 直接全部讀取  

    string[] allString = System.IO.File.ReadAllLines("data.txt");

每行就會被放陣列之中(e.g. 100行 就跟 = new String[100]一樣)  

# 寫入部分

    StreamWriter sw = new StreamWriter("data.txt",false);
    sw.WriteLine("hello world");
    sw.Flush();
    sw.Close();

StreamWriter中的true代表從最下面開始寫  
若是false則會從頭開始，這樣**會被覆寫!!**  
相信這樣也知道怎麼覆寫了  