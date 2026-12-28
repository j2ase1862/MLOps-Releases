# BODA VMS MLOps — 배포 채널

BODA VMS MLOps(검사 모델의 등록 · 데이터셋 · 라벨링 · 학습 · 모니터링) 설치 파일 릴리스 전용 저장소입니다.
소스 코드는 별도 저장소에서 관리합니다.

## 받을 것

[Releases](https://github.com/j2ase1862/MLOps-Releases/releases/latest) 에서 받습니다.

| 파일 | 설치하는 곳 |
|---|---|
| `BODA-VMS-MLOps-Server-<버전>.zip` | 관리 서버 PC (화면 · API · 모델 저장소) |
| `BODA-VMS-TrainWorker-<버전>.msi` | 학습을 돌리는 GPU PC |

파일마다 `.sha256` 이 함께 있습니다. 받은 뒤 대조합니다 (PowerShell):

```powershell
Get-FileHash BODA-VMS-TrainWorker-<버전>.msi -Algorithm SHA256   # 같은 이름의 .sha256 과 대조
```

## 설치

**관리 서버** — zip 을 풀고, 관리자 PowerShell 에서 그 폴더로 이동해 실행합니다. .NET 을 따로 설치할 필요는 없습니다.
자세한 것은 묶음 안의 `README.txt` 에 있습니다.

```powershell
Set-ExecutionPolicy -Scope Process Bypass        # 이 창에서만 스크립트 실행을 허용합니다
.\install-server-service.ps1 -Local -DataDir D:\BODA-MLOps
```

운영 웹(BODA.VMS.Web) 계정으로 로그인하게 하려면 `-Local` 대신 `-ProductionWebUrl` 과 서명 키를 줍니다 (`README.txt`).

**학습 워커** — GPU PC 에서 MSI 를 실행하고, 마법사에 관리 서버 주소와 워커 토큰(관리 서버의 [워커] 화면에서 발급)을 넣습니다.
Python 3.12 (64-bit) 가 먼저 설치되어 있어야 하고, 첫 실행 때 파이썬 패키지를 인터넷에서 받습니다 (수 GB).

## 갱신

**관리 서버** — 데이터 폴더의 `mlops.db` 를 복사해 둔 뒤, 새 버전의 zip 을 풀고 그 폴더의 관리자 PowerShell 에서 설치 스크립트를 **옵션 없이** 실행합니다.
프로그램 파일만 바뀌고, 쓰던 설정 파일 · 서명 키 · 방화벽 규칙 · 데이터는 그대로입니다.

```powershell
Set-ExecutionPolicy -Scope Process Bypass        # 이 창에서만 스크립트 실행을 허용합니다
.\install-server-service.ps1
```

- 끝에 `갱신 완료 - 서버 <버전>` 이 나오고, `http://localhost:5310/health` (포트를 바꿔 설치했다면 그 포트)가 새 버전을 돌려주면 된 것입니다.
- 0.1.7 이하에서 올릴 때도 같습니다. 갱신에 쓰이는 것은 새 묶음(0.1.8 이상)에 든 스크립트입니다.
- 설치 폴더나 서비스 이름을 기본값이 아닌 것으로 설치했다면 `-InstallDir` · `-ServiceName` 만 같은 값으로 줍니다.
- 설정을 바꾸려면 바꿀 옵션만 줍니다 (예: `-ProductionWebUrl`). 주지 않은 값은 쓰던 값이고, 쓰던 설정 파일은 옆에 `appsettings.Production.json.bak-<시각>` 으로 남습니다.
- 도중에 `서비스 시작 실패 (1/5) - 3초 뒤 다시 시도합니다` 가 나올 수 있습니다. 스크립트가 다시 시도하며, `갱신 완료` 로 끝나면 정상입니다.

**학습 워커** — 이미 워커가 설치된 PC 에서 새 MSI 를 실행합니다. 연결 설정과 파이썬 환경을 그대로 둔 채 갱신됩니다.

## 폐쇄망

인터넷이 없는 GPU PC 용 오프라인 묶음(MSI + 파이썬 패키지)은 파일 하나가 GitHub 릴리스의 한도(2GB)를 넘어 여기에 올리지 않습니다.
따로 전달받아 설치합니다.

## 버전 맞추기

관리 서버와 학습 워커는 같은 버전으로 맞추기를 권합니다. 서버가 새 학습 옵션을 내도 워커가 그것을 모르면 그 작업을 거절합니다.
