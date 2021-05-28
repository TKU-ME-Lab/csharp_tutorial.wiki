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
# WPF  
在listView裡  
style  

    <ListView.ItemContainerStyle>
      <Style TargetType="ListViewItem">
        <Setter Property="HorizontalContentAlignment" Value="Stretch" />
      </Style>
    </ListView.ItemContainerStyle>

head(上面的是有checkbox的) 
 
    <ListView.View>
      <GridView>
    
      <GridViewColumn  Header="c" Width="30" >
        <GridViewColumn.CellTemplate>
          <DataTemplate>
            <Grid Background="Transparent">
              <CheckBox IsChecked="{Binding isChecked}"/>
            </Grid>
          </DataTemplate>
        </GridViewColumn.CellTemplate>
      </GridViewColumn>

      <GridViewColumn  Header="Gen" Width="80" >
        <GridViewColumn.CellTemplate>
          <DataTemplate>
            <Grid Background="Transparent">
              <TextBlock Text="{Binding Col1}" Foreground="{Binding Color1}"/>
            </Grid>
          </DataTemplate>
        </GridViewColumn.CellTemplate>
      </GridViewColumn>

      </GridView>
    </ListView.View>

想要改Title的顏色  

    <GridView.ColumnHeaderContainerStyle>
        <Style TargetType="{x:Type GridViewColumnHeader}">
            <!-- Set any properties you want to set -->
            <Setter Property="Background" Value="LightBlue" />
            <Setter Property="Foreground" Value="Black" />
            <Setter Property="FontWeight" Value="Bold" />
        </Style>
    </GridView.ColumnHeaderContainerStyle>

想要置中data(如果Value是Stretch那就可以個別修改)  

    <ListView.ItemContainerStyle>
        <Style TargetType="ListViewItem">
            <Setter Property="HorizontalContentAlignment" Value="Center"/>
        </Style>
    </ListView.ItemContainerStyle>

## 程式  

    public class ListViewData : INotifyPropertyChanged
    {
        bool _check;
        string col1;

        public ListViewData(string col1, SolidColorBrush C1)
        {
            _check = false;
            Col1 = col1;
            Color1 = C1;

        }
      public bool isChecked
        {
            set
            {
                _check = value;
                NotifyPropertyChanged("isChecked");
            }
            get { return _check; }
        }
        public string Col1 //Binding
        {
            set
            {
                col1 = value;
                //有了這個才會更新，所以如果是同時更新，那只需要一個參數是這麼寫就可以了
                NotifyPropertyChanged("Col1");//Binding 
            }
            get { return col1; }
        }

        public SolidColorBrush Color1 { get; set; } = new SolidColorBrush(Colors.Black);

        public event PropertyChangedEventHandler PropertyChanged;
        protected void NotifyPropertyChanged(string propertyName)
        {
            if (PropertyChanged != null)
            { PropertyChanged(this, new PropertyChangedEventArgs(propertyName)); }
        }
    }

變數設定  

    ObservableCollection<ListViewData> ListViewDataCollection = new ObservableCollection<ListViewData>();

連結  

    LV_myListView.ItemsSource = ListViewDataCollection;

### 取得選擇的index  

    ListView listView = sender as ListView;
    int selectIndex = listView.SelectedIndex;
    string selectString = ListViewDataCollection[selectIndex].Col1.ToString();

