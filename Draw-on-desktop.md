
    using System.Runtime.InteropServices;
    
    [DllImport("User32.dll")]
    public static extern IntPtr GetDC(IntPtr hwnd);
    [DllImport("User32.dll")]
    public static extern void ReleaseDC(IntPtr hwnd, IntPtr dc);
    [DllImport("user32.dll")]
    public static extern bool InvalidateRect(IntPtr hwnd, IntPtr lpRect, bool bErase);


            IntPtr desktopPtr = GetDC(IntPtr.Zero);
            Graphics g = Graphics.FromHdc(desktopPtr);

            SolidBrush b = new SolidBrush(Color.LawnGreen);
            g.FillRectangle(b, new Rectangle(0, 0, 1920, 1080));
            //Pen pe = new Pen(Color.FromArgb(200, 0, 0, 200),30);
            //g.DrawLine(pe, 100, 100, 300, 200);
            System.Threading.Thread.Sleep(3000);
            g.Dispose();
            ReleaseDC(IntPtr.Zero, desktopPtr);         

            InvalidateRect(IntPtr.Zero, IntPtr.Zero, true);

            //g.Dispose();
            //ReleaseDC(IntPtr.Zero, desktopPtr);