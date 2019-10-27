
    Mat mat_img_object_mask = new Mat(RS_depthSize, DepthType.Cv8U, 1);
    CvInvoke.InRange(mat_img_show, new ScalarArray(new MCvScalar(70, 100, 250)), new ScalarArray(new MCvScalar(70, 100, 250)), mat_img_object_mask);

