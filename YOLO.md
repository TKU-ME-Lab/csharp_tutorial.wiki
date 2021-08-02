# YOLO 介紹  
[YOLO git](https://github.com/AlexeyAB/darknet)  
[Alturos.Yolo](https://github.com/AlturosDestinations/Alturos.Yolo)  

# YOLO with opencv  
## C# NuGet
Emgu.CV 4.2.0.3662
Emgu.CV.runtime.windows.cuda.cufft 10.1.243  
Emgu.CV.runtime.windows.cuda.npp  10.1.243
Emgu.CV.runtime.windows.cuda.dnn 7.5.1  
## code  

    string cfg = "yolov3-tiny-8obj.cfg";
    string weights = "yolov3-tiny-8obj_v2_026.weights";
    string names = "yolov3-tiny-8obj.names";
    Net NN = DnnInvoke.ReadNetFromDarknet(cfg, weights);
    NN.SetPreferableBackend(Emgu.CV.Dnn.Backend.Cuda);
    NN.SetPreferableTarget(Target.Cuda);
    //get image
    Mat readMat = CvInvoke.Imread("yolotest.png");
    Mat blob = DnnInvoke.BlobFromImage(readMat, 1 / 255.0, size: new Size(416, 416), swapRB: true);
    NN.SetInput(blob);
    VectorOfMat vmat = new VectorOfMat();
    NN.Forward(vmat, NN.UnconnectedOutLayersNames);

    VectorOfRect bboxes = new VectorOfRect();
    VectorOfFloat scores = new VectorOfFloat();
    VectorOfInt indices = new VectorOfInt();
    float confThreshold = 0.8f;
    for (int c = 0; c < vmat.Size; c++)
    {
        Mat mat = vmat[c];
        var data = arrayTo2DList(mat.GetData());
        for (int i = 0; i < data.Count; i++)
        {
            var row = data[i];
            var rowsscores = row.Skip(5).ToArray();
            var classId = rowsscores.ToList().IndexOf(rowsscores.Max());
            var confidence = rowsscores[classId];

            if (confidence > confThreshold)
            {
                int center_x = (int)(row[0] * readMat.Width);
                int center_y = (int)(row[1] * readMat.Height);
                int width = (int)(row[2] * readMat.Width);
                int height = (int)(row[3] * readMat.Height);
            
                int x = (int)(center_x - (width / 2));
                int y = (int)(center_y - (height / 2));

                Rectangle rect = new Rectangle(x, y, width, height);

                bboxes.Push(new Rectangle[] { rect });
                indices.Push(new int[] { classId });
                scores.Push(new float[] { confidence });
            }
        }
    }

    DnnInvoke.NMSBoxes(bboxes, scores, confThreshold, 0.3f, indices);
    for (int i = 0; i < indices.ToArray().Length; i++)
    {
        int index = indices[i];
        Rectangle bbox = bboxes[index];
        CvInvoke.Rectangle(readMat, bbox, new MCvScalar(255, 100, 100), 5);
        CvInvoke.PutText(readMat, indices[index].ToString(), new Point(bbox.X, bbox.Y), Emgu.CV.CvEnum.FontFace.HersheyScriptSimplex, 1, new MCvScalar(255, 100, 100), 2);
    }
    CvInvoke.Imwrite("yooooo.png", readMat); 

