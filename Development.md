# First to Create Widget

Corathing 을 사용하기 위해 다음과 같은 지식이 필요합니다.
- MVVM 패턴을 이용한 WPF 프로젝트
- CommunityToolkit 기반 샘플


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

## Defined Colors

### Default Style Colors
| Color Key | LightTheme | DarkTheme | Usage |
| --- | --- | --- | --- |
| PrimaryHueLightBrush | | | |
| SecondaryHueLightBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueLightForegroundBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueMidBrush | <span style='background-color:#fff;color:#303f9f'>■ #303f9f</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueMidForegroundBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueDarkBrush | <span style='background-color:#fff;color:#001970'>■ #001970</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueDarkForegroundBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueLightBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueLightBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueLightBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueLightBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueLightBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
