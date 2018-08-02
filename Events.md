# 簡介  
events 就是"觸發"，像是按下按鈕後就會觸發onClick的function。  
button這個control(控制項)已經有預設很多觸發可以"訂閱"，  
當"訂閱"了某個"觸發"，可能是click, mouse move...等。當觸發時，就會執行function。  
## 使用情況  
有時在thread裡的時候，可能在某些時刻希望觸發某些function。  
一般可以在thread裡面呼叫function，但當把這些有迴圈的thread變成class時，  
你無法更改function的名稱，就要用到event了。  
# 自製event  
  
## 不帶參數  
### 建立event  
首先建立event  
` public event EventHandler myHandler;`  
建立"觸發function"  

    protected virtual void OnEvent(EventArgs e)
    {
    if (myHandler!= null)
    myHandler(this, e);
    }

然後在class裡面希望呼叫event的節點的地方加上  
`OnEvent(EventArgs.Empty);`  
### 使用event  
訂閱event，onMyfunction就是會被處發的function(這裡跟event的OnEvent不一樣，這裡是寫你真正要做的事情)。
`myHandler += onMyfunction;`  
如果event被包成class，那記得...應該會變成  
`class.handler += onMyfunction`  
所以`onMyfunction`裡面  


    private void onMyfunction(object sender, EventArgs e)
    {
    //do something
    }

  

## 帶參數event  
要帶參數的話，就像是onClick跟onMouseDown，onClick無法得知滑鼠座標，但另一個可以。  
### 建立Args  
首先要先建立另一個class，範例為只有一個參數在其中。  

    public class MyArgs : EventArgs
    {
    public string Value { get; set; }
    }

### 重新定義Handler  
`public delegate void myEventHandler(object sender, MyArgs e);`  
### 一樣建立handler  
`public event myEventHandler myHandler_withValue;`  
再來一樣(只是Args換掉)  

    protected virtual void OnEvent_withValue(MyArgs e)
    {
    if (myHandler_withValue != null)
    myHandler_withValue(this, e);
    }

觸發的地方  

    MyArgs args = new MyArgs ();
    args.Value = "test";
    OnEvent_withValue(args);

### 使用  
使用都一樣，就改個Args就可以了
`myHandler_withValue+= onMyfunction_withValue;`  


    private void onMyfunction_withValue(object sender, MyArgs e)
    {
    //do something with e.value = ...
    }