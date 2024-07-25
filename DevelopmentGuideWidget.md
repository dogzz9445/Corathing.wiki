# Development Guide Widget

## Widget Context

```csharp
[EntryCoraWidget(
    contextType: typeof(OpenerWidgetContext),
    customSettingsType: typeof(OpenerOption),
    customSettingsContextType: typeof(OpenerOptionContext),
    name: "Create Opener",
    description: "Open files or folders or links.",
    menuPath: "Default/Opener",
    menuOrder: 0
    )]
[EntryCoraWidgetName(ApplicationLanguage.en_US, "Opener")]
[EntryCoraWidgetName(ApplicationLanguage.ko_KR, "열기")]
[EntryCoraWidgetDescription(ApplicationLanguage.en_US, "Provide opening files or folders or links")]
[EntryCoraWidgetDescription(ApplicationLanguage.ko_KR, "파일, 폴더, 링크 열기 기능 제공")]
[EntryCoraWidgetDefaultTitle(ApplicationLanguage.en_US, "Opener")]
[EntryCoraWidgetDefaultTitle(ApplicationLanguage.ko_KR, "열기")]
public partial class OpenerWidgetContext : WidgetContext
{
    [ObservableProperty]
    private OpenerType _openerType = OpenerType.Files;

    [ObservableProperty]
    private string? _icon;

    [ObservableProperty]
    private ImageSource? _imageIcon;

    [ObservableProperty]
    private ObservableCollection<string>? _filePaths;

    [ObservableProperty]
    private ObservableCollection<string>? _folderPaths;

    [ObservableProperty]
    private ObservableCollection<string>? _links;

    [ObservableProperty]
    private ExecutableAppDataSourceContext? _executableAppDataSourceContext;

    public override void OnCreate(IServiceProvider services, WidgetState state)
    {
        FilePaths = new ObservableCollection<string>();
        FolderPaths = new ObservableCollection<string>();
        Links = new ObservableCollection<string>();
        Icon = "Document24";
    }

    public void OnDrop(System.Windows.DragEventArgs e)
    {
        if (e.Data == null || State == null)
            return;

        if (!e.Data.GetDataPresent(DataFormats.FileDrop))
            return;

        if (e.Data.GetData(DataFormats.FileDrop) is not string[] files || files.Length == 0)
            return;

        var isDirectory = File.GetAttributes(files[0]).HasFlag(FileAttributes.Directory);

        if (State.CustomSettings is not OpenerOption option)
            return;

        if (isDirectory)
        {
            option.OpenerType = OpenerType.Folders;
            option.Folders = new List<string>();
            option.Folders.AddRange(files.Where(file =>
                File.GetAttributes(file).HasFlag(FileAttributes.Directory)));
        }
        else
        {
            option.OpenerType = OpenerType.Files;
            option.Files = new List<string>();
            option.Files.AddRange(files.Where(file =>
                !File.GetAttributes(file).HasFlag(FileAttributes.Directory)));
            ImageIcon = GetIcon(files[0]);
        }

        ApplyState(State);
    }

    public override void OnStateChanged(WidgetState state)
    {
        if (state.CustomSettings is not OpenerOption option)
        {
            return;
        }
        OpenerType = option.OpenerType;
        if (OpenerType == OpenerType.Files)
        {
            Icon = "Document24";
        }
        else if (OpenerType == OpenerType.Folders)
        {
            Icon = "Folder24";
        }
        else if (OpenerType == OpenerType.Links)
        {
            Icon = "Link24";
        }

        if (option.Files != null)
        {
            FilePaths?.Clear();
            foreach (var file in option.Files)
            {
                FilePaths?.Add(file);
            }
        }
        if (option.Folders != null)
        {
            FolderPaths?.Clear();
            foreach (var folder in option.Folders)
            {
                FolderPaths?.Add(folder);
            }
        }
        if (option.Links != null)
        {
            Links?.Clear();
            foreach (var link in option.Links)
            {
                Links?.Add(link);
            }
        }

        if (option.ExecutableAppDataSourceId != null && option.ExecutableAppDataSourceId != Guid.Empty)
        {
            var dataSourceService = _services.GetRequiredService<IDataSourceService>();
            ExecutableAppDataSourceContext = dataSourceService.GetDataSourceContext<ExecutableAppDataSourceContext>(option.ExecutableAppDataSourceId);
        }
    }

    public override void OnDestroy()
    {
    }

    [RelayCommand]
    public void Execute()
    {
        switch (OpenerType)
        {
            case OpenerType.Files:
                foreach (var file in FilePaths)
                {
                    if (ExecutableAppDataSourceContext != null)
                    {
                        ExecutableAppDataSourceContext.Execute(FilePaths.ToList());
                    }
                    else
                    {
                        Process.Start(
                            new ProcessStartInfo()
                            {
                                FileName = file,
                                UseShellExecute = true,
                            }
                        );
                    }
                }
                break;
            case OpenerType.Folders:
                foreach (var folder in FolderPaths)
                {
                    Process.Start(
                        new ProcessStartInfo()
                        {
                            FileName = "explorer.exe",
                            Arguments = folder,
                            UseShellExecute = true,
                        }
                    );
                }
                break;
            case OpenerType.Links:
                foreach (var link in Links)
                {
                    Process.Start(
                        new ProcessStartInfo()
                        {
                            FileName = "explorer.exe",
                            Arguments = link,
                            UseShellExecute = true,
                        }
                    );
                }
                break;
        }
    }

    private static ImageSource? GetIcon(string fileName)
    {
        Icon? icon = System.Drawing.Icon.ExtractAssociatedIcon(fileName);
        if (icon == null)
            return null;
        return System.Windows.Interop.Imaging.CreateBitmapSourceFromHIcon(
                    icon.Handle,
                    Int32Rect.Empty,
                    BitmapSizeOptions.FromEmptyOptions());
    }
}
```

## Widget Option
```csharp
public enum OpenerType
{
    Files,
    Folders,
    Links,
}

public enum IconSourceType
{
    System,
    Svg,
    Image,
}

public class OpenerOption
{
    public OpenerType OpenerType { get; set; }
    public List<string>? Files { get; set; }
    public List<string>? Folders { get; set; }
    public List<string>? Links { get; set; }

    [ReferenceCoraDataSourceProperty(typeof(ExecutableAppDataSourceContext))]
    public Guid? ExecutableAppDataSourceId { get; set; }
}
```

## Widget Option Context
```csharp

public partial class FileInfo : ObservableObject
{
    [ObservableProperty]
    private string _fileName;
}

public partial class FolderInfo : ObservableObject
{
    [ObservableProperty]
    private string _folderName;
}

public partial class LinkInfo : ObservableObject
{
    [ObservableProperty]
    private string _linkName;
}


public partial class OpenerOptionContext :
    CustomSettingsContext
{
    protected override void OnCreate(object? defaultOption)
    {
        if (defaultOption is not OpenerOption openerOption)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(OpenerOption)}");
        }
        Files = new ObservableItemCollection<FileInfo>();
        Folders = new ObservableItemCollection<FolderInfo>();
        Links = new ObservableItemCollection<LinkInfo>();
        CustomSettings = openerOption;
        ExecutableAppDataSourceSelector = new ExecutableAppDataSourceSelector(Services);

        Files.ItemPropertyChanged += (s, e) => OnPropertyChanged(nameof(Files));
        Folders.ItemPropertyChanged += (s, e) => OnPropertyChanged(nameof(Folders));
        Links.ItemPropertyChanged += (s, e) => OnPropertyChanged(nameof(Links));
        ExecutableAppDataSourceSelector.PropertyChanged += (sender, args) =>
        {
            OnPropertyChanged(new PropertyChangedEventArgs(nameof(ExecutableAppDataSourceSelector)));
        };
    }

    protected override void OnContextChanged()
    {
        if (CustomSettings is not OpenerOption openerOption)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(OpenerOption)}");
        }
        openerOption.OpenerType = OpenerType;
        openerOption.Files = Files?.Select(file => file.FileName).ToList();
        openerOption.Folders = Folders?.Select(folder => folder.FolderName).ToList();
        openerOption.Links = Links?.Select(folder => folder.LinkName).ToList();
        if (ExecutableAppDataSourceSelector != null &&
            ExecutableAppDataSourceSelector.SelectedDataSourceContext != null)
        {
            openerOption.ExecutableAppDataSourceId =
                ExecutableAppDataSourceSelector.SelectedDataSourceContext.DataSourceId;
        }
        CustomSettings = openerOption;
    }

    protected override void OnSettingsChanged(object? option)
    {
        if (option is not OpenerOption openerOption)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(OpenerOption)}");
        }
        Files?.Clear();
        Folders?.Clear();
        Links?.Clear();

        OpenerType = openerOption.OpenerType;
        openerOption.Files?.ForEach(file => Files?.Add(new FileInfo()
        {
            FileName = file,
        }));
        openerOption.Folders?.ForEach(folder => Folders?.Add(new FolderInfo()
        {
            FolderName = folder,
        }));
        openerOption.Links?.ForEach(link => Links?.Add(new LinkInfo()
        {
            LinkName = link,
        }));
        ExecutableAppDataSourceSelector?.Select(openerOption.ExecutableAppDataSourceId);
    }

    [ObservableProperty]
    private OpenerType _openerType;
    [ObservableProperty]
    private ObservableItemCollection<FileInfo>? _files;
    [ObservableProperty]
    private ObservableItemCollection<FolderInfo>? _folders;
    [ObservableProperty]
    private ObservableItemCollection<LinkInfo>? _links;

    private FileInfo? _selectedFile;

    public FileInfo? SelectedFile
    {
        get => _selectedFile;
        set
        {
            if (_selectedFile != null)
            {
                _selectedFile.PropertyChanged -= SelectedFile_OnPropertyChanged;
            }
            SetProperty(ref _selectedFile, value);
            if (_selectedFile != null)
            {
                _selectedFile.PropertyChanged += SelectedFile_OnPropertyChanged;
            }
        }
    }

    private FolderInfo? _selectedFolder;
    public FolderInfo? SelectedFolder
    {
        get => _selectedFolder;
        set
        {
            if (_selectedFolder != null)
            {
                _selectedFolder.PropertyChanged -= SelectedFolder_OnPropertyChanged;
            }
            SetProperty(ref _selectedFolder, value);
            if (_selectedFolder != null)
            {
                _selectedFolder.PropertyChanged += SelectedFolder_OnPropertyChanged;
            }
        }
    }

    private LinkInfo? _selectedLink;
    public LinkInfo? SelectedLink
    {
        get => _selectedLink;
        set
        {
            if (_selectedLink != null)
            {
                _selectedLink.PropertyChanged -= SelectedLink_OnPropertyChanged;
            }
            SetProperty(ref _selectedLink, value);
            if (_selectedLink != null)
            {
                _selectedLink.PropertyChanged += SelectedLink_OnPropertyChanged;
            }
        }
    }

    [ObservableProperty]
    private ExecutableAppDataSourceSelector? _executableAppDataSourceSelector;

    [RelayCommand]
    public void AddFile()
    {
        Files?.Add(new FileInfo());
    }

    [RelayCommand]
    public void AddFolder()
    {
        Folders?.Add(new FolderInfo());
    }

    [RelayCommand]
    public void AddLink()
    {
        Links?.Add(new LinkInfo());
    }

    [RelayCommand]
    public void RemoveFile(object? file)
    {
        if (file is not FileInfo fileInfo)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(FileInfo)}");
        }
        Files?.Remove(fileInfo);
    }

    [RelayCommand]
    public void RemoveFolder(object? folder)
    {
        if (folder is not FolderInfo folderInfo)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(FolderInfo)}");
        }
        Folders?.Remove(folderInfo);
    }

    [RelayCommand]
    public void RemoveLink(object? link)
    {
        if (link is not LinkInfo linkInfo)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(LinkInfo)}");
        }
        Links?.Remove(linkInfo);
    }

    [RelayCommand]
    public void OpenFile(object? file)
    {
        if (file is not FileInfo fileInfo)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(FileInfo)}");
        }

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

        fileInfo.FileName = openFileDialog.FileName;
        OnPropertyChanged(new PropertyChangedEventArgs(nameof(fileInfo.FileName)));
    }

    [RelayCommand]
    public void OpenFolder(object? folder)
    {
        if (folder is not FolderInfo folderInfo)
        {
            throw new ArgumentException($"Not a valid type for CustomSettings {nameof(FolderInfo)}");
        }

        OpenFolderDialog openFolderDialog = new()
        {
            Multiselect = false,
            InitialDirectory = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments)
        };

        if (openFolderDialog.ShowDialog() != true)
        {
            return;
        }

        if (openFolderDialog.FolderNames.Length == 0)
        {
            return;
        }

        folderInfo.FolderName = string.Join("\n", openFolderDialog.FolderNames);
        OnPropertyChanged(new PropertyChangedEventArgs(nameof(folderInfo.FolderName)));
    }


    private void SelectedFile_OnPropertyChanged(object? sender, PropertyChangedEventArgs e)
    {
        OnPropertyChanged(nameof(SelectedFile));
    }

    private void SelectedFolder_OnPropertyChanged(object? sender, PropertyChangedEventArgs e)
    {
        OnPropertyChanged(nameof(SelectedFolder));
    }

    private void SelectedLink_OnPropertyChanged(object? sender, PropertyChangedEventArgs e)
    {
        OnPropertyChanged(nameof(SelectedLink));
    }
}
```

## Widget View
```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:local="clr-namespace:Corathing.Widgets.Basics.Widgets.Openers"
                    xmlns:system="clr-namespace:System;assembly=mscorlib"
                    xmlns:behaviors="clr-namespace:Corathing.UI.WPF.Behaviors;assembly=Corathing.UI.WPF"
                    xmlns:ui="http://schemas.lepo.co/wpfui/2022/xaml"
                    xmlns:i="http://schemas.microsoft.com/xaml/behaviors"
                    xmlns:localizations="clr-namespace:Corathing.Widgets.Basics.Behaviors"
                    xmlns:materialDesign="http://materialdesigninxaml.net/winfx/xaml/themes"
                    xmlns:settings="clr-namespace:Corathing.UI.WPF.Controls;assembly=Corathing.UI.WPF">
    <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary Source="pack://application:,,,/Corathing.UI.WPF;component/Styles/Button.xaml" />
    </ResourceDictionary.MergedDictionaries>

    <local:OpenerTypeToIndexConverter x:Key="OpenerTypeToIndexConverter" />
    <local:OpenerTypeFilesToVisibleConverter x:Key="OpenerTypeFilesToVisibleConverter" />
    <local:OpenerTypeFoldersToVisibleConverter x:Key="OpenerTypeFoldersToVisibleConverter" />
    <local:OpenerTypeLinksToVisibleConverter x:Key="OpenerTypeLinksToVisibleConverter" />

    <!-- Opener Widget -->
    <DataTemplate DataType="{x:Type local:OpenerWidgetContext}">
        <local:OpenerWidget />
    </DataTemplate>

    <!-- Opener Settings View -->
    <DataTemplate DataType="{x:Type local:OpenerOptionContext}">
        <StackPanel>
            <!-- Open Type -->
            <settings:SettingsBlock IsDescriptionOnContentRight="True"
                                    CategoryText="Opener:"
                                    Header="Type of Open File or Folder">
                <ComboBox MinWidth="200"
                          SelectedIndex="{Binding OpenerType, Converter={StaticResource OpenerTypeToIndexConverter}, Mode=TwoWay}">
                    <ComboBoxItem Content="{localizations:Localization Corathing.Widgets.Basics.Files.OptionTypeFile}" />
                    <ComboBoxItem Content="{localizations:Localization Corathing.Widgets.Basics.Files.OptionTypeFolder}" />
                    <ComboBoxItem Content="{localizations:Localization Corathing.Widgets.Basics.Files.OptionTypeLink}" />
                </ComboBox>
            </settings:SettingsBlock>

            <!-- Files ExecutableAppDataSourceSelector -->
            <settings:SettingsBlock CategoryText="Opener:"
                                    Header="Executable App for Open File or Folder..">
                <ContentPresenter Grid.Row="1"
                                  Content="{Binding ExecutableAppDataSourceSelector}"
                                  DataContext="{Binding ExecutableAppDataSourceSelector}" />
            </settings:SettingsBlock>

            <!-- Files -->
            <settings:SettingsBlock CategoryText="Opener-Files:"
                                    Visibility="{Binding OpenerType, Converter={StaticResource OpenerTypeFilesToVisibleConverter}, Mode=OneWay}"
                                    Header="Files">
                <Grid>
                    <Grid.RowDefinitions>
                        <RowDefinition Height="Auto" />
                        <RowDefinition Height="*" />
                    </Grid.RowDefinitions>
                    <ui:Button Grid.Row="0"
                               Content="Add File"
                               Command="{Binding AddFileCommand}" />
                    <ListBox Grid.Row="1"
                             Style="{StaticResource NoFocusListBoxStyle}"
                             ScrollViewer.HorizontalScrollBarVisibility="Disabled"
                             SelectedItem="{Binding SelectedFile}"
                             ItemsSource="{Binding Files}">
                        <ListBox.ItemTemplate>
                            <DataTemplate DataType="{x:Type local:FileInfo}">
                                <Grid HorizontalAlignment="Stretch"
                                      Focusable="False">
                                    <Grid.ColumnDefinitions>
                                        <ColumnDefinition Width="*" />
                                        <ColumnDefinition Width="Auto" />
                                        <ColumnDefinition Width="Auto" />
                                    </Grid.ColumnDefinitions>
                                    <TextBox Grid.Column="0"
                                             Text="{Binding Path=FileName, UpdateSourceTrigger=LostFocus}">
                                        <i:Interaction.Behaviors>
                                            <behaviors:TextBoxEnterKeyUpdateBehavior />
                                        </i:Interaction.Behaviors>
                                    </TextBox>
                                    <ui:Button Grid.Column="1"
                                               Margin="4 0"
                                               Style="{StaticResource IconButton24}"
                                               Icon="{ui:SymbolIcon OpenFolder24}"
                                               Command="{Binding DataContext.OpenFileCommand, RelativeSource={RelativeSource AncestorType={x:Type ListBox}}}"
                                               CommandParameter="{Binding DataContext, RelativeSource={RelativeSource AncestorType={x:Type ListBoxItem}}}"
                                               ToolTip="Open File" />
                                    <ui:Button Grid.Column="2"
                                               Margin="0"
                                               Style="{StaticResource IconButton24}"
                                               Icon="{ui:SymbolIcon Dismiss24}"
                                               Command="{Binding DataContext.RemoveFileCommand, RelativeSource={RelativeSource AncestorType={x:Type ListBox}}}"
                                               CommandParameter="{Binding Path=.}"
                                               ToolTip="Remove File" />
                                </Grid>
                            </DataTemplate>
                        </ListBox.ItemTemplate>
                    </ListBox>
                </Grid>
            </settings:SettingsBlock>

            <!-- Folders -->
            <settings:SettingsBlock CategoryText="Opener-Folders:"
                                    Visibility="{Binding OpenerType, Converter={StaticResource OpenerTypeFoldersToVisibleConverter}, Mode=OneWay}"
                                    Header="Folders">
                <Grid>
                    <Grid.RowDefinitions>
                        <RowDefinition Height="Auto" />
                        <RowDefinition Height="*" />
                    </Grid.RowDefinitions>
                    <ui:Button Grid.Row="0"
                               Content="Add Folder"
                               Command="{Binding AddFolderCommand}" />
                    <ListBox Grid.Row="1"
                             Style="{StaticResource NoFocusListBoxStyle}"
                             ScrollViewer.HorizontalScrollBarVisibility="Disabled"
                             SelectedItem="{Binding SelectedFolder}"
                             ItemsSource="{Binding Folders}">
                        <ListBox.ItemTemplate>
                            <DataTemplate DataType="{x:Type local:FolderInfo}">
                                <Grid HorizontalAlignment="Stretch"
                                      Focusable="False">
                                    <Grid.ColumnDefinitions>
                                        <ColumnDefinition Width="*" />
                                        <ColumnDefinition Width="Auto" />
                                        <ColumnDefinition Width="Auto" />
                                    </Grid.ColumnDefinitions>
                                    <TextBox Grid.Column="0"
                                             Text="{Binding Path=FolderName, UpdateSourceTrigger=LostFocus}">
                                        <i:Interaction.Behaviors>
                                            <behaviors:TextBoxEnterKeyUpdateBehavior />
                                        </i:Interaction.Behaviors>
                                    </TextBox>
                                    <ui:Button Grid.Column="1"
                                               Margin="4 0"
                                               Style="{StaticResource IconButton24}"
                                               Icon="{ui:SymbolIcon OpenFolder24}"
                                               Command="{Binding DataContext.OpenFolderCommand, RelativeSource={RelativeSource AncestorType={x:Type ListBox}}}"
                                               CommandParameter="{Binding DataContext, RelativeSource={RelativeSource AncestorType={x:Type ListBoxItem}}}"
                                               ToolTip="Open Folder" />
                                    <ui:Button Grid.Column="2"
                                               Margin="0"
                                               Style="{StaticResource IconButton24}"
                                               Icon="{ui:SymbolIcon Dismiss24}"
                                               Command="{Binding DataContext.RemoveFolderCommand, RelativeSource={RelativeSource AncestorType={x:Type ListBox}}}"
                                               CommandParameter="{Binding Path=.}"
                                               ToolTip="Remove Folder" />
                                </Grid>
                            </DataTemplate>
                        </ListBox.ItemTemplate>
                    </ListBox>
                </Grid>
            </settings:SettingsBlock>


            <!-- Links -->
            <settings:SettingsBlock CategoryText="Opener-Links:"
                                    Visibility="{Binding OpenerType, Converter={StaticResource OpenerTypeLinksToVisibleConverter}, Mode=OneWay}"
                                    Header="Links">
                <Grid>
                    <Grid.RowDefinitions>
                        <RowDefinition Height="Auto" />
                        <RowDefinition Height="*" />
                    </Grid.RowDefinitions>
                    <ui:Button Grid.Row="0"
                               Content="Add Link"
                               Command="{Binding AddLinkCommand}" />
                    <ListBox Grid.Row="1"
                             Style="{StaticResource NoFocusListBoxStyle}"
                             ScrollViewer.HorizontalScrollBarVisibility="Disabled"
                             SelectedItem="{Binding SelectedLink}"
                             ItemsSource="{Binding Links}">
                        <ListBox.ItemTemplate>
                            <DataTemplate DataType="{x:Type local:LinkInfo}">
                                <Grid HorizontalAlignment="Stretch"
                                      Focusable="False">
                                    <Grid.ColumnDefinitions>
                                        <ColumnDefinition Width="*" />
                                        <ColumnDefinition Width="Auto" />
                                        <ColumnDefinition Width="Auto" />
                                    </Grid.ColumnDefinitions>
                                    <TextBox Grid.Column="0"
                                             Text="{Binding Path=LinkName, UpdateSourceTrigger=LostFocus}">
                                        <i:Interaction.Behaviors>
                                            <behaviors:TextBoxEnterKeyUpdateBehavior />
                                        </i:Interaction.Behaviors>
                                    </TextBox>
                                    <ui:Button Grid.Column="2"
                                               Margin="0"
                                               Style="{StaticResource IconButton24}"
                                               Icon="{ui:SymbolIcon Dismiss24}"
                                               Command="{Binding DataContext.RemoveLinkCommand, RelativeSource={RelativeSource AncestorType={x:Type ListBox}}}"
                                               CommandParameter="{Binding Path=.}"
                                               ToolTip="Remove Link" />
                                </Grid>
                            </DataTemplate>
                        </ListBox.ItemTemplate>
                    </ListBox>
                </Grid>
            </settings:SettingsBlock>

        </StackPanel>
    </DataTemplate>

</ResourceDictionary>
```