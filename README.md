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
이미 워커가 설치된 PC 에서는 새 MSI 를 실행하면 설정을 그대로 둔 채 갱신됩니다.

## 폐쇄망

인터넷이 없는 GPU PC 용 오프라인 묶음(MSI + 파이썬 패키지)은 파일 하나가 GitHub 릴리스의 한도(2GB)를 넘어 여기에 올리지 않습니다.
따로 전달받아 설치합니다.

## 버전 맞추기

관리 서버와 학습 워커는 같은 버전으로 맞추기를 권합니다. 서버가 새 학습 옵션을 내도 워커가 그것을 모르면 그 작업을 거절합니다.
