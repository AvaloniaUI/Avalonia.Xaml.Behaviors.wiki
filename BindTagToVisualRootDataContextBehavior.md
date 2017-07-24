Binds `Grid`'s control (named `grid`) `Tag` property to `UserControl`'s `DataContext` property. This can be used in any `DataTemplate` to access `VisualRoot`'s `DataContext` like `UserControl` or `Window`.

```XAML
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:i="clr-namespace:Avalonia.Xaml.Interactivity;assembly=Avalonia.Xaml.Interactivity"
             xmlns:ia="clr-namespace:Avalonia.Xaml.Interactions.Core;assembly=Avalonia.Xaml.Interactions"
             xmlns:iac="clr-namespace:Avalonia.Xaml.Interactions.Custom;assembly=Avalonia.Xaml.Interactions.Custom">
    <ListBox>
        <ListBox.ItemTemplate>
            <DataTemplate>
                <Grid Name="grid">
                    <i:Interaction.Behaviors>
                        <iac:BindTagToVisualRootDataContextBehavior/>
                    </i:Interaction.Behaviors>
                    <Button Command="{Binding ElementName=grid, Path=Tag.YourCommand}"/>
                </Grid>
            </DataTemplate>
        </ListBox.ItemTemplate>      
    </ListBox>
</UserControl>
```