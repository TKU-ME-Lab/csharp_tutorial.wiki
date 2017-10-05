# 安裝
C# 要參考的東西  
[Download MySQL Installer](https://dev.mysql.com/downloads/installer/)  


# 使用   
### Connection   
`using MySql.Data.MySqlClient;` 

    MySqlConnection conn = new MySqlConnection("連結字串");
    conn.Open();
  
### command     
可以在建造MySqlCommand的時候用  

    MySqlCommand command = conn.CreateCommand();
    command.CommandText = "mySQL字串"

或可以先把Text丟進去  

    MySqlCommand command = new MySqlCommand("mySQL字串", conn);

### Execut or Reader     
再來是執行  
直接執行然後回傳影響的row數  

    command.ExecuteNonQuery();

或是要開啟reader  

    MySqlDataReader reader = command .ExecuteReader();


## mySQL語法

    "INSERT INTO `data` (`time`, `iBeacon`, `position`, `RSS`) VALUES (CURRENT_TIMESTAMP, '" + beacon.ToString() + "', '" + position.ToString() + "', '" + rnd.ToString() + "');"

