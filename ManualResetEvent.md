
    private static ManualResetEvent connectDone = new ManualResetEvent(false);
    connectDone.Set();
    connectDone.WaitOne();
