# Development Guide Organizer

Corathing 을 구현하거나  사용하기 위해 다음과 같은 지식이 필요합니다.
- MVVM 패턴을 이용한 WPF 프로젝트
- CommunityToolkit 기반의 MVVM 을 제공하기 위한 API
- Microsoft Dependency Injection 을 이용한 DI 구현

## Architecture

📁 Projects
-
| Name| Folder |Framework | Description | Version
| --- | --- | --- | --- | --- |
| Corathing.Organizer.WPF | src/Apps | WPF | 메인 앱, 데스크톱용 오거나이저 프로그램 | ```구현중```
| Corathing.Dashboards.Sample | src/Apps | WPF | 대시보드 화면 샘플 프로그램 | ```구현중```
| Corathing.Contracts | src/Shared | C# | Organizer와 Widget 구현물 간 정의 | ```구현중```
| Corathing.Dashboards | src/Shared | C# | 백그라운드 원격 제어 서버 프로그램 | ```구현중```
| Corathing.Dashboards.WPF | src/Shared | WPF | 백그라운드 원격 제어 서버 프로그램 | ```구현중```

```mermaid
graph
    A[Main App - Corathing.Organizer.WPF] --> B[Corathing.Contracts]
    A --> C2[Corathing.Dashboards.WPF]
    A --> C1[Corathing.Dashboards]
    C2 --> C1
    C2 --> B
    C2 --> C1
    C1 --> B
    subgraph CustomWidgets
        D[CustomWidgets]
        E[DefaultWidgets]
        D[OtherWidgets]
    end
    A -. Import as Assembly .-> CustomWidgets
    CustomWidgets --> B
```


📕 library to use
-

| Name (🔗 Core Libraries) | Where to use | Version |
| --- | --- | --- |
| [Microsoft.EntityFrameworkCore](https://learn.microsoft.com/ko-kr/ef/core/) | |
| [Microsoft.Extensions.Logger](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging) | |
| [Microsoft.Extensions.Configuration](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration) | |
| [Microsoft.Extensions.DependencyInjection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection) | |
| [Microsoft.Extensions.Localization](https://learn.microsoft.com/en-us/dotnet/core/extensions/localization) | |
| [Microsoft.Xaml.Behaviors.Wpf](https://github.com/microsoft/XamlBehaviorsWpf) | |
| [Microsoft.CommunityToolkit.MVVM](https://learn.microsoft.com/ko-kr/dotnet/communitytoolkit/mvvm/) | |
| [Microsoft.Toolkit.WebView](https://learn.microsoft.com/en-us/windows/communitytoolkit/controls/wpf-winforms/webview) | |

| Name (🔗 Controls and Themes) | Where to use | Version |
| --- | --- | --- |
| [MaterialDesign](https://github.com/MaterialDesignInXAML/MaterialDesignInXamlToolkit) | |
| [MahApp](https://github.com/MahApps/MahApps.Metro) | |
| [WpfUi](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration) | |

### 패키지
- Virtual Serial Port (IO Test용)
- LiveLogViewer (디버그용, 수정해서 사용 중)
- [Prometheus-net MIT] (https://github.com/prometheus-net/prometheus-net)

### 코드 커버리지 및 정적 분석용
- [roslynator.dotnet.cli](https://github.com/dotnet/roslynator)
- [coverlet.collector](https://github.com/coverlet-coverage/coverlet)
- ```dotnet tool install --global CodeQualityToGitlab```


## 개발환경

### Visual Studio Extensions and Tools

- ResxManager: 리소스 관리 및 현지화 기능 제공
- EF Core Power Tools: DB 다이어그램 및 마이그레이션, 리버스 엔지니어링
- roslyn analyzers: 
- SonarLint For Visual Studio 2022: 코드 품질 분석

![alt text](image.png)

### VSCode

- Gitlab Workflow
- C# for Visual Studio Code
- C# Extensions
- PowerShell
- DrawIO


# Architecture


# Widget API

## Contracts

- IAppStateService
    - Update(AppState state)
    - AppState GetAppState()
    - 
- IApplicationService
    - DispatchAsync(Func<Task<TResult>> action)
- IAuthService
    - EnableGuestMode(password)
    - DisableGuestMode(password)
    - Authenticate(user, password)
- IDialogService
    - 모달, 콘텐츠 다이얼로그, 팝업을 지원
    - ShowDialog
    - MinimizeDialog
    - CloseDialog
    - ShowProgressbar
    - CloseProgressbar
- ILocalizationService
    - 현지화 서비스로 리소스 등록, 해제, 이벤트 등록, 해제, 언어 변경을 제공함
- ILoggingService
    - 로깅 서비스로 로그를 제공함
- IPackageService
    - GetInstalledPackageList
    - UpdatePackageList
    - GetAvailablePackageList(url)
    - InstallPackage
    - UpgradePackage
- IResourceDictionaryService
- ISecretService
- IStorageService
    - 파일 읽기저장 서비스로 글로벌, 앱패스, 절대경로 읽기 쓰기 기능 제공
- IThemeService
    - 테마 변경을 위해 리소스 등록, 해제, 변경 기능을 제공
- ITrayNotificationService
    - 트레이아이콘 컨텍스트 메뉴 등록을 제공
- IWidgetService
    - 

## EntryPoint

- EntryCoraModule
- EntryCoraWidget
- EntryCoraDataSource
- CoraWidgetInfo

## AppState

- Preferences
- Projects
- Workflows
- Widgets
- DataSources
- LogicNodes → workflows

## Defined Colors in Resources (Corathing.UI.WPF)


## Analyzing


## Test Scripts

dotnet tool install roslynator.dotnet.cli --tool-path ./NugetTools
https://www.codecentric.de/wissens-hub/blog/dotnet-ci-cd-with-gitlab
- 'dotnet tool run roslynator  analyze -o ./roslynator.xml --severity-level hidden || true' # run roslynator
    artifacts:
paths:
    - roslynator.xml
    - gl-code-quality-report.json
expose_as: 'code_quality_reports'
reports:
    codequality: gl-code-quality-report.json

### MS Store
- MVVM Toolkit Sample App
