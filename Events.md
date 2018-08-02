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
所以`onMyfunction`裡面  


    private void OnServerOn(object sender, EventArgs e)
    {
    //do something
    }