
        private void tb_setValue_MouseDown(object sender, MouseEventArgs e)
        {
            ((TextBox)sender).ReadOnly = false;
        }


        private void tb_setValue_KeyPress(object sender, KeyPressEventArgs e)
        {
            if (e.KeyChar == (char)Keys.Enter)
            {
                switch (((TextBox)sender).Name)
                {              
                    case "tb_setValue_movementDelay_ms":
                        ((Form1)this.Tag).value_movementDelay_ms = Convert.ToInt16(tb_setValue_movementDelay_ms.Text);
                        break;
                }
               ((TextBox)sender).ReadOnly = true;
            }
        }

