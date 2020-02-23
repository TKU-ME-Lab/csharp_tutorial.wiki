
    public void attantionMark(IInputOutputArray mat, int x, int y)
        {
            Mat points = new Mat(3, 1, DepthType.Cv32S, 2);
            Int32[] fill = { x - 30, y , x + 30, y , x + 0, y -52 };
            points.SetTo(fill);

            CvInvoke.FillConvexPoly(mat, points, new MCvScalar(42, 212, 255));
            CvInvoke.Polylines(mat, points, true, new MCvScalar(1, 1, 1), 3, LineType.AntiAlias);
            CvInvoke.PutText(mat, "!", new Point(x-5,y-10), FontFace.HersheyComplex, 1, new MCvScalar(1, 1, 1), 3);
        }

