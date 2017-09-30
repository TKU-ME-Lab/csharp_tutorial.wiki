連結方法    

    MySqlConnection conn = new MySqlConnection("_連結字串_");
    conn.Open();

可以在建造MySqlCommand的時候用  

    MySqlCommand command = conn.CreateCommand();
    command.CommandText = "_mySQL字串_"

或可以先把Text丟進去  

    MySqlCommand command = new MySqlCommand("_mySQL字串_", conn);

再來是執行  
直接執行然後回傳影響的row數  

    command.ExecuteNonQuery();

或是要開啟reader  

    MySqlDataReader reader = command .ExecuteReader();
