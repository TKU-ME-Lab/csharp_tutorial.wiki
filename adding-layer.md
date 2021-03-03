

    public static void AddLayer(this IInputOutputArray baseImg, Mat upLayer)
    {
        Mat mask = new Mat(upLayer.Height, upLayer.Width, DepthType.Cv8U, 1);
        CvInvoke.CvtColor(upLayer, mask, ColorConversion.Bgr2Gray);
        CvInvoke.Threshold(mask, mask, 0, 255, ThresholdType.Binary);
        ((Mat)upLayer).CopyTo(baseImg, mask);
    }