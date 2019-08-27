1.建立有回傳值與沒回傳值得function

    public int InstanceMethod(int a, int b)
    {
         Console.WriteLine("Call InstanceMethod ");
         Console.WriteLine("First parametre is {0},second parametre is {1}", a, b);
         return 0;
    }
    static public void StaticMethod()
    {
         Console.WriteLine("Call Static Method");        
    }

2.宣告委派；委派參數，需要與被呼叫的方法一樣，包含回傳型別。

    private delegate void MyDelegate();
    private delegate int MeDelegatePara(int a, int b);

3.引用委派(實體化)，後指定方法

    MyDelegate D = new MyDelegate(MyClass.StaticMethod);

4.呼叫函數(兩種皆可)

    D.Invoke();
    D();
