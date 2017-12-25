神奇invoke  
`this.Invoke((MethodInvoker)(() => textBox1.Text = "text"));`  
  
  
`private Thread thread1 = null;`  
` this.thread1 = new Thread(() => count1());`  
`this.thread2.Start();`