# 安裝
C#參考的
[Download MySQL Installer](https://dev.mysql.com/downloads/installer/)
`using MySql.Data.MySqlClient;`

連結方法    

    MySqlConnection conn = new MySqlConnection("連結字串");
    conn.Open();

可以在建造MySqlCommand的時候用  

    MySqlCommand command = conn.CreateCommand();
    command.CommandText = "mySQL字串"

或可以先把Text丟進去  

    MySqlCommand command = new MySqlCommand("mySQL字串", conn);

再來是執行  
直接執行然後回傳影響的row數  

    command.ExecuteNonQuery();

或是要開啟reader  

    MySqlDataReader reader = command .ExecuteReader();
