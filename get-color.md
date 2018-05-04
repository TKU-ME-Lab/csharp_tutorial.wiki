## include  
`using System.Runtime.InteropServices;`  

## Set To zero

            private void setToZero(ref Mat mat)
        {
            byte[] value = new byte[mat.Rows * mat.Cols * mat.ElementSize];
            Marshal.Copy(value, 0, mat.DataPointer, mat.Rows * mat.Cols * mat.ElementSize);
        }

## get color

     public Color GetColor(Mat mat, int row, int col)
        {
            if (mat.NumberOfChannels == 3)
            {
                byte[] value = new byte[3];
                Marshal.Copy(mat.DataPointer + (row * mat.Cols + col) * mat.ElementSize, value, 0, 3);
                Color color = Color.FromArgb(value[2], value[1], value[0]);
                return color;
            }
            else if (mat.NumberOfChannels == 1)
            {
                byte[] value = new byte[1];
                Marshal.Copy(mat.DataPointer + (row * mat.Cols + col) * mat.ElementSize, value, 0, 1);
                Color color = Color.FromArgb(value[0]);
                return color;
            }
            else
                return new Color();
        }

## get value

    public int GetValue(Mat mat, int row, int col)
        {
            if (mat.NumberOfChannels == 1)
            {
                byte[] value = new byte[1];
                Marshal.Copy(mat.DataPointer + (row * mat.Cols + col) * mat.ElementSize, value, 0, 1);
                int V = value[0];
                return V ;
            }
            else
                return -1;
        }
