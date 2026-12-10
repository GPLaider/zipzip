# ZipZip

Windows-first Korean-friendly archive manager built with WinUI 3.  
ZipZip은 한국 사용자에게 익숙한 흐름을 목표로 만든 Windows용 WinUI 3 압축 프로그램입니다.

## 주요 기능

- WinUI 3 기반 네이티브 데스크톱 앱 (`net8.0-windows10.0.19041.0`, self-contained x64)
- [7-Zip](https://www.7-zip.org/) CLI (`7z.exe`) 기반 압축/해제 백엔드 (외부 프로세스 경계 호출)
- Windows 탐색기 우클릭 메뉴 연동 (`ZipZip.ShellExtension`)
- 파일 확장자 연결 설정
- ZIP / 7Z 생성 및 다양한 아카이브 포맷 열기·풀기 지원

## 현재 상태

이 저장소는 아직 `preview` 단계(`0.2.2-preview`)입니다. 테스트용 설치 파일은 GitHub Releases에 첨부됩니다.

## 요구 사항 및 빌드

- Windows 10/11 x64
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [7-Zip](https://www.7-zip.org/) (`7z.exe`, `7z.dll` — 검증 기준 24.09)

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File tools/Build-ZipZip.ps1 -SevenZipDirectory 'C:\Program Files\7-Zip'
```

자세한 빌드·패키징·문서는 아래를 참고하세요:

- [BUILDING.md](BUILDING.md) — 개발 빌드 및 Inno Setup 설치 파일 빌드
- [SCREEN_SPEC.md](SCREEN_SPEC.md) — 화면 및 UX 사양
- [SHELL_INTEGRATION.md](SHELL_INTEGRATION.md) — Windows 탐색기 컨텍스트 메뉴 등록/해제
- [MANUAL_QA.md](MANUAL_QA.md) — 수동 QA 체크리스트
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — 7-Zip(LGPL-2.1 + unRAR 제한 조항) 및 서드파티 라이선스 고지

## 라이선스 및 서드파티 고지

- **ZipZip 소스 코드 라이선스:** [GNU General Public License v3.0 (GPL-3.0)](LICENSE)
- **서드파티 구성 요소:** ZipZip은 7-Zip (`7z.exe` / `7z.dll`)을 외부 프로세스로 호출하며 배포 패키지에 `LICENSE`, `THIRD_PARTY_NOTICES.md`, 그리고 7-Zip의 `License.txt`와 `History.txt`를 함께 포함합니다. 7-Zip의 LGPL-2.1 조항, 소스 코드 제공 경로, `7z.dll` 내 unRAR 제한 조항 및 NuGet 패키지 고지는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)를 참고하세요.
