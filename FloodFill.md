
Flood fill 的 mask的size必須要+2  

     Mat filling_mask = new Mat(RS_depthSize.Height + 2, RS_depthSize.Width + 2, DepthType.Cv8U, 1);
     filling_mask.SetTo(new MCvScalar(0, 0, 0));
     CvInvoke.FloodFill(mat_img_show, filling_mask, new Point(700, 360), new MCvScalar(70, 100, 250), out Rectangle rect, new MCvScalar(10, 10, 10), new MCvScalar(10, 10, 10));

