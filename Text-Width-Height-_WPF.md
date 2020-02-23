
    static class Tools
    {
    static public double textWidth(string text, double size = 16)
    {
    Typeface myTypeface = new Typeface("Microsoft JhengHei UI");
    FormattedText ft = new FormattedText(text, CultureInfo.InstalledUICulture, FlowDirection.LeftToRight, myTypeface, size, new SolidColorBrush());
    return ft.Width;
    }
    static public double textHeight(string text, double size = 16)
    {
    Typeface myTypeface = new Typeface("Microsoft JhengHei UI");
    FormattedText ft = new FormattedText(text, CultureInfo.InstalledUICulture, FlowDirection.LeftToRight, myTypeface, size, new SolidColorBrush());
    return ft.Height;
    }
    }
