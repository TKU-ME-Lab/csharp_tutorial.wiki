# 建立執行續  

    private Thread thread1 = null;  
    this.thread1 = new Thread(() => threadFunction());  
    this.thread1.Start();

## 在執行緒中使用controls的物件(invoke)  
`this.Invoke((MethodInvoker)(() => textBox1.Text = "text"));`  

# 平行處理  
`Parallel.For(0, 100, (i) =>{});`  
# task  
跟執行續很像，就是直接開一個執行續的感覺  
`Task.Run(()=> delay());`  
## 非同步 await async  
但是如果今天我希望做完task才到下一行，就要加上await，記得function 也要加上 async (在回傳型態前)  
`await Task.Run(()=> delay());`  
# WPF
`this.Dispatcher.Invoke((Action)(() =>{textBox1.Text = "text";}));`

`if (!Dispatcher.CheckAccess())`  
`   Dispatcher.Invoke(DispatcherPriority.Normal, (Action)(()=> {textBox1.Text = "text";}));`

### doEvents

        Action action = delegate { };
        Dispatcher.CurrentDispatcher.Invoke(DispatcherPriority.Input, action);

