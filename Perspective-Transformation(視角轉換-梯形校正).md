
    Mat mat = new Mat();
    var dst = new[] { new PointF(0,0), new PointF(0, 720), new PointF(1280, 720), new PointF(1280, 0) };
    var src = new[] { new PointF(-100, 0), new PointF(200, 720), new PointF(1080, 720), new PointF(1380, 0)};

    var matrix = CvInvoke.GetPerspectiveTransform(src, dst);
    CvInvoke.WarpPerspective(mat, mat, matrix,new Size(1280,720));

要只有點的話  

    PointF[] input = new[]{new PointF(0, 0)};
    PointF[] output  = CvInvoke.PerspectiveTransform(input, matrix);

