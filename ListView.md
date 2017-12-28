# 建立`ColumnHeader`  
'ColumnHeader header1 = new ColumnHeader();`  
# `Header`參數  
`header1.Text = "col1";`  
`header1.TextAlign = HorizontalAlignment.Center;`  
`header1.Width = 90;`  
# 加入  
`listView1.Columns.Add(header1);`  
# 輸入值  
`ListViewItem item1 = new ListViewItem("row1");`  
`item1.SubItems.Add("row2");`  
`listView1.Items.Add(item1);`  