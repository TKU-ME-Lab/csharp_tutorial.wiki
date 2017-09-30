先記錄兩種方法  

     MySqlConnection conn = new MySqlConnection("server=" + "127.0.0.1" + ";port=" + textBox_MySQL_port.Text + ";uid=root;password=;database=testbeacon");
            MySqlCommand command = conn.CreateCommand();
            conn.Open();
            command.CommandText = "INSERT INTO `data` (`time`, `iBeacon`, `position`, `RSS`) VALUES (CURRENT_TIMESTAMP, '" + beacon.ToString() + "', '" + position.ToString() + "', '" + rnd.ToString() + "');";//寫資料
            command.ExecuteNonQuery();//Executes a Transact-SQL statement against the connection and returns the number of rows affected.

這是用來寫資料的