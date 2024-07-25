# Development Guide DataSource


## DataSource Context

```csharp

[EntryCoraDataSource(
    dataSourceType: typeof(ExecutableAppDataSourceContext),
    optionType: typeof(ExecutableAppDataSourceOption),
    settingsContextType: typeof(ExecutableAppDataSourceOptionViewModel),
    name: "Executable App",
    description: "Execute an executable app with the selected files.",
    defaultTitle: "DefaultApp"
)]
[EntryCoraDataSourceDefaultTitle(ApplicationLanguage.en_US, "Default App")]
[EntryCoraDataSourceDefaultTitle(ApplicationLanguage.ko_KR, "기본 앱")]
[EntryCoraDataSourceName(ApplicationLanguage.en_US, "Executable App")]
[EntryCoraDataSourceName(ApplicationLanguage.ko_KR, "실행 앱")]
[EntryCoraDataSourceDescription(ApplicationLanguage.en_US, "Execute an executable app with the selected files")]
[EntryCoraDataSourceDescription(ApplicationLanguage.ko_KR, "실행 앱을 통해 선택된 파일들을 실행")]
public class ExecutableAppDataSourceContext : DataSourceContext
{
    public string ExecutableAppPath { get; set; }
    public string CommandLineArguments { get; set; }

    public override void OnCreate(IServiceProvider services, DataSourceState state)
    {

    }

    public override void OnStateChanged(DataSourceState state)
    {
        if (state.CustomSettigns is not ExecutableAppDataSourceOption option)
        {
            return;
        }

        ExecutableAppPath = option.ExecutableAppPath;
        CommandLineArguments = option.CommandLineArguments;
    }

    public void Execute(List<string> paths)
    {
        var arguments = paths.Select(path => $"{CommandLineArguments} {path}");

        foreach (var argument in arguments)
        {
            ProcessStartInfo processStartInfo = new()
            {
                FileName = ExecutableAppPath,
                Arguments = argument,
                UseShellExecute = true,
                CreateNoWindow = false,
                WindowStyle = ProcessWindowStyle.Hidden
            };
            try
            {
                using (var process = Process.Start(processStartInfo))
                {
                    process?.WaitForExit();
                }
            }
            catch (Exception e)
            {
                Debug.WriteLine(e.Message);
            }
        }
    }
}
```

## DataSource Option

```csharp
public class ExecutableAppDataSourceOption
{
    public string ExecutableAppPath { get; set; }
    public string CommandLineArguments { get; set; }
}
```

## DataSource Settings Option Context

```csharp

public partial class ExecutableAppDataSourceOptionViewModel :
    CustomSettingsContext
{
    protected override void OnCreate(object? defaultOption)
    {
    }

    protected override void OnContextChanged()
    {
        if (CustomSettings is not ExecutableAppDataSourceOption customSettings)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(ExecutableAppDataSourceOption)}");
        }
        customSettings.ExecutableAppPath = ExecutableAppPath;
        customSettings.CommandLineArguments = CommandLineArguments;
        CustomSettings = customSettings;
    }

    protected override void OnSettingsChanged(object? option)
    {
        if (option is not ExecutableAppDataSourceOption customSettings)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(ExecutableAppDataSourceOption)}");
        }
        ExecutableAppPath = customSettings.ExecutableAppPath;
        CommandLineArguments = customSettings.CommandLineArguments;
    }

    [ObservableProperty]
    private string _executableAppPath;

    [ObservableProperty]
    private string _commandLineArguments;

    [RelayCommand]
    public void OpenFile()
    {
        //OpenedFilePathVisibility = Visibility.Collapsed;

        OpenFileDialog openFileDialog =
            new()
            {
                InitialDirectory = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments),
                Filter = "All files (*.*)|*.*"
            };

        if (openFileDialog.ShowDialog() != true)
        {
            return;
        }

        if (!File.Exists(openFileDialog.FileName))
        {
            return;
        }

        ExecutableAppPath = openFileDialog.FileName;
        //OpenedFilePathVisibility = Visibility.Visible;
    }
}
```

## DataSource Option View

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:local="clr-namespace:Corathing.Widgets.Basics.DataSources.ExecutableApps"
                    xmlns:ui="http://schemas.lepo.co/wpfui/2022/xaml"
                    xmlns:i="http://schemas.microsoft.com/xaml/behaviors"
                    xmlns:localizations="clr-namespace:Corathing.Widgets.Basics.Behaviors"
                    xmlns:materialDesign="http://materialdesigninxaml.net/winfx/xaml/themes"
                    xmlns:settings="clr-namespace:Corathing.UI.WPF.Controls;assembly=Corathing.UI.WPF">
    
    <!-- 참조되는 뷰에서 보이는 컨텍스트 -->
    <DataTemplate DataType="{x:Type local:ExecutableAppDataSourceSelector}">
        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*" />
                <ColumnDefinition Width="Auto" />
            </Grid.ColumnDefinitions>
            <ComboBox Grid.Column="0"
                      Margin="0 0 8 0"
                      x:Name="OutlinedComboBox"
                      materialDesign:HintAssist.Hint="{Binding HintSelectionText}"
                      materialDesign:TextFieldAssist.HasClearButton="True"
                      ItemsSource="{Binding DataSourceContexts}"
                      SelectedItem="{Binding SelectedDataSourceContext}"
                      Style="{StaticResource MaterialDesignComboBox}">
                <ComboBox.ItemTemplate>
                    <DataTemplate>
                        <TextBlock Text="{Binding Name}" />
                    </DataTemplate>
                </ComboBox.ItemTemplate>
            </ComboBox>
            <ui:Button Grid.Column="1"
                       Style="{StaticResource IconButton24}"
                       Icon="{ui:SymbolIcon Settings24}"
                       Command="{Binding OpenDataSourceSettingsCommand}"
                       ToolTip="Manage Datasource" />
        </Grid>
    </DataTemplate>

    <!-- 컨텍스트에 적용 가능한 항목들 -->
    <DataTemplate DataType="{x:Type local:WebSessionDataSourceContext}">
        <StackPanel>
            <settings:SettingsBlock IsDescriptionOnContentRight="True"
                                    CategoryText="WebSession-Context:"
                                    Header="Remove Cookies">
                <ui:Button Appearance="Primary"
                           Command="{Binding AddDataSourceCommand}"
                           Content="Remove"
                           Icon="Add24"
                           Height="40" />
            </settings:SettingsBlock>
        </StackPanel>
    </DataTemplate>

    <!-- Settings View -->
    <!-- Settings View 에 대한 ViewModel을 데이터 타입으로함 -->
    <DataTemplate DataType="{x:Type local:ExecutableAppDataSourceOptionViewModel}">

        <StackPanel>

            <!-- Open Executable File -->
            <settings:SettingsBlock CategoryText="Executable App:"
                                    Header="Executable App">
                <Grid HorizontalAlignment="Stretch">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="*" />
                        <ColumnDefinition Width="Auto" />
                    </Grid.ColumnDefinitions>
                    <TextBox Grid.Column="0"
                             Margin="2,0"
                             Text="{Binding Path=ExecutableAppPath}" />
                    <ui:Button Grid.Column="1"
                               Margin="4 0"
                               Style="{StaticResource IconButton24}"
                               Icon="{ui:SymbolIcon OpenFolder24}"
                               Command="{Binding OpenFileCommand}"
                               ToolTip="Select Executable App" />
                </Grid>
            </settings:SettingsBlock>

            <!-- Command Line Arguments -->
            <settings:SettingsBlock CategoryText="Executable App:"
                                    Header="CommandLine Arguments">
                <TextBox HorizontalAlignment="Stretch"
                         Text="{Binding Path=CommandLineArguments}" />
            </settings:SettingsBlock>
        </StackPanel>

    </DataTemplate>

</ResourceDictionary>
```

## DataSource Selector

```csharp
public partial class ExecutableAppDataSourceSelector : DataSourceSelector<ExecutableAppDataSourceContext>
{
    public ExecutableAppDataSourceSelector(IServiceProvider services, Guid? guid = null) : base(services, guid)
    {
    }
}
```
