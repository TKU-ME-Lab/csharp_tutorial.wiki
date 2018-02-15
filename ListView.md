# 建立`ColumnHeader`  
`ColumnHeader header1 = new ColumnHeader();`  
# `Header`參數  
`header1.Text = "col1";`  
`header1.TextAlign = HorizontalAlignment.Center;`  
`header1.Width = 90;`  
# 加入  
`listView1.Columns.Add(header1);`  
# 輸入值  
`ListViewItem item1 = new ListViewItem("col1");`  
`item1.SubItems.Add("col2");`  
`listView1.Items.Add(item1);`  
# 多選  
屬性調整後  

    private void listView_path_SelectedIndexChanged(object sender, EventArgs e)
        {
            ListView.SelectedListViewItemCollection select = this.listView_path.SelectedItems;

            foreach (ListViewItem item in select)
            {
              int i = int.Parse(item.SubItems[1].Text);
              //以此類推
            }
        }
