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
| PrimaryHueLightBrush | <span style='background-color:#000000E4;color:#F0F0F0'>■ #F0F0F0</span> | <span style='background-color:#fff;color:#484848'>■ #484848</span> |
| PrimaryHueLightForegroundBrush | <span style='background-color:#fff;color:#000000E4'>■ #E4000000</span> | <span style='color:#FFFFFF'>■ #FFFFFF</span> |
| PrimaryHueMidBrush | <span style='background-color:#000000E4;color:#E0E0E0'>■ #E0E0E0</span> | <span style='background-color:#fff;color:#212121'>■ #212121</span> |
| PrimaryHueMidForegroundBrush | <span style='background-color:#fff;color:#000000E4'>■ #E4000000</span> | <span style='color:#FFFFFF'>■ #FFFFFF</span> |
| PrimaryHueDarkBrush | <span style='background-color:#000000E4;color:#C0C0C0'>■ #C0C0C0</span> | <span style='background-color:#fff;color:#000000E4'>■ #E4000000</span> |
| PrimaryHueDarkForegroundBrush | <span style='background-color:#fff;color:#000000E4'>■ #E4000000</span> | <span style='color:#FFFFFF'>■ #FFFFFF</span> |
| SecondaryHueLightBrush | <span style='background-color:#fff;color:#666ad1'>■ #666ad1</span> | <span style='color:#5ea6ff'>■ #5ea6ff</span> |
| SecondaryHueLightForegroundBrush | <span style='background-color:#fff;color:#000000E4'>■ #E4000000</span> | <span style='color:#FFFFFF'>■ #FFFFFF</span> |
| SecondaryHueMidBrush | <span style='background-color:#fff;color:#303f9f'>■ #303f9f</span> | <span style='color:#0078d4'>■ #0078d4</span> |
| SecondaryHueMidForegroundBrush | <span style='background-color:#fff;color:#000000E4'>■ #E4000000</span> | <span style='color:#FFFFFF'>■ #FFFFFF</span> |
| SecondaryHueDarkBrush | <span style='background-color:#fff;color:#001970'>■ #001970</span> | <span style='color:#004da2'>■ #004da2</span> |
| SecondaryHueDarkForegroundBrush | <span style='background-color:#fff;color:#000000E4'>■ #E4000000</span> | <span style='color:#FFFFFF'>■ #FFFFFF</span> |

### Boot Strap Colors
| Color Key | LightTheme | DarkTheme | Usage |
| --- | --- | --- | --- |
| BSPrimaryBrush | <span style='background-color:#3B71CA;color:#fff'>■ #3B71CA</span> | <span style='background-color:#3B71CA;color:#fff'>■ #3B71CA</span> |
| BSSecondaryBrush | <span style='background-color:#9FA6B2;color:#fff'>■ #9FA6B2</span> | <span style='background-color:#9FA6B2;color:#fff'>■ #9FA6B2</span> |
| BSSuccessBrush | <span style='background-color:#14A44D;color:#fff'>■ #14A44D</span> | <span style='background-color:#14A44D;color:#fff'>■ #14A44D</span> |
| BSDangerBrush | <span style='background-color:#DC4C64;color:#fff'>■ #DC4C64</span> | <span style='background-color:#DC4C64;color:#fff'>■ #DC4C64</span> |
| BSWarningBrush | <span style='background-color:#E4A11B;color:#fff'>■ #E4A11B</span> | <span style='background-color:#E4A11B;color:#fff'>■ #E4A11B</span> |
| BSInfoBrush | <span style='background-color:#54B4D3;color:#fff'>■ #54B4D3</span> | <span style='background-color:#54B4D3;color:#fff'>■ #54B4D3</span> |
| BSLightBrush | <span style='background-color:#FBFBFB;color:#332D2D'>■ #FBFBFB</span> | <span style='background-color:#FBFBFB;color:#332D2D'>■ #FBFBFB</span> |
| BSDarkBrush | <span style='background-color:#332D2D;color:#fff'>■ #332D2D</span> | <span style='background-color:#332D2D;color:#fff'>■ #332D2D</span> |
| PrimaryAlertBrush | <span style='background-color:#cfe2ff;color:#000000E4'>■ #cfe2ff</span> | <span style='background-color:#031633;color:#fff'>■ #031633</span> |
| PrimaryAlertForegroundBrush | <span style='background-color:#cfe2ff;color:#004085'>■ #004085</span> | <span style='background-color:#031633;color:#6ea8fe'>■ #6ea8fe</span> |
| PrimaryAlertForegroundHighlightBrush | <span style='background-color:#cfe2ff;color:#002752'>■ #002752</span> | <span style='background-color:#031633;color:#6ea8fe'>■ #6ea8fe</span> |
| SecondaryAlertBrush | <span style='background-color:#e2e3e5;color:#000000E4'>■ #e2e3e5</span> | <span style='background-color:#161719;color:#fff'>■ #161719</span> |
| SecondaryAlertForegroundBrush | <span style='background-color:#e2e3e5;color:#383d41'>■ #383d41</span> | <span style='background-color:#161719;color:#a7acb1'>■ #a7acb1</span> |
| SecondaryAlertForegroundHighlightBrush | <span style='background-color:#e2e3e5;color:#202326'>■ #202326</span> | <span style='background-color:#161719;color:#a7acb1'>■ #a7acb1</span> |
| SuccessAlertBrush | <span style='background-color:#d1e7dd;color:#000000E4'>■ #d1e7dd</span> | <span style='background-color:#051b11;color:#fff'>■ #051b11</span> |
| SuccessAlertForegroundBrush | <span style='background-color:#d1e7dd;color:#155724'>■ #155724</span> | <span style='background-color:#051b11;color:#75b798'>■ #75b798</span> |
| SuccessAlertForegroundHighlightBrush | <span style='background-color:#d1e7dd;color:#0b2e13'>■ #0b2e13</span> | <span style='background-color:#051b11;color:#75b798'>■ #75b798</span> |
| DangerAlertBrush | <span style='background-color:#f8d7da;color:#000000E4'>■ #f8d7da</span> | <span style='background-color:#2c0b0e;color:#fff'>■ #2c0b0e</span> |
| DangerAlertForegroundBrush | <span style='background-color:#f8d7da;color:#721c24'>■ #721c24</span> | <span style='background-color:#2c0b0e;color:#ea868f'>■ #ea868f</span> |
| DangerAlertForegroundHighlightBrush | <span style='background-color:#f8d7da;color:#491217'>■ #491217</span> | <span style='background-color:#2c0b0e;color:#ea868f'>■ #ea868f</span> |
| WarningAlertBrush | <span style='background-color:#fff3cd;color:#000000E4'>■ #fff3cd</span> | <span style='background-color:#332701;color:#fff'>■ #332701</span> |
| WarningAlertForegroundHBrush | <span style='background-color:#fff3cd;color:#856404'>■ #856404</span> | <span style='background-color:#332701;color:#ffda6a'>■ #ffda6a</span> |
| WarningAlertForegroundHighlightBrush | <span style='background-color:#fff3cd;color:#533f03'>■ #533f03</span> | <span style='background-color:#332701;color:#ffda6a'>■ #ffda6a</span> |
| InfoAlertBrush | <span style='background-color:#cff4fc;color:#000000E4'>■ #cff4fc</span> | <span style='background-color:#032830;color:#fff'>■ #032830</span> |
| InfoAlertForegroundBrush | <span style='background-color:#cff4fc;color:#0c5460'>■ #0c5460</span> | <span style='background-color:#032830;color:#6edff6'>■ #6edff6</span> |
| InfoAlertForegroundHighlightBrush | <span style='background-color:#cff4fc;color:#062c33'>■ #062c33</span> | <span style='background-color:#032830;color:#6edff6'>■ #6edff6</span> |
| LightAlertBrush | <span style='background-color:#fcfcfd;color:#000000E4'>■ #fcfcfd</span> | <span style='background-color:#343a40;color:#fff'>■ #343a40</span> |
| LightAlertForegroundBrush | <span style='background-color:#fcfcfd;color:#818182'>■ #818182</span> | <span style='background-color:#343a40;color:#f8f9fa'>■ #f8f9fa</span> |
| LightAlertForegroundHighlightBrush | <span style='background-color:#fcfcfd;color:#686868'>■ #686868</span> | <span style='background-color:#343a40;color:#f8f9fa'>■ #f8f9fa</span> |
| DarkAlertBrush | <span style='background-color:#ced4da;color:#000000E4'>■ #ced4da</span> | <span style='background-color:#1a1d20;color:#fff'>■ #1a1d20</span> |
| DarkAlertForegroundBrush | <span style='background-color:#ced4da;color:#1b1e21'>■ #1b1e21</span> | <span style='background-color:#1a1d20;color:#dee2e6'>■ #dee2e6</span> |
| DarkAlertForegroundHighlightBrush | <span style='background-color:#ced4da;color:#040505'>■ #040505</span> | <span style='background-color:#1a1d20;color:#dee2e6'>■ #dee2e6</span> |


