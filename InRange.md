
    Mat mat_img_object_mask = new Mat(RS_depthSize, DepthType.Cv8U, 1);
    CvInvoke.InRange(mat_img_show, new ScalarArray(new MCvScalar(70, 100, 250)), new ScalarArray(new MCvScalar(70, 100, 250)), mat_img_object_mask);

### 完整範例  

    //轉HSV
    Mat mat_ball_mask = new Mat(1080, 1920, DepthType.Cv8U, 1);
    Mat mat_hsv = new Mat();
    CvInvoke.CvtColor(readMat, mat_hsv, ColorConversion.Bgr2Hsv);
    //In Range
    ScalarArray lower = new ScalarArray(new MCvScalar(12, 160, 180));
    ScalarArray upper = new ScalarArray(new MCvScalar(20, 220, 255));
    CvInvoke.InRange(mat_hsv,lower, upper, mat_ball_mask);

    //侵蝕 膨脹
    Mat element = CvInvoke.GetStructuringElement(ElementShape.Rectangle, new Size(5, 5), new Point(-1, -1));
    CvInvoke.Erode(mat_ball_mask, mat_ball_mask, element, new Point(-1, -1), 1, BorderType.Default, new MCvScalar(0, 0, 0));
    CvInvoke.Dilate(mat_ball_mask, mat_ball_mask, element, new Point(-1, -1), 3, BorderType.Default, new MCvScalar(0, 0, 0));
    //找 bounding box
    Rectangle rect_ball = CvInvoke.BoundingRectangle(mat_ball_mask);
    CvInvoke.Rectangle(readMat, rect_ball, new MCvScalar(13, 159, 230), 5);
    CvInvoke.PutText(readMat, "Ball", new Point(rect_ball.X, rect_ball.Y - 10), FontFace.HersheyDuplex, 2, new MCvScalar(13, 159, 230), 2);

