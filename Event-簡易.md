# 介紹  
event 是觸發事件，像是button click事件  
所以是可以自己寫一個觸發事件的  
# 程式  
可以先參考這裡[Link](http://me1237guy.pixnet.net/blog/post/65140795-c%23-delegate-and-event-%E5%A7%94%E8%A8%97%E8%88%87%E4%BA%8B%E4%BB%B6)  
首先必須寫一個class  

    public class MyEventClass
    {
        public delegate void myEventHandler(object sender, EventArgs e);
        public event myEventHandler myEvent;

        public void callEvent()
        {
            if (myEvent != null)
            {
                Console.WriteLine("事件開始");
                myEvent(this, null);
            }
        }

    }

再來先建立class  
`public MyEventClass _event = new MyEventClass();`  
加入事件(或像是訂閱事件的感覺)  
`_event.myEvent += new MyEventClass.myEventHandler(doWhileEvent);`  
其中`doWhileEvent`是事件觸發後會執行的函式  

    private void doWhileEvent(object sender, EventArgs e)
    {
      Console.WriteLine("事件發生了喔");
    }

所以現在只要任何人`callEvent()`就可以觸發任何訂閱他的人，像是這裡的`doWhileEvent`