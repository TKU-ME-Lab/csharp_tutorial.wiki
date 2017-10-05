### 文字處理
`string temp = "aaa" + textBox.Text + "bbb"`   
可改為  
`string temp = $"aaa{textBox.Text}bbb"`   
  
### 部分類別 partial  

    public partial class Employee
    {
        public void DoWork()
        {
        }
    }
    
    public partial class Employee
    {
        public void GoToLunch()
        {
        }
    }

  
這裡剛好說到set跟get的部分  
[C# tips](https://www.pluralsight.com/guides/microsoft-net/tips-for-writing-better-c-code)