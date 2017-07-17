```XAML
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:i="clr-namespace:Avalonia.Xaml.Interactivity;assembly=Avalonia.Xaml.Interactivity"
             xmlns:ia="clr-namespace:Avalonia.Xaml.Interactions.Core;assembly=Avalonia.Xaml.Interactions"
             xmlns:iac="clr-namespace:Avalonia.Xaml.Interactions.Custom;assembly=Avalonia.Xaml.Interactions.Custom">
    <Grid>
        <ListBox Items="{Binding Items}" SelectedItem="{Binding CurrentItem, Mode=TwoWay}">
            <ListBox.DataTemplates>
                <DataTemplate>
                    <Grid Cursor="Hand">
                        <i:Interaction.Behaviors>
                            <iac:SelectListBoxItemOnPointerMovedBehavior/>
                        </i:Interaction.Behaviors>
                        <TextBlock Text="{Binding Name}" ToolTip.Tip="{Binding Name}"/>
                    </Grid>
                </DataTemplate>
            </ListBox.DataTemplates>
        </ListBox>
    </Grid>
</UserControl>
```