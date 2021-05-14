# WPF  
## Drop event  
### .xmal  
`AllowDrop = "True"`  
### .cs  
    private void Btn_loadFolder_Drop(object sender, DragEventArgs e)
    {
        if (e.Data.GetDataPresent(DataFormats.FileDrop))
        {
            string[] files = (string[])e.Data.GetData(DataFormats.FileDrop);
            if (files.Count() > 1)
            {
                MessageBox.Show("one file only");
                return;
            }
            string OpenFolder = files[0];//or files
        }
    }

