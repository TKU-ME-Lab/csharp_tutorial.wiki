# WPF  
## 只能輸入數字  
xmal加入

    PreviewTextInput="NumberValidationTextBox"

cs加入  

    private void NumberValidationTextBox(object sender, TextCompositionEventArgs e)
    {
        System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex("[^0-9]+");
        e.Handled = regex.IsMatch(e.Text);
    }

## 成為setting box (滑鼠按下變成可修改，按下Enter後將參數設定給某個變數)  
連結參數與元件  

    double settingValue = 0;
    setToSettingBlock(textbox1, (val) => { settingValue = val; });


    public delegate void ValueHandler(double val)  
        
    public void setToSettingBlock(TextBox tb, ValueHandler valueHandler)
    {
        tb.IsReadOnly = true;
        tb.Background = new SolidColorBrush(Color.FromRgb(200, 200, 200));
        tb.PreviewMouseDown += ((sender, e) =>
        {
            ((TextBox)sender).IsReadOnly = false;
            tb.Background = new SolidColorBrush(Color.FromRgb(255, 255, 255));
        });
        tb.KeyDown += ((sender, e) =>
        {
            if (e.Key == Key.Enter)
            {
                ((TextBox)sender).IsReadOnly = true;
                tb.Background = new SolidColorBrush(Color.FromRgb(200, 200, 200));
                valueHandler.Invoke(double.Parse(((TextBox)sender).Text));
            }
        });

    }
