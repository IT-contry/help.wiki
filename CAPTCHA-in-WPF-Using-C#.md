Welcome to the help wiki!



Добро пожаловать в Вики!


![](https://csharpcorner.azureedge.net/UploadFile/631fc0/captcha-in-wpf-using-C-Sharp/Images/Clipbc5.jpg)

![](https://csharpcorner.azureedge.net/UploadFile/631fc0/captcha-in-wpf-using-C-Sharp/Images/c3.jpg)

> HAML

```
<Window x:Class="Ceptcha_in_WPF.MainWindow"

        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"

        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"

        Title="MainWindow" Height="350" Width="525" Background="{x:Null}">

    <Grid Background="{x:Null}" Visibility="Visible">

        <TextBox Height="53" HorizontalAlignment="Left" FontSize="28" Foreground="Red" FontStyle="Italic" FontWeight="Heavy" Margin="86,105,0,0" Name="textBox1" VerticalAlignment="Top" Width="202" Background="{x:Null}" FontStretch="UltraCondensed"></TextBox>

        <Button Content="Click" Height="31" HorizontalAlignment="Left" Margin="112,200,0,0" Name="button1" VerticalAlignment="Top" Width="161" Click="button1_Click" />

    </Grid>

</Window>
```

> C#

```
using System;

using System.Collections.Generic;

using System.Linq;

using System.Text;

using System.Windows;

using System.Windows.Controls;

using System.Windows.Data;

using System.Windows.Documents;

using System.Windows.Input;

using System.Windows.Media;

using System.Windows.Media.Imaging;

using System.Windows.Navigation;

using System.Windows.Shapes;

 

namespace Ceptcha_in_WPF

{

    /// <summary>

    /// Interaction logic for MainWindow.xaml

    /// </summary>

    public partial class MainWindow : Window

    {

        public MainWindow()

        {

            InitializeComponent();

        }

 

 

        private void button1_Click(object sender, RoutedEventArgs e)

        {

            String allowchar = " ";

            allowchar = "A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z";

            allowchar += "a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,y,z";

            allowchar += "1,2,3,4,5,6,7,8,9,0";

            char [] a = {','};

            String [] ar = allowchar.Split(a);

            String pwd = " ";

            string temp = " ";

            Random r = new Random();

       

            for (int i = 0; i < 6; i++)

            {

                temp = ar [(r.Next(0,ar.Length))];

           

                pwd += temp;

            }

           

            textBox1.Text =pwd ;

        }

    }

}
```