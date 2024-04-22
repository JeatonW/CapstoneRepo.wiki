# IDE Hotkeys GUI
we have moved away from the Tkinter GUI and have gone with a better and more modern looking GUI, WPF. Windows Presentation Format allows us to make modern GUI and makes developing that GUI super easy with the project view.

# Main Window
![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/3289f7fc-cedb-4603-81e6-e1de58826e20)
```
<Window x:Class="ModernDesign.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:ModernDesign"
        xmlns:viewModel ="clr-namespace:ModernDesign.MVVM.ViewModel"
        mc:Ignorable="d"
        Height="600" 
        Width="920"
        WindowStyle="None"
        ResizeMode="NoResize"
        Background="Transparent"
        AllowsTransparency="True">
    
    <Window.DataContext>
        <viewModel:MainViewModel/>
    </Window.DataContext>
        
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="45"/>
            <RowDefinition/>
        </Grid.RowDefinitions>
        <Border Background="#272537" MouseDown="DragWithHeader">
            <Grid  Grid.Row="0" >
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="460"/>
                    <ColumnDefinition Width="460"/>

                </Grid.ColumnDefinitions>

                <Grid HorizontalAlignment="Left">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="45"/>
                        <ColumnDefinition Width="15*"/>
                        <ColumnDefinition Width="45"/>
                        <ColumnDefinition Width="45*"/>
                    </Grid.ColumnDefinitions>
                    <TextBlock Grid.Column="2" HorizontalAlignment="Left" Text="Hotkeys" FontSize="32" FontFamily="Segoe UI" Foreground="white" Grid.ColumnSpan="2" Margin="38,0,0,0" Width="121"/>
                    <Image  Source="{StaticResource I}"/>
                    <Image  Source="{StaticResource D}" Grid.ColumnSpan="2" Margin="41,0,4,0"/>
                    <Image  Source="{StaticResource E}" Grid.ColumnSpan="2" Margin="37,0,7,0" Grid.Column="1"/>
                </Grid>

                <Grid Grid.Column="2" HorizontalAlignment="Right">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="45"/>
                        <ColumnDefinition Width="45"/>
                    </Grid.ColumnDefinitions>
                    <Button Grid.Column="1" FontSize="28" Click="CloseButton_Click" Name="CloseButton" Content="X" Width="45" Background="Transparent" BorderBrush="{x:Null}" />


                    <Button Grid.Column="0" FontSize="50" Click="Minimize_Click" Name="MinimizeButton" Background="Transparent" BorderBrush="{x:Null}">
                        <TextBlock Grid.Column="0" Width="45 " Background="Transparent" Text="&#x0304;" TextAlignment="Center" TextWrapping="Wrap"/>
                    </Button>

                </Grid>
            </Grid>
        </Border>
        <Border Background="#FF2D2D30" Grid.Row="1">
        <Grid Grid.Row="1">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="250"/>
                <ColumnDefinition/>
            </Grid.ColumnDefinitions>

            <Border Background="#272537" CornerRadius="10 10 10 10" Grid.Row="0" Margin="10 10 10 10">
            <StackPanel Grid.Column="0" Margin="10 10 10 10">
                    <RadioButton Content="Home"
                                 Height="75"
                                 Foreground="White" 
                                 FontSize="38"
                                 Style="{StaticResource MenuButtonTheme}"
                                 IsChecked="True"
                                 Command="{Binding HomeViewCommand}"/>
                    <RadioButton Content="CreateScript"
                                 Height="75"
                                 Foreground="White" 
                                 FontSize="36"
                                 Style="{StaticResource MenuButtonTheme}"
                                 Command="{Binding CreateScripCommand}"/>
                    <RadioButton Content="Load Script"
                                 Height="75"
                                 Foreground="White" 
                                 FontSize="38"
                                 Style="{StaticResource MenuButtonTheme}"/>     


            </StackPanel>
                
            </Border>
            <ContentControl Grid.Column="1"
                                Margin="10"
                                Content="{Binding CurrentView}"
                                VerticalAlignment="Top">
                    
             </ContentControl>       
            <!-- this is where the main view gets swapped out-->
             
        </Grid>
        </Border>
    </Grid>
</Window>
```


this code above is what controls the whole layout of the main view. its basically just a bunch of grids with the panel on the left being a RadioButton and then to the right of that is a content view where i can programmatically swap it out with other views. there are only 2 views right now.

# View 1: HomeView.xaml
![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/f8fe4123-a649-434f-ae97-61a07ff30532)
```
<UserControl x:Class="ModernDesign.MVVM.View.HomeView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:local="clr-namespace:ModernDesign.MVVM.View"
             mc:Ignorable="d" 
             d:DesignHeight="540" d:DesignWidth="650">
    <StackPanel>
        <TextBlock Text="Welcome To the IDE HotKey System"
                   Foreground="white"
                   FontSize="28"
                   HorizontalAlignment="Center"/>
        <StackPanel Orientation="Horizontal">
            <Border Width="650"
                    Height="500"
                    Background="#272537">
                <Border.Clip>
                    <RectangleGeometry RadiusX="10"
                                       RadiusY="10"
                                       Rect="0,0,650,500"/>
                </Border.Clip>
                <TextBlock Text="IDE Hotkeys aims to allow users to create customized preset commands within their preferred IDE to streamline coding and reduce the amount of time programmers have to spend moving their mouse. It is a fully customizable hotkey system that is powered through a self-created pseudo-language and python modules. ​"
                           FontSize="26"
                           HorizontalAlignment="Center"
                           VerticalAlignment="Top"
                           Margin="0,50,0,0" 
                           TextWrapping="Wrap" 
                           Width="607" 
                           Foreground="White">

                </TextBlock>
            </Border>
        </StackPanel>



    </StackPanel>
</UserControl>
```
the code above is a simple stack panel with a huge text box filling the whole thing to display our description. this box gets put in the MainWindow by default and will change back upon selecting the Home button on the left

# View 2: Edit Script
![image](https://github.com/JeatonW/CapstoneRepo/assets/71780851/0cab09ce-a944-4351-96ab-733a4a218932)
```
<UserControl x:Class="ModernDesign.MVVM.View.CreateScriptView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:local="clr-namespace:ModernDesign.MVVM.View"
             mc:Ignorable="d" 
             d:DesignHeight="550" d:DesignWidth="650"
             Background="Transparent" >
    <Grid>
        <Grid>
            <Grid.RowDefinitions>
                <RowDefinition Height="40"/>
                <RowDefinition Height="440"/>
                <RowDefinition Height="90"/>
            </Grid.RowDefinitions>
                
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="650"/>
                
            </Grid.ColumnDefinitions>
            <TextBox Grid.Row="1" Height="480" x:Name="ScriptTextBox" AcceptsReturn="True" AcceptsTab="True"
             HorizontalScrollBarVisibility="Auto" VerticalScrollBarVisibility="Auto"
             FontFamily="Consolas" FontSize="14"/>

            <Border Background="#272537" Grid.Row="2" VerticalAlignment="Top" CornerRadius="0,0,10,10" >
                
                <Grid Margin="10 5 0 5" HorizontalAlignment="Left">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="45"/>
                        <ColumnDefinition Width="10"/>
                        <ColumnDefinition Width="45*"/>
                        
                          
                </Grid.ColumnDefinitions>

                    <Button Grid.Column="0" VerticalAlignment="Top" Height="40" Width="45" Content="Save" FontSize="20" Click="SaveButton_Click">
                        <Button.Resources>
                            <Style TargetType="Border">
                                <Setter Property="CornerRadius" Value="5"/>
                            </Style>
                        </Button.Resources>
                    </Button>

                    <Button Grid.Column="2" Content="Check Script" FontSize="20" Click="CheckBox">
                        <Button.Resources>
                            <Style TargetType="Border">
                                <Setter Property="CornerRadius" Value="5"/>
                            </Style>
                        </Button.Resources>
                    </Button>
                </Grid>
            </Border>

            <Border Background="#272537" Grid.Row="0" VerticalAlignment="Top" CornerRadius="10,10,0,0" Height="40" >

                <Grid Margin="10 5 0 5" HorizontalAlignment="Left">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="90*"/>
                        <ColumnDefinition Width="45*"/>
                        <ColumnDefinition/>
                    </Grid.ColumnDefinitions>
                    <Border Background="Transparent" Grid.Column="0" CornerRadius="18,18,18,18">
                        <TextBlock VerticalAlignment="Center" Height="auto" Width="auto" Text="Name of File:" FontSize="18" Foreground="White"/>
                    </Border>
                    
                    <TextBox Name="fileName" Grid.Column="1" Width="200" FontSize="20" TextAlignment="Left" VerticalAlignment="Center"/>
                </Grid>
            </Border>
        </Grid>
    </Grid>
</UserControl>
```
this menu is put into the main window when selecting the CreateScript button. when ever the user types in the box and wants to check the syntax they can click the Check Script button at the bottom. the program controlling this window in the background then takes the text in the text box and saves it to a txt file. that file is then ran through the cmd as input to out Reader.py the returned output of Reader.py is then displayed in a message box to tell them if there was an error anywhere or that it compiled correctly.
